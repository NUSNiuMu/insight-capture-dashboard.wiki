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
  alignment/live_alignment_state.json   # 运行时产物：持久化的对齐解，勿提交
scripts/
  multi_camera_dashboard_web.py   # ★ 主后端：ROS2 订阅 + aiohttp API/WS + 各功能页后端
  multi_camera_dashboard_qt.py    # Qt 原生监控窗口（左半屏，配显示器用）
  live_alignment.py               # 对齐标定 Mixin：AprilTag 检测→板位姿→VIO 锚定
  session_alignment.py            # 位姿/变换数学工具（四元数、插值、平均）
  camera_setup.py                 # cameras.json 解析、话题名拼装（被各脚本共用）
  gripper_tracking.py / gripper_calibrate.py   # 夹爪开合跟踪与标定
  hand_overlay.py                 # 手部关键点覆盖层（vision_msgs）
  inprocess_bag_writer.py         # 进程内 rosbag 录制
  post_processing.py              # 录制后处理/轨迹优化流水线
  perf_tracker.py                 # CPU 分解统计
  monitor_camera_topics.py        # 相机 topic 接收健康度监控工具
  run_dashboard.sh                # ★ 部署入口：compose up + 健康检查 (+--jetson 拉 kiosk)
  open_web_3d_right.sh            # 容器内拉起 kiosk Chromium（全屏 3D 页）
  open_monitor_dashboard.sh       # 宿主机拉起 Qt 监控窗口
web_dashboard/
  src/                        # 前端源码（改这里）
  dist/                       # 构建产物（提交进仓库，后端直接伺服）
  build.js                    # src → dist 构建脚本
Dockerfile / docker-compose.yml   # 镜像与容器编排（bind-mount 本目录）
bags/  rosbags/  runs/  data/  outputs/   # 录制数据与派生产物（未跟踪）
assets/models/                # 3D 模型（glb/stl）
looper_cli/                   # 相机设备 OTA/管理 CLI（独立小工具）
```

## 部署形态（重要，动手前先看）

- 本仓库目录被 `docker-compose.yml` **bind-mount 进 `insight-dashboard` 容器**，容器内路径为 `/workspaces/insight_capture`。改宿主机文件 = 改容器内文件，Python 代码改动重启容器即生效（`docker compose restart insight-dashboard`），**不需要重新 build 镜像**。
- 因此**不要在这个工作目录里随意 `git checkout` 切分支**——正在运行的后端读的就是这个目录，切分支会当场换掉配置和代码。需要操作其他分支时用 `git worktree add` 建临时工作区。
- 只有改了 `Dockerfile`（如新增 apt/pip 依赖）才需要 `docker compose build`。症状：容器崩溃重启循环 + 日志报 "rclpy is not available"，多半是代码 import 了新消息包（如 vision_msgs）而旧镜像没装——那个 try/except 会把一切 import 失败误报成 rclpy 缺失（见 multi_camera_dashboard_web.py 顶部）。

## 分支模型

- `deploy/lite-779`：**本机（779）在用的分支**，insight7_a / insight7_b / insight9_a 彩色相机机群，走 `color_compressed` 流。
- `deploy/lite`：另一台部署机的分支，insight3_a / insight3_b 红外相机机群，走 `infra1` 流。
- 两分支**只应相差 `config/cameras.json` 和 `config/board_calibration.json`**（机群配置）。代码修复要同时进两个分支：先提交到当前分支，再 cherry-pick 到另一个（用临时 worktree，原因见上）。
- `main` 是 PR 目标分支。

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
