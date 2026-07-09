# Changelog 2026-07

新条目加在顶部。每条包含：做了什么、为什么、怎么验证的。

---

## 2026-07-09 · 恢复板几何修复与精度重构（独立复验），并修平面板双解翻转（IPPE 消歧）

**提交**：`3bc867c` + `e6511b2`（deploy/lite）/ `b4f934c`（deploy/lite-779，仅 IPPE，几何修复该分支未被 revert） · `scripts/live_alignment.py`、`config/board_calibration.json`

**背景**：deploy/lite 分支上，7 月 9 日白天的板几何修复（`b87cadc`）和精度重构（`5a78060`）被 revert（`36a2f6f`/`c456562`），理由是"板是官方的、参数按官方给的"。用户反馈校准依旧很不精确、可用视角苛刻。

**复验（与白天不同的独立方法）**：不复用之前的逐 tag IPPE 测量，改用**纯平面单应、不依赖相机内参**的方法，在两张保存的 insight7_b 实拍帧（29/27 块 tag）上重测：

- gap/L 比例实测 0.554–0.576，配置 16.5/55=0.30 —— 与白天结论一致；
- 行内 id 顺序与 tag 自身 x 轴相反（row-mirrored），两帧一致。

四种板模型 A/B 拟合（全角点重投影 RMS，`test_board_model_ab_20260709.py`）：

| 板模型 | board_frame | board_frame2 |
|---|---|---|
| 标准布局 + S=16.5mm（revert 后配置） | 120.2 px | 115.4 px |
| 镜像布局 + S=30.5mm（被 revert 的修复） | **2.4 px** | **2.2 px** |

**与"官方板"的和解**：板确实是官方 Kalibr AprilGrid（tagSize=55/tagSpacing=0.3，见《校准原理与参数》），**官方参数没错，错的是语义换算**——OpenCV `marker_separation_m` 要填检测黑框之间的距离（≈30.5mm），不是 Kalibr 规格页的白色通道 16.5mm；Kalibr/apriltag 的 id 起点与角点顺序约定透过 OpenCV GridBoard 视角看就是 row_mirrored。据此恢复两个被 revert 的提交（revert-of-revert），生产求解路径实测内点 RMS 1.29/1.36px，2.0px 门控通过有余量，白天"零样本"症状不会复发。

**新修复（IPPE 双解消歧）**：平面板 PnP 有两个解，`solvePnPRansac(ITERATIVE)` 只返回一支，斜视角下经常落到错误分支，且**翻转解也能通过重投影门控**混进样本窗口——这是"可用校准视角苛刻"的主要残留原因。改为在 RANSAC 内点上用 `solvePnPGeneric(SOLVEPNP_IPPE)` 取双解，按残差选分支；若次优分支也在门控内、残差在最优 1.4 倍内且转角差 >20°（真歧义视角），整帧丢弃。

**验证**（蒙特卡洛视角扫描，60 轮/格，0.4px 噪声 + 5% 离群 tag，`test_view_angle_sweep_20260709.py`，通过率/翻转率）：

| 倾角/距离 | 修复前 | 修复后 |
|---|---|---|
| 40° / 2m | 93% / 7% | 100% / 0% |
| 55° / 2m | 42% / 58% | **93% / 2%** |
| 65° / 2m | 2% / 98% | **90% / 2%** |
| 75° / 2m | 0% / 100% | **90% / 0%** |

接受解的中位转角误差 ≤0.3°、平移毫米级；实拍帧回归不变。可用视角从约 ±40° 扩展到约 ±75°（近距离大倾角受板出画幅的物理限制）。

**运维**：旧状态文件是错误板模型算出的垃圾解，已移到 `live_alignment_state.json.bak-20260709-wrongboard`，**需要重新做一次现场校准**。另发现容器日志流 16:53 起断流（早于本次改动），`docker compose down + up` 重建后恢复。页面 Playwright 无头验证 0 console error。

---

## 2026-07-09 · Qt 面板 NV12 红外流显示黑白

