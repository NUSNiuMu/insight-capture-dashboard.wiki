# Insight Capture Dashboard — 产品需求文档（PRD）

> 版本：2026-07-15 · 依据当前主线版本（`main` 分支，原 `deploy/jetson-nx`）实际代码状态编写
> 相关页：[Changelog 2026-07](Changelog-2026-07) · [使用手册](使用手册) · [部署与发布手册](部署与发布手册)

## 1. 产品概述

### 1.1 背景与定位

面向**机器人学习训练数据采集**的多相机实时监控与采集工作站。操作员穿戴多台 Insight VIO 相机（头部 + 双手），在真实环境中演示操作任务；本系统负责：

1. 实时监控多路相机图像与 VIO 轨迹，确保采集过程中设备工作正常；
2. 把各相机独立的 VIO 世界系**在线对齐**到同一参考系（AprilTag 标定板），使三个模型在同一 3D 场景中以正确相对位姿显示；
3. 录制 rosbag 数据包，验证完整性并对录制质量**打分筛选**，供下游训练管线使用（当前按整段 episode 消费）；
4. 对录制的彩色图像做 COLMAP 视觉重建，与 VIO 轨迹做后处理优化对齐。

### 1.2 目标用户

- **采集操作员**：现场穿戴设备、做校准、录数据、看分数决定重录与否；
- **数据/算法工程师**：远程（SSH 隧道）查看状态、复核数据质量、跑轨迹优化。

### 1.3 运行环境

- Jetson（Orin NX / Orin Nano 等）+ JetPack，两种部署形态并存（详见[部署与发布手册](部署与发布手册)）：
  - **开发机**：根目录 `docker-compose.yml` 现场 `build:` + bind-mount 整仓库，Python 改动重启容器即生效；
  - **客户机**：`deploy/docker-compose.yml` 跑发布镜像（`image: insight-dashboard:$INSIGHT_VERSION`），只挂数据目录（`rosbags/`、`config/`、`outputs/`、`runs/`），换镜像不动客户数据，`deploy/update.sh` 一键升级/回滚；
- ROS 2 Humble，`ROS_DOMAIN_ID=20`；相机经 USB 网口（`169.254.x.x` 每台独占一段）接入；开机时相机比主机先启动完成，会处于错误网络状态，`insight-camera-reboot.service` 在主机链路就绪后自动重启一次全部相机（见 3.10）。

### 1.4 硬件与相机机群

- 主机：Jetson **Orin NX**；
- 相机机群固定三台：**insight3_a / insight3_b**（红外，`infra1` 流）+ **insight9_a**（彩色），每台经独立 USB 网口（`169.254.x.x`）接入，配置见 `config/cameras.json`；
- 新增同型号设备走[部署与发布手册](部署与发布手册)使用者路径导入镜像即可，`config/cameras.json` 通常不需要为新设备改动，只有 `config/board_calibration.json`（跟具体标定板/摆放相关）视新设备情况可能需要重新标定。

## 2. 系统架构

```
相机(USB net, ROS2 DDS) ──> multi_camera_dashboard_web.py（容器内，唯一后端）
                              ├─ rclpy 订阅：图像流 / vio_100hz / camera_info / hand keypoints
                              ├─ LiveAlignmentMixin：在线对齐标定
                              ├─ WebRtcStreams：appsrc→硬件H.264编码→webrtcbin，/3d 页可选传输
                              ├─ InprocessBagWriter / RecordingManager：rosbag 录制
                              │    （WAL+synchronous=OFF 存储 + 开机 _staging 孤儿自动恢复，容忍断电）
                              ├─ ScoringManager：调 traj_score.py 子进程（评分）+ analyze_bag（完整性校验）
                              ├─ OptimizationManager：调 COLMAP pipeline（镜像内置）
                              └─ aiohttp: 静态页(dist) + REST API + WebSocket(~15Hz pose 推流) + /ws/webrtc 信令
浏览器（本机 kiosk Firefox / 远程 SSH 隧道）──> web_dashboard/dist（Babylon.js 前端，单 app.js）
宿主机可选：multi_camera_dashboard_qt.py（Qt 原生监控窗口，左半屏，绕过 GNOME workarea）
宿主机开机：insight-camera-reboot.service（等齐 cameras.json 相机数后批量重启相机，单调时钟计时）
```

