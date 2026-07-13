# CLAUDE.md（Claude Code 项目工作须知）

> 用途：在其他设备上使用 Claude Code 开发本项目时，把下方内容保存为项目根目录的 `CLAUDE.md`（该文件按约定**不提交**进主仓库，保持 untracked）。本页与主仓库工作约定同步维护，改了约定记得同步更新这里。

---

# CLAUDE.md

面向 Claude Code 的项目工作须知。项目功能/架构说明见 [README.md](README.md)，此处只记录 README 没有、但每次干活都必须知道的事。

## 项目结构

```
config/
  cameras.json                # 机群配置：相机列表/话题/布局/ROS_DOMAIN_ID（分支间不同！）
  board_calibration.json      # AprilTag 板规格 + 对齐门控参数（分支间不同！）
  rosbag_storage_sqlite3.yaml # 录制 sqlite 存储参数（WAL + synchronous=OFF，断电恢复用）
  alignment/live_alignment_state.json   # 运行时产物：持久化的对齐解，勿提交
scripts/
  multi_camera_dashboard_web.py   # ★ 主后端：ROS2 订阅 + aiohttp API/WS + 各功能页后端
  multi_camera_dashboard_qt.py    # Qt 原生监控窗口（左半屏，配显示器用）
  webrtc_stream.py                # [jetson-nx] 硬件 H.264 WebRTC 相机流
  live_alignment.py               # 对齐标定 Mixin：AprilTag 检测→板位姿→VIO 锚定
  session_alignment.py            # 位姿/变换数学工具（四元数、插值、平均）
  camera_setup.py                 # cameras.json 解析、话题名拼装（被各脚本共用）
  gripper_tracking.py / gripper_calibrate.py   # 夹爪开合跟踪与标定
  hand_overlay.py                 # 手部关键点覆盖层（vision_msgs）
  inprocess_bag_writer.py         # 进程内 rosbag 录制
  post_processing.py              # 录制后处理/轨迹优化流水线 + 断电孤儿恢复（RecordingManager）
  check_bag.py                    # 录制完整性检查（bag 是否可读、掉帧统计）
  perf_tracker.py                 # CPU 分解统计
  monitor_camera_topics.py        # 相机 topic 接收健康度监控工具
  run_dashboard.sh                # ★ 开发机启动入口：compose up + 健康检查 (+--jetson 拉 kiosk)
  setup_host.sh                   # 全新设备一次性宿主机配置（sysctl、相机重启 unit、build）
  reboot_cameras.sh + systemd/insight-camera-reboot.service   # 开机自动重启相机
  build_release.sh                # ★ 打客户发布包：镜像 tar + deploy/ 部署包，见下
  open_web_3d_right.sh            # 容器内拉起 kiosk Chromium（全屏 3D 页）
  open_monitor_dashboard.sh       # 宿主机拉起 Qt 监控窗口
web_dashboard/
  src/                        # 前端源码（改这里）
  dist/                       # 构建产物（提交进仓库，后端直接伺服）
  build.js                    # src → dist 构建脚本；无 node 的设备用 cp 手动复现同等效果
deploy/                       # 客户部署包源文件：docker-compose.yml、update.sh、README.md（见下）
docs/USAGE.md                  # 客户使用手册（日常操作/故障排查，不含安装步骤）
Dockerfile / docker-compose.yml   # 开发机镜像与容器编排（bind-mount 本目录）
bags/  rosbags/  runs/  data/  outputs/   # 录制数据与派生产物（未跟踪）
assets/models/                # 3D 模型（glb/stl）
looper_cli/                   # 相机设备 OTA/管理 CLI（独立小工具，一次只对一台相机操作）
```
`[jetson-nx]` 标记的文件是所有设备共用代码里跟 `jetson-nx` config profile 相关的部分（COLMAP、WebRTC 硬件显示等），跑在 `lite`/`lite-779` profile 下时这些功能不可用属正常——代码本身三台设备都一样，只有 `config/` 不同，见"设备与 config profile"一节。

## 部署形态（重要，动手前先看）

**两套 compose 文件，用途不同，改运行时配置两边都要看：**