**提交**：`fae3847`（deploy/lite）/ `d3747c6`（deploy/lite-779） · `scripts/multi_camera_dashboard_qt.py`

**问题**：insight3 机群（红外 infra1 流，NV12 编码）下启动 `open_monitor_dashboard.sh`，Qt 面板画面是黑白的。根因：Qt 版的 `_convert_ros_image` 没有 nv12 分支，走到通用 step 兜底逻辑——它只读 `msg.height` 行数据，恰好就是 NV12 的 Y（亮度）平面，色度（UV 平面）被整个丢弃。Web 版同样的坑 7 月 7 日已在 `8fc6556` 修过（当时实测 insight3_b 有真实逐帧色度，不是无彩信号），但那次只改了 web 版，Qt 版漏了。

**修复**：移植 web 版逻辑到 Qt 版——从数据长度推导真实缓冲行数（部分驱动的 `msg.height` 报的是亮度高度而缓冲有 1.5 倍行数），`COLOR_YUV2RGB_NV12` 全彩解码（Qt 管线内部是 RGB，与 web 版的 BGR 不同）。

**验证**：合成已知色度的 NV12 帧精确还原（橙 [255,128,0]/蓝 [0,128,255]，测试脚本 `test_qt_nv12_decode_20260709.py`）；mono8 灰度直通不受影响；实机重启 Qt 面板截图确认 insight3_a/b 全彩显示。

**教训**：双端（web/Qt）共用的解码逻辑分裂在两处实现，修一处漏一处——第二次踩了。后续值得把图像解码统一抽到共享模块。

---

## 2026-07-09 · 板几何配置错误：历史校准精度差的真正根因

**提交**：`ab185ba`（deploy/lite-779）/ `b87cadc`（deploy/lite） · `scripts/live_alignment.py`、`config/board_calibration.json`

**现象**：精度重构上线后，把 insight7_b 对着标定板校准，一个样本都收集不到（stage 一直 `pnp_fail`）。

**排查过程**（对着 7_b 实时帧逐步下钻）：

1. tag 检测正常（30 块），但新加的 RANSAC 求解 0 内点，连 IPPE/EPNP/SQPNP 都全灭，8px 阈值也不行；
2. 老的 `estimatePoseBoard` "能出解"，但用它的解反投影 `matchImagePoints` 的配对，残差 **~110px**——说明这个解本身就是垃圾，只是老代码没有任何质量指标，从来没人发现；
3. 用逐 tag 独立位姿（IPPE_SQUARE）重建实物板几何：**tag 中心间距实测 85.6mm，配置推算 71.5mm**（marker 55 + separation 16.5）——间距配置错了约 20%；
4. 修正间距后仍失败 → 继续查布局：**实物板每行内的 id 是从右往左排的**（id+1 沿 tag 自身 -x 方向），是 GridBoard 标准假设的行内镜像。镜像布局无法被任何刚体位姿拟合，这才是所有求解器全灭的原因。

**结论**：`board_calibration.json` 的板几何从一开始就和实物不符（布局镜像 + 间距错 20%）。之前所有校准用的都是 ~110px 残差的垃圾板位姿——**这就是"校准精度不够"的根本原因**。新加的重投影门控其实工作正常：它正确地拒绝了垃圾解，把这个潜伏的配置错误暴露了出来。

**修复**：

- 新配置键 `board_id_layout: "standard" | "row_mirrored"`，`row_mirrored` 时用行内反向的物点重建板对象；
- `marker_separation_m: 0.0165 → 0.0305`（实时帧上扫描 27–34mm，内点数峰值、单点中位误差最低点均在 30.5mm）。

**验证**：实机校准立即成功——`CALIBRATED insight7_b | anchor_rms=0.4~0.6mm/0.00deg`，20/20 内点，稳定 tracking。锚散布亚毫米级。

