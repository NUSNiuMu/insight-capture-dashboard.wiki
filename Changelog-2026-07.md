# Changelog 2026-07

新条目加在顶部。每条包含：做了什么、为什么、怎么验证的。

---

## 2026-07-09 · 3D 视图 WebSocket 假死自动重连

**提交**：`d2294b9`（deploy/lite-779）/ `6be7d67`（deploy/lite） · `web_dashboard/src/app.js`

**问题**：后端容器重启后，浏览器端的 WebSocket 可能进入 TCP 半开状态——连接不再送数据，但也永远收不到 close 帧，`ws.onclose` 不触发。原有重连逻辑只挂在 `onclose` 上，于是 3D 视图永久卡死在最后一帧（三个模型全部不动），必须手动切到别的页面再切回来（= 整页刷新）才恢复。

**修复**：记录最近一次收到消息的时间，每秒检查一次：连接状态是 OPEN 但超过 4 秒没有任何消息（正常节奏约 20Hz），就主动 `close()` 强制走已有的 onclose 重连路径。

**验证**：容器内 Playwright 无头加载 `/3d` 页面，确认控制台零报错、模型与图例正常渲染。

**教训（附带事故）**：第一版把 `let activeWs` 声明放在了顶层 `connect()` 调用之后，`let` 暂时性死区导致整个 module script 抛 ReferenceError 中断——app.js 是所有页面共享的单脚本，结果所有页面全白。改顶层代码务必声明在使用之前，改完用 Playwright 实测再宣布修复。

---

## 2026-07-09 · 轨迹显示卡顿：payload 坐标精度截断

**提交**：`564b649`（deploy/lite-779）/ `2a87eb5`（deploy/lite） · `scripts/multi_camera_dashboard_web.py`

**问题**：轨迹明显卡顿不实时，但相机图像不卡。排查发现 WebSocket 每次广播（约 20Hz）都重发完整轨迹历史（最多 300 点 × 3 个位姿），坐标是未截断的 float64（约 17 位有效数字），单条消息约 60KB。服务端 JSON 序列化 + 客户端解析渲染这个体量、每秒 15~20 次，实测消息间隔最大 141ms（应为 50ms）。图像走独立 HTTP/JPEG 通道所以不受影响。

**修复**：位置/四元数保留 5 位小数（0.01mm 精度），轨迹点保留 4 位小数（0.1mm 精度）——远超显示所需精度。

**验证**（WebSocket 实测对比）：

| 指标 | 修复前 | 修复后 |
|---|---|---|
| 平均消息大小 | 59.7KB | 26.6KB |
| 平均发送间隔 | 76.8ms | 60.5ms |
| 最大间隔（卡顿峰值） | 140.9ms | 75.3ms |

---

## 2026-07-09 · Qt 监控窗口精确左半屏

**提交**：`26d8d79`（deploy/lite-779）/ `e5cba5c`（deploy/lite） · `scripts/multi_camera_dashboard_qt.py`

**问题**：`open_monitor_dashboard.sh` 打开的 Qt 监控窗口不是标准的半个屏幕。根因是宿主机桌面是 GNOME（顶栏 + 左侧 Dock），Mutter 把普通窗口钳制在 `_NET_WORKAREA`（可用工作区）内：代码请求 `(0, 0, 960, 1080)`，实际落在 `(70, 27, 960, 1053)`。

**修复**：窗口本就是无边框 + 自绘标题栏拖动的 kiosk 风格，加 `Qt.X11BypassWindowManagerHint` 完全绕过窗口管理器布局。

**验证**：`xwininfo` 确认窗口精确落在 (0,0) 960×1080；截图确认与右侧 3D 仪表盘严丝合缝拼成整屏。

---

## 2026-07-09 · 镜像过期导致后端崩溃循环（运维记录，无代码改动）

**问题**：`run_dashboard.sh --jetson` 卡在等待健康检查。容器日志报 "rclpy is not available in this environment" 并无限重启。真实原因：`git pull` 拉到的新代码 import 了 `vision_msgs`（手部关键点覆盖层用），但本地镜像是 7 月 1 日构建的，没装 `ros-humble-vision-msgs`（7 月 6 日才加进 Dockerfile）。顶部的 `try/except` 把一切 import 失败都误报成 rclpy 缺失。

**处理**：`docker compose build` 重建镜像 + `docker compose up -d` 重建容器。

**经验**：拉代码后如果 Dockerfile 有变更（`git log -- Dockerfile` 检查），必须重建镜像；"rclpy is not available" 的报错要先怀疑是别的包缺失。