- 前端源码在 `web_dashboard/src/`，构建产物 `dist/` 提交进仓库、后端直接伺服；改 src 必须 `node web_dashboard/build.js`（开发机无 node 时用 `cp` 手动同步两侧文件，见 CLAUDE.md）。
- 所有页面共享一个 module script（app.js），按 `data-dashboard-view` 分流功能，顶层一处抛异常会导致全部页面白屏（历史事故：`let`/`const` 暂时性死区），改顶层代码需格外小心。

## 3. 功能模块

### 3.1 Spatial 实时监控页（`/` 或 `/3d`，已合并原图像页）

**2026-07-15 起 `/images` 与首页均跳转到 `/3d`**——相机画面与 3D 轨迹合并到同一工作区，此前"实时监看需要在 Images/3D 两个页面间切换"的问题消除。

- Babylon.js GPU 渲染：每路相机一个 avatar 模型（glb/gltf，支持 `avatar_scale` / `avatar_rotation_deg_xyz` / `avatar_offset_xyz`，加载失败回退 primitive）+ 轨迹尾迹（最多 300 点）；
- **相机画面**：HTTP JPEG 轮询（默认，全平台兼容，支持 NV12/mono8/bgr8/rgb8/压缩流全彩解码）与 WebRTC 硬件 H.264（`webrtc_available` 为真时前端自动优先选用，浏览器不支持 `RTCPeerConnection` 或后端不可用则自动回退轮询）并存：appsrc → `nvv4l2h264enc` 硬件编码 → `webrtcbin`，`/ws/webrtc?camera=<name>` 走信令；ICE 候选按机内 mDNS 主机名解析（浏览器默认混淆候选为 `.local` 地址，后端自行解析，阻塞操作已挪出后台线程避免拖死信令）；码率按分辨率×帧率动态计算；WebRTC 编码前经 Jetson VIC 硬件降采样（`STREAM_MAX_WIDTH=540`，零 CPU），显著降低 kiosk 端软件解码负载；kiosk 浏览器为 Firefox（arm64 平台唯一内置 H.264 支持的主流浏览器，2026-07-10 起，非 Chromium）；手部关键点覆盖层（vision_msgs）仅作用于显示画面，不改变 bag 内保存的原始图像；
- **3D 火柴人骨架**（IK 手臂 + 21 点手部骨架）：每只手一条"肩→肘→腕"两段骨骼（肘部由固定臂长 IK 解算合成，非追踪数据）+ 锚定在腕部位姿上的手部关键点骨架，手部形状来自手部检测的 2D 关键点（无深度，归一化后加合成 z 偏移）；按 teleop role 独立维护"连续命中 N 次才出现、断检保持上一姿态一段时间才消失"的生命周期，抑制手部检测逐帧漏检导致的闪烁；**已知限制**：检测左右手分类本身不稳定，平滑后钉住的方向未必对应物理左右手，如需精确对应需要额外的位置类信号；
- **Stick-figure 模式**（`/settings` 页全局开关）：开启后 3D 场景不加载 GLB 相机模型，改用三个角色配色的大圆点（头/双手）表示位姿，骨架线成为画面主体；开关状态随 pose 广播下发，双向自动生效；
- WebSocket ~15Hz 推送全量 pose/轨迹（坐标精度截断：位置 1e-5、轨迹 1e-4，控制 payload；2026-07-15 从 20Hz 降频，广播抖动主因是 GIL 竞争而非序列化耗时）；3D 场景渲染循环独立限速 20fps（匹配广播频率，避免半数帧重绘相同数据）、硬件缩放 1.4（降低与多路 WebRTC video 元素共用的浏览器合成线程负载）；
- WS 假死自动重连：连接 OPEN 但 >4s 无消息则主动 close 走重连路径；
- 对齐控制面板：Start/Stop Alignment 按钮，实时显示对齐状态与每路相机 tag 数/阶段（见 3.2）；
- 回放期间显示包内轨迹（来源由话题名区分，`/bagplay/...` 影子订阅，与实时话题互不干扰），Go Live 一键切回实时。

