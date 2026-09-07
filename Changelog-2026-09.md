# Changelog 2026-09

新条目加在顶部。每条包含：做了什么、为什么、怎么验证的。

---

## 2026-09-07 · 启动脚本优先使用局域网 WebRTC 预览

**提交**：`934067e`（`main`）

- 启动脚本按路由源地址显示局域网 `/3d` 链接，支持 `DASHBOARD_ADVERTISE_HOST` 覆盖，避免误选 Docker 和相机 USB 地址。
- 删除默认单端口 SSH 推荐，说明 H.264 WebRTC 的独立信令与 ICE 媒体连接；仅转发网页会退回低帧率 JPEG。
- 现场确认误连自身的 SSH 进程占用 `8766`，清除该转发后 WebRTC health 恢复可用。
- 验证：shell 语法、diff 检查、实际路由地址和覆盖值检查通过；实际执行 `./scripts/run_dashboard.sh`，三路相机在线，输出 `http://192.168.19.222:8765/3d`。
- 浏览器验证限制：Chromium 页面无 JS 异常，但 Chromium/临时 Firefox 无头测试均未证明连续视频解码；用户电脑端的实际 WebRTC 帧率仍需确认。未将 worker 可用或目标 25 fps 当成实收帧率。

## 2026-09-02 · 录制 U 盘缺失时 Dashboard 自动使用 NVMe 启动

**提交**：`f428aa2`（`main`）

- `run_dashboard.sh` 在 Compose 创建容器前读取实际插值环境，检查配置的录制盘设备、
  宿主目录和挂载来源；U 盘缺失或来源不匹配时，仅为本次启动把 Docker bind source
  切到稳定的本机 `rosbags/`，避免 systemd automount 返回 `ENODEV` 导致容器无法创建。
- 保留 `INSIGHT_ROSBAG_REQUIRED_SOURCE`，让后端原有存储解析继续把该状态识别为 NVMe
  fallback，并通过 `storage.active_path`、`storage.using_fallback` 和
  `storage.fallback_reason` 向操作员公开实际介质；USB 恢复后再次运行启动脚本即可重建
  到 USB 直录。
- 验证：启动器、录制存储和 Web 存储测试 21 项全部通过；全仓 248 项通过，另 2 项为
  既有前端中文和脚本白名单结构检查。现场拔盘状态下 Dashboard 成功创建并上线，容器
  绑定 `/home/nvidia/insight-capture-dashboard/rosbags -> /mnt/insight-recordings`，API 返回
  `active_path=/workspaces/insight_capture/rosbags`、`using_fallback=true`，可用空间约
  214.9 GB。