- 根目录 `docker-compose.yml`：**开发机用**，`build:` 现场编译 + bind-mount 整个仓库进 `insight-dashboard` 容器（容器内路径 `/workspaces/insight_capture`）。改宿主机文件 = 改容器内文件，Python 代码改动重启容器即生效（`docker restart insight-dashboard`），**不需要重新 build 镜像**。只有改了 `Dockerfile`（新增 apt/pip 依赖）才需要 `docker compose build`——症状：容器崩溃重启循环 + 日志报 "rclpy is not available"，多半是代码 import 了新包而旧镜像没装，那个 try/except 会把一切 import 失败误报成 rclpy 缺失（见 multi_camera_dashboard_web.py 顶部）。**`docker exec ... apt-get install` 临时装的包只活在当前容器实例里，容器被删/重建就没了**——验证完必须把依赖写进 Dockerfile 并 `docker compose build` 落地，否则下次重建容器功能会静默消失。
- `deploy/docker-compose.yml`：**客户机用**，跑镜像里烤好的代码（`image: insight-dashboard:${INSIGHT_VERSION}`，无 `build:`、无源码 mount，只挂 `rosbags/`、`config/`、`outputs/`、`runs/` 等数据目录），换镜像不动客户数据。
- 三台设备现在都在 `main` 上，不再需要"切分支"——但**仍然不要在开发机工作目录里随手 `select_device.sh` 切到别的设备再忘记切回来**，正在运行的后端读的就是这个目录，切 profile 会当场换掉 `config/cameras.json` 等文件；改完别的设备的东西记得 `scripts/select_device.sh <本机名>` 切回来。
- 客户镜像怎么打包发布、全新设备怎么首装：`scripts/build_release.sh`（开发者打包）/ `deploy/update.sh`（客户升级）/ `scripts/setup_host.sh`（全新设备宿主机准备）是三个关键入口脚本，详见部署专题文档。

## 设备与 config profile

> 2026-07-13 起：不再是"一个设备一个 git 分支"。`main` 是唯一代码分支（原 `deploy/jetson-nx`
> 已合并进来，旧 `main` 存档在 `archive/main-pre-jetson-nx-20260713`）；三台设备的差异收敛到
> `config/devices/<name>/{cameras.json,board_calibration.json,post_processing.json}`，用
> `scripts/select_device.sh <name>` 选择。原因：审计发现"三分支只差 config"这个约定长期没被
> 遵守——`deploy/lite` 落后 34 个提交、缺整个部署工具链，`deploy/lite-779` 有 26 个独有提交
> （虽然逐条核实后都已被 main 独立吸收，没有丢东西，但完全是运气好）。单分支 + config
> profile 从根源上消除这种"分支久了配置代码两边跑偏"的风险。

- `jetson-nx` profile：insight3_a / insight3_b 红外相机机群（`infra1` 流）+ insight9_a。
  专属能力：COLMAP（CUDA sm_87）编译进镜像、`/optimization` 开箱即用、WebRTC 硬件 H.264
  显示、断电录制恢复。**目前只有这个 profile 会走 `build_release.sh` 打正式发布镜像**
  （`build_release.sh` 会自己校验 `config/.device == jetson-nx`，选错了直接报错退出）。
- `lite` profile：另一台开发机，insight3_a / insight3_b 红外机群（同款相机配置，无
  jetson-nx 专属功能），只用于本地开发，不发布镜像。
- `lite-779` profile：779 设备在用，insight7_a / insight7_b / insight9_a 彩色相机机群，
  走 `color_compressed` 流，同样只用于本地开发。
- 三个 profile **只应该在 `config/devices/<name>/` 那三个文件不同**——代码只有一份，不再
  需要 cherry-pick 到"相关分支"，因为已经没有相关分支了。
- **当前设备用的是哪个 profile 不要假设，先 `cat config/.device` 确认**——这是上一版
  "先 `git branch --show-current` 确认"的等价物，同样的道理：本页曾经默认写死"本机=779"，
  结果在 jetson-nx 设备上直接读错，后来才发现对不上。
- push 权限因设备而异：有的设备没配 GitHub 凭据只能用户手动推，有的设备（含仓库级 `core.sshCommand` 指向自定义 key）可以直接推——遇到 push 失败先查 `git config core.sshCommand` 和 `user.name`/`user.email` 有没有在当前仓库（含 wiki clone，是独立的 git 配置）设置。

## 前端构建

- `web_dashboard/src/` 是源码，`web_dashboard/dist/` 是**提交进仓库的构建产物**，后端直接伺服 dist。
- **改了 src 必须跑 `node web_dashboard/build.js`**（或 `cd web_dashboard && npm run build`）同步 dist，并把 src 和 dist 一起提交，否则改动不生效。
- app.js 是所有页面共享的单个 module script（3d/images/recording/settings 等每个 HTML 都加载它），顶层一处抛异常整个前端全挂——改顶层代码注意 `let`/`const` 声明必须在使用之前（有过一次事故：声明放在 `connect()` 调用之后，暂时性死区直接白屏）。