### 3.2 在线对齐标定（Live Alignment）

目标：求每路相机 `VIO world → board_center` 的 4×4 锚定变换；标定完各自锁定、持久化（`config/alignment/live_alignment_state.json`），重启自动加载。

- **标定板**：官方 Kalibr AprilGrid 6×6（36h11）。⚠️ OpenCV 配置语义换算：`marker_separation_m` 需按 `config/board_calibration.json` 实际标定值（检测黑框间距，非 Kalibr 规格页的白色通道尺寸）、`board_id_layout=row_mirrored`（apriltag/Kalibr 角点约定透过 OpenCV 视角为行镜像）。详见[校准原理与参数](校准原理与参数)。
- **板位姿求解**：`matchImagePoints` → `solvePnPRansac`（剔除误检 tag）→ IPPE 双解消歧（平面双解翻转防护，可用倾角 ~±75°）→ LM 精化 → 重投影 RMS 门控（2.0px）。
- **逐样本锚定**：每帧检测配对该帧时间戳插值的 VIO 位姿生成锚候选，MAD 剔除离群 + 锚散布硬顶（0.05m/3°），凑够 12 内点平均出解；校准**不要求静止**。
- **质量数字化**：每次出解带 `anchor_rms=XXmm/X.XXdeg`（毫米级为佳），日志 `/tmp/insight_live_alignment.log`。
- 串行多相机：谁先看到板校谁，一次锁一台。

### 3.3 录制页（`/recording`）

- `Refresh Topics` 按当前 DOMAIN 发现 live topic，按相机分组、支持整组勾选；
- 自定义包名（默认 `insight_record_YYYYMMDD_HHMMSS`），Start/Stop 进程内 rosbag 录制；
- 系统负载指示（1 分钟 load 对容器 CPU 配额，绿/黄/红提示掉帧风险）；
- 输出目录优先级：CLI `--rosbag-dir` > `INSIGHT_ROSBAG_DIR` > `config/post_processing.json` > `rosbags/`；
- **断电录制恢复**：存储用 WAL + `synchronous=OFF`（`config/rosbag_storage_sqlite3.yaml`），断电只丢最后几秒未刷盘数据、不会整包损坏；开机自动扫描 `rosbags/_staging/` 抢救断电孤儿（`RecordingManager.start_orphan_recovery`），已合并恢复的孤儿不会在下次开机重复处理。

### 3.4 Bags 页（`/bags`）

扫描 rosbag 目录 metadata.yaml：路径/大小/时长/消息与 topic 数/完整性(integrity)/评分(scored)/优化(optimized) 状态；支持删除、回放（playback，回放时 3D 页显示包内轨迹，Go Live 切回实时）。metadata.yaml 解析已切换为 libyaml `CSafeLoader`（较纯 Python 解析快约 10 倍），包数多时的列表刷新性能已明显改善；mtime 缓存暂未实现，仍是每次刷新全量重新解析。

### 3.5 轨迹评分页（`/scoring`）

单个 **Scoring** 按钮触发两步：先跑录制完整性校验（几秒出结论），报告保留显示，随后无论完整性结果如何都自动启动轨迹打分任务（两步曾是各自独立的按钮，2026-07-13 合并为一次点击）。

**完整性校验**：对包内每个 topic 统计实收消息数、实测频率、丢失百分比、最大断口位置，与 `check_bag.py`/`analyze_bag` 引擎共用逻辑；结果落盘 `outputs/results/integrity/`，`/bags` 列表据此显示绿色 `complete` / 红色 `incomplete` / 灰色 `unverified` 徽章。

**轨迹打分**（对 rosbag 的 VIO 协方差做录制质量打分，面向训练数据整段 episode 消费）：

