# Changelog 2026-07

新条目加在顶部。每条包含：做了什么、为什么、怎么验证的。

---

## 2026-07-09 · 校准精度重构定稿：逐样本锚定 + RANSAC/IPPE 板位姿 + 板几何修正 + 质量门控

> 本条汇总当天三轮迭代（精度重构 → 上线后板几何报错排查 → revert → 复验后重新应用 + 新增 IPPE 消歧）的**最终生效版本**。方法与参数细节见专题页《[校准原理与参数](校准原理与参数)》，本条只记录问题、结论与验证数据。

**最终提交**：`5a78060`+`b87cadc`+`3bc867c`+`e6511b2`（deploy/lite）/ `755c581`+`ab185ba`+`b4f934c`（deploy/lite-779） · `scripts/live_alignment.py`、`config/board_calibration.json`（中间夹了一次 revert `36a2f6f`/`c456562`，后确认 revert 理由不成立而恢复，见下）

**起因**：校准完三个模型相对位置有可见偏差，且现场反馈"依旧很不精确、可用视角苛刻"。定位到三个独立问题，全部已解决：

1. **锚定只用单帧 VIO 噪声**：旧代码对 12 个板位姿样本取平均，但锚定时只配对最后一帧检测时刻的单个 VIO 插值位姿，把那一瞬间的 VIO 噪声原封不动烙进整个会话。→ 改为**逐样本锚定**：每帧检测各自配对该帧时间戳插值出的 VIO 位姿，独立生成锚候选，MAD 剔除离群后取最近 N 个内点平均；副作用是锚在相机运动中理论为常量，**校准不再要求静止**。
2. **板几何配置与实物不符**：`marker_separation_m` 填的是 Kalibr 规格页的白色通道尺寸（16.5mm），但 OpenCV `GridBoard` 要的是检测黑框之间的距离（16.5 + 两侧各 6.9mm 印刷黑边 ≈ 30.5mm）；同时实物板（官方 Kalibr AprilGrid）行内 id 顺序与 OpenCV `GridBoard` 的标准假设相反（row-mirrored）。**板和官方参数本身都没错，错在这两处语义换算**——此前所有校准用的都是这个错误几何算出的垃圾位姿（重投影残差 ~110px），这才是"校准精度不够"的真正根源。中途曾因怀疑"改了官方板参数"而被 revert，之后用两种独立方法（逐 tag IPPE 重建实物几何；纯单应、不依赖内参的测量）在不同实拍帧上分别复验，结论一致，遂恢复该修复。
3. **板位姿求解无质量指标 + 平面双解容易翻转**：`estimatePoseBoard` 把所有角点一股脑丢 PnP，一块误检 tag 就能拉歪整个解，且无重投影误差可查；另外平面板 PnP 天生有两个解，斜视角下迭代解常年选错分支，且翻转解还能蒙混过重投影门控。→ 改为 `matchImagePoints` → `solvePnPRansac` 剔除误检 → `solvePnPRefineLM` 细化 → `solvePnPGeneric(SOLVEPNP_IPPE)` 在 RANSAC 内点上取双解按残差选正确分支（次优分支同样达标且转角差 >20° 时判定真歧义，整帧丢弃）→ 重投影 RMS 超限直接丢帧。
4. **质量硬顶** 与 **数字化**：锚候选相对平均锚的 RMS 偏差超过 `anchor_max_translation_std_m` / `anchor_max_rotation_std_deg` 直接拒绝出解（状态 unstable），不再用旧的、且被放宽到形同虚设的 `max_translation_std_m` / `max_rotation_std_deg`（已删除）；每次出解在日志/结果文件里打印 `anchor_rms=XXmm/X.XXdeg` 供现场判断质量。

**验证数据汇总**：

- 板几何 A/B（实拍帧全角点重投影 RMS，两帧独立）：标准布局+16.5mm 120.2/115.4px → 镜像布局+30.5mm **2.4/2.2px**；生产 RANSAC 内点路径 1.29/1.36px，稳定低于 2.0px 门控。
- 精度蒙特卡洛（合成数据 200 轮/场景，4mm 检测噪声+4mm VIO 噪声，对照真值锚）：静止中位误差 6.2mm→**2.6mm**，p95 12.1mm→**4.7mm**；举板移动 0.5m 时旧法 280mm（不可用）→新法 **2.5mm**；巨噪声/tag 污染场景 100/100 轮正确拒绝或抗污染出解。
- 视角/翻转蒙特卡洛（60 轮/格，0.4px 噪声+5% 离群 tag，通过率/翻转率）：40°/2m 93%/7%→100%/0%；55°/2m 42%/58%→**93%/2%**；65°/2m 2%/98%→**90%/2%**；75°/2m 0%/100%→**90%/0%**。可用视角约从 ±40° 扩展到 ±75°。
- 端到端：实机校准 `CALIBRATED insight7_b | anchor_rms=0.4~0.6mm/0.00deg`，20/20 内点，稳定 tracking；重启后端 Playwright 无头验证页面 0 console error。

**运维提醒**：旧的 `live_alignment_state.json` 是错误几何算出的垃圾解，已备份为 `*.bak-20260709-wrongboard`，**升级后需重新现场校准一次**；deploy/lite（insight3 红外机群，另一块物理板/另一台相机）几何参数已按同样方法复验通过，deploy/lite-779（insight7/9 彩色机群）几何参数当天已用实测确认。

---

## 2026-07-09 · Qt 面板 NV12 红外流显示黑白

**提交**：`fae3847`（deploy/lite）/ `d3747c6`（deploy/lite-779） · `scripts/multi_camera_dashboard_qt.py`

**问题**：insight3 机群（红外 infra1 流，NV12 编码）下启动 `open_monitor_dashboard.sh`，Qt 面板画面是黑白的。根因：Qt 版的 `_convert_ros_image` 没有 nv12 分支，走到通用 step 兜底逻辑——它只读 `msg.height` 行数据，恰好就是 NV12 的 Y（亮度）平面，色度（UV 平面）被整个丢弃。Web 版同样的坑 7 月 7 日已在 `8fc6556` 修过（当时实测 insight3_b 有真实逐帧色度，不是无彩信号），但那次只改了 web 版，Qt 版漏了。

**修复**：移植 web 版逻辑到 Qt 版——从数据长度推导真实缓冲行数（部分驱动的 `msg.height` 报的是亮度高度而缓冲有 1.5 倍行数），`COLOR_YUV2RGB_NV12` 全彩解码（Qt 管线内部是 RGB，与 web 版的 BGR 不同）。

**验证**：合成已知色度的 NV12 帧精确还原（橙 [255,128,0]/蓝 [0,128,255]，测试脚本 `test_qt_nv12_decode_20260709.py`）；mono8 灰度直通不受影响；实机重启 Qt 面板截图确认 insight3_a/b 全彩显示。

**教训**：双端（web/Qt）共用的解码逻辑分裂在两处实现，修一处漏一处——第二次踩了。后续值得把图像解码统一抽到共享模块。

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