## 运行时/调试常识

- ROS_DOMAIN_ID=20（`config/cameras.json`），rclpy 脚本必须在 `rclpy.init()` **之前** `os.environ.setdefault("ROS_DOMAIN_ID", ...)`。
- 容器内有 Playwright + Chromium（`/opt/pw-browsers`），可无头验证 web 页面（截图、查 console error），改前端后建议先跑一遍再宣布修好。
- 宿主机桌面是 GNOME（有顶栏+Dock），窗口定位会被 `_NET_WORKAREA` 裁剪；kiosk 类窗口用 `Qt.X11BypassWindowManagerHint` 绕过（multi_camera_dashboard_qt.py 已用）。
- 后端 WebSocket 以 ~20Hz 推送完整轨迹历史，payload 大小敏感——坐标已做精度截断（位置 1e-5、轨迹点 1e-4），新增字段时注意别把它撑回去。
- rclpy 进程对 SIGTERM 处理不可靠，`timeout` 命令杀不干净会挂住；测试时用 `nohup ... &` + `kill -INT` 的方式。
- `ros2 node list` 偶尔显示重复的同名节点，先 `ros2 daemon stop` 清缓存再看，多为 CLI 缓存假象而非真的僵尸参与者。
- 实用工具：`scripts/monitor_camera_topics.py` 实时监控三路相机 topic 接收健康度（fps / 最大帧间隔 / 掉线计数）。
- 录制存储用 WAL + `synchronous=OFF`（`config/rosbag_storage_sqlite3.yaml`）：断电只丢最后几秒未刷盘数据，不会整包损坏；`synchronous=NORMAL` 实测过，checkpoint fsync 会把图像写入卡出两位数丢帧率，不要改回去。开机自动扫描 `rosbags/_staging/` 抢救断电孤儿。
- 回放期间"来源"（实时 vs 回放）由**话题名**决定，不是时间戳（相机时间戳是开机相对时钟，判断不了）：`ros2 bag play --remap` 把回放话题改到 `/bagplay/...`，dashboard 对每个显示话题都有一份常驻影子订阅。加新的相机/位姿话题到显示路径时记得同步加影子订阅，否则那路数据回放时不显示。
- `ros2 bag convert`（断电孤儿合并会用到）观察到非确定性段错误——同一份数据时崩时不崩，像 rosbag2 关闭竞态而非数据本身损坏；崩溃的 convert 可能留下带 metadata.yaml 的"看似完整"输出，与它的 staging 源目录并存时不可信，要单独验证。

## 测试要求

- **每次改完代码必须自己写测试/检测脚本实际验证**，不能只靠语法检查或"看起来对"。优先端到端：起真实后端测 API/WS、Playwright 无头加载页面查 console error、rclpy 脚本接真实话题跑一段。
- 测试脚本统一存放在 **`~/workspaces/insight_capture_tests/`**（项目目录外，**永不提交 GitHub**）。按日期或功能命名（如 `test_ws_payload_20260709.py`），可复用的留着，一次性的用完可删。
- 验证结论要带实测数据（前后对比数字、截图、日志摘录），写进 wiki 变更日志的"怎么验证的"一栏。

## 文档工作流（wiki）

- **每次完成一个功能或修复并推送代码后，必须同步写文档到 GitHub Wiki**。Wiki 是独立 git 仓库，本地 clone 在 `~/workspaces/insight-capture-dashboard.wiki`（若不存在则 `git clone git@github.com:NUSNiuMu/insight-capture-dashboard.wiki.git` 到该路径）。
- 结构：`Home.md` 是导航索引；变更日志按月分页（`Changelog-2026-07.md`），每条记录写清**做了什么、为什么、怎么验证的**，新条目加在文件顶部；架构/原理类长文档单独建页并在 Home 挂链接。
- 文档用中文。写完 commit + push wiki 仓库（提交信息英文，风格同主仓库）。
- Notion 的 bug 修复日志（`/logbug`）与 wiki **并存**：Notion 记流水，wiki 放正式文档。
- CLAUDE.md 本身**不提交**进主仓库（保持 untracked）。

## 提交规范

- 提交信息风格：`deploy/lite: <做了什么>` 或 `fix: <修了什么>`，正文写清动机与实测数据（看 `git log` 学样）。
- `config/alignment/live_alignment_state.json` 和 `**/__pycache__/*.pyc` 是运行时产物，会经常出现在 git status 里，**不要提交**。

## 语言

- 对话回复一律用中文；代码、注释、提交信息保持英文。