- 自动发现包内所有 `PoseWithCovarianceStamped` topic，逐路打分；
- **主分**：协方差迹整体水平（log10 p50/p90 均值）经机群定标 logistic 映射（定标锚：本机群历史中位 ≈1.8e-4 → 75 分，σ=0.412 decade），分数呈钟形分布；
- **尖峰罚分**（阈值 = 自身中位 ×8，按连续段分组）：瞬时（≤2 帧）每段 −1.5 封顶 −5；成段（≥3 帧）**每秒坏时长 −35 不封顶**；坏段 >1s 总分封顶 40（episode 作废）；
- 输出分项明细：base_score、两类罚分、坏段数/时长/最长段、usable_fraction，前端卡片逐路展示；
- 结果落盘 `outputs/results/scores/`。

### 3.6 轨迹优化页（`/optimization`，COLMAP 编译进镜像，开箱即用）

选包 + 选相机 → 调 COLMAP pipeline（`looper-vio-colmap-handoff`）做视觉重建轨迹优化；进度/日志实时展示，结果 3D 对比原轨迹；run 结果持久化可重新加载。

### 3.7 设置页（`/settings`）

- 每路相机 avatar 模型下拉框：**当前暂时锁定禁用**（disabled + "(locked)" 提示，2026-07-13），后端 API 保持可用，恢复入口是 `app.js` 里的 `AVATAR_MODEL_SWITCHING_LOCKED` 开关；模型缩放/旋转/偏移仍只能改配置文件生效；
- **Stick-figure 模式全局开关**（2026-07-15 新增，见 3.1）：关闭时 3D 场景与该功能上线前完全一致（只有 GLB 模型）；
- 夹爪开合跟踪（gripper tracking）开关与参数、手部关键点覆盖层开关；
- 后端重启按钮（改需重启的配置后一键重启并自动等待回连）。

### 3.8 Qt 原生监控窗口（宿主机）

`multi_camera_dashboard_qt.py` + `open_monitor_dashboard.sh`：精确左半屏（`Qt.X11BypassWindowManagerHint` 绕过 GNOME workarea 钳制），与右半屏 kiosk 3D 页拼成整屏监控台；支持 NV12 全彩解码。Kiosk 浏览器为 Firefox（镜像内置，非 root 用户运行以消除沙箱警告条）。

### 3.9 部署与启动

- `run_dashboard.sh`：`docker compose up -d` + 健康检查 + 相机数据等待（DDS stale participant 自动重启一次，watchdog 现在会先检查相机 USB 链路物理是否存在，避免"无相机的机器放 bag 回放"场景下误判掉线重启整个后端）；`--jetson` 额外拉起容器内 Firefox kiosk 全屏 3D 页；
- 远程访问：SSH 隧道 `ssh -L 8765:localhost:8765`，不暴露端口；
- 客户机升级：`deploy/update.sh <镜像tar>`，一键 load + 切版本 + 健康检查，旧镜像保留供 `--rollback`；全新设备首装、打包发布流程见[部署与发布手册](部署与发布手册)。

### 3.10 辅助工具

| 工具 | 用途 |
|---|---|
| `scripts/monitor_camera_topics.py` | 三路相机 topic 接收健康度（fps/最大帧间隔/掉线计数） |
| `scripts/reboot_cameras.sh` | 扫描 `169.254.x.x` 自动发现相机并批量重启；发现循环等到齐 `config/cameras.json` 里的相机数（或窗口耗尽）才继续，超时全部用单调 `SECONDS` 计时（不受 Jetson 无 RTC 电池导致的开机 NTP 跳表影响，2026-07-13 修复）；boot 时由 `insight-camera-reboot.service` 自动跑一次 |
| `scripts/traj_score.py` | 评分命令行版（同 3.5 引擎） |
| `scripts/check_bag.py` | 完整性校验命令行版（同 3.5 引擎） |
| `scripts/gripper_tracking.py` / `gripper_calibrate.py` | 夹爪张合识别与标定 |
| `looper_cli/` | 相机设备 OTA/管理 CLI（含批量固件升级脚本） |

## 4. 非功能需求