**遗留**：~~`marker_length_m=0.055` 需实物确认~~ → 已确认（标准标定板，黑框实测 55mm，白边间可见间隔实测 16.5mm——与图像标定完全自洽：OpenCV 的 separation=黑框间距=16.5+两侧白边各 6.9mm≈30.3mm。原配置错误正是把可见间隔 16.5 当成了 OpenCV 参数）。deploy/lite 那台机器如果用的是另一块板，需在那台机器上重新验证布局与间距（校准时看 anchor_rms 即可判断）。

---

## 2026-07-09 · 校准精度重构：逐样本锚定 + RANSAC 板位姿 + 质量门控

**提交**：`755c581`（deploy/lite-779）/ `5a78060`（deploy/lite） · `scripts/live_alignment.py`、`config/board_calibration.json`

**问题**：校准完三个模型的相对位置有可见偏差。分析发现三个精度弱点：

1. **锚定只用单帧 VIO**：旧代码把 12 个板位姿样本做了平均，但最后锚定时只配对最后一帧检测时刻的单个 VIO 插值位姿——那一瞬间的 VIO 噪声原封不动烙进整个会话。
2. **板位姿求解无质量指标**：`estimatePoseBoard` 把所有检测角点一股脑丢进 PnP，一块误检的 tag 就拉歪整个解，且没有重投影误差可看。
3. **散布门控管错了对象且被放宽过**：门控作用在"板→相机"样本散布上，相机移动会被当成噪声（隐含要求校准时保持静止，戴在头/手上很难做到）；779 分支上这组参数还被放宽到 0.2m/6°，形同虚设。

**修复**：

- **逐样本锚定**：每帧检测配对**该帧时间戳**插值出的 VIO 位姿，独立生成一个锚候选；MAD 剔除离群后取最近 12 个内点平均。锚在相机运动中理论上是常量，所以**校准不再要求静止**，轻微移动反而增加视差可观测性。
- **RANSAC + 重投影门控**：`matchImagePoints` → `solvePnPRansac`（自动踢坏 tag 角点）→ LM 细化 → 内点 RMS 重投影误差超过 `max_reprojection_error_px`（新键，2.0px）的帧直接丢弃。
- **散布硬顶**：选出的锚内点 RMS 偏差超过 `anchor_max_translation_std_m` / `anchor_max_rotation_std_deg`（新键，0.05m / 3°）就拒绝出解（状态显示 unstable）——MAD 门槛自适应数据，单靠它挡不住整体均匀的坏窗口。旧的 `max_translation_std_m` / `max_rotation_std_deg` 两键废弃删除。
- **质量数字化**：CALIBRATED 日志、调试状态、结果 txt 都带 `anchor_rms=XXmm/X.XXdeg`，每次校准自报质量。

**验证**（合成数据蒙特卡洛 200 轮/场景，4mm 检测噪声 + 4mm VIO 噪声，对照真值锚；测试脚本在 `~/workspaces/insight_capture_tests/test_alignment_precision_20260709.py`）：

| 场景 | 旧方法（单帧锚） | 新方法（锚平均） |
|---|---|---|
| 静止，中位误差 | 6.2mm | **2.6mm** |
| 静止，p95 误差 | 12.1mm | **4.7mm** |
| 移动 0.5m，中位误差 | 280mm（不可用） | **2.5mm** |
| 巨噪声（5–8cm） | — | 100/100 轮正确拒绝出解 |
| 污染 2 块 tag（±40px） | 位姿被拉歪 | RANSAC 全部剔除，位姿不受影响 |

端到端：重启后端后启动真实校准流程，三相机图像 5Hz 正常进入检测循环、状态机正常、无崩溃（板不在视野，完整出解路径由合成测试覆盖）。

**注意**：`display_axis_alignment=true`（779 现配置）时锚的 yaw 分量随相机朝向规范化，运动中校准需要相机 yaw 基本稳定（纯平移没问题）；yaw 大幅变化时散布硬顶会自动拒绝出解，不会出错解。下次实机举板校准时，留意日志里的 `anchor_rms` 数字即可评估本次校准质量。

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