- **性能**：WS ~15Hz、payload 已做精度截断（新增字段注意别撑回去）；3D 渲染循环限速 20fps + 硬件缩放 1.4；图像走独立 HTTP/WebRTC 通道，WebRTC 编码前 VIC 硬件降采样到 540px 宽；后端 CPU 分解统计（perf_tracker）每 10s 打印；bag 发送侧/接收侧 UDP 内核缓冲均已调至 64MB（发送侧遗漏过一次，导致回放限速在 4-8fps，已修复）；`netdev_max_backlog` 从默认 1000 调到 8192（修复高频 IMU 话题分散丢帧，2026-07-14）；以上宿主机 sysctl 调优均写入 `host_setup.sh` 幂等检查。
- **可靠性**：容器 `restart: unless-stopped`；WS 假死重连；DDS stale participant 自动重启（开机 + 会话中途掉线均覆盖，且门控在相机链路物理存在时才触发）；对齐/录制互不阻塞（对齐 5Hz 定时器独立）；断电录制恢复（WAL + 开机孤儿扫描）。
- **可运维**：健康检查 `/healthz`；对齐诊断日志、kiosk 日志、结果 txt 落盘；运行时产物（alignment state、`__pycache__`）不入库；开机相机重启服务日志 `journalctl -u insight-camera-reboot.service -b`。
- **安全**：仅本机端口 + SSH 隧道访问，无公网暴露。

## 5. 数据与产物

| 路径 | 内容 | 是否入库 |
|---|---|---|
| `rosbags/` | 录制数据包（含 `_staging/` 断电孤儿暂存区） | 否 |
| `outputs/results/{integrity,scores,optimized}/` | 完整性/评分/优化产物 | 否 |
| `config/alignment/live_alignment_state.json` | 对齐锚定持久化 | 否（勿提交） |
| `config/cameras.json` / `board_calibration.json` | 机群与板配置 | 是 |
| `config/rosbag_storage_sqlite3.yaml` | 录制存储参数（WAL + synchronous=OFF） | 是 |
| `web_dashboard/dist/` | 前端构建产物 | 是 |

## 6. 质量要求与验收基线

- 每次代码改动必须真实端到端验证（真实后端 API/WS、Playwright 无头页面 0 console error、rclpy 接真实话题）；测试脚本存 `~/workspaces/insight_capture_tests/`，不入库；
- 对齐验收：`anchor_rms` 毫米级、重投影内点 RMS <2px；
- 评分验收：机群历史分布呈钟形（非两极化），尖峰案例按瞬时/成段正确分档；
- 录制验收：`check_bag.py` / 完整性校验全 topic 丢帧率 ≤0.5%；新设备首次部署后应实测录一段完整校验通过再交付；
- 每次功能/修复推送后同步 wiki 变更日志（做了什么/为什么/怎么验证），改动涉及使用方式时同步更新[使用手册](使用手册)。

## 7. 已知限制与后续方向

- 对齐为一次性锚定，不跟 VIO 长时漂移（候选：板在视野时后台低频校验/软重锚）；
- 三相机对齐后无跨相机一致性交叉校验；
- 评分公式本身只用 VIO 自报协方差，尚无完整性分量（消息率/掉线间隙）与平滑度分量（jerk 异常）——完整性校验目前是独立于打分公式的一道检查（3.5），操作上已合并到同一次点击，但两者数值互不影响；训练管线若改切片消费，可用 `usable_fraction` 输出坏段占比供避开；
- Bags 页列表已换 libyaml 解析（约 10 倍提速），mtime 缓存方案仍未实现，包数极多时仍是全量重新解析；
- 设备间时钟同步依赖（对齐时间戳配对容差 150ms），偏移在运动中校准时转化为误差；
- **3D 手部骨架左右手方向不保证正确**：手部检测本身的左右分类逐帧不稳定，平滑/防抖只解决了"钉住哪个标签"，钉住的标签未必对应物理左右手（镜像概率不为零）；如需精确对应需要额外的位置类信号（如手在头部相机画面中的位置），见 [Changelog 2026-07-15](Changelog-2026-07)。
