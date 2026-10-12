# Changelog 2026-10

新条目加在顶部。每条包含“做了什么、为什么、如何验证”。

---

## 2026-10-12 · 收紧视频列并扩大 Native 3D 视图

**提交**：[`80c5553`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/80c5553)（`feat/egohalo-native`）。

- 固定 2∶1 分栏造成竖屏视频两侧留白。现按源图像比例和可用高度计算视频列宽度，取消左右视频内边距，完整等比例显示，把多余宽度交给 3D。
- 真实 2560×1440 全屏：视频区约 1245 px、3D 1274 px；六路的水平空余均小于 1 px，仅有布局取整。窗口缩放后视频区约 685 px、3D 875 px，六路继续渲染、三个模型加载成功，无 QML 绑定循环或递归布局错误。
- 隔离目录 Qt 构建通过，日常 `.native-build/insight-native` 已更新，默认 `./native_dashboard/run.sh` 保留唯一窗口并关闭诊断；采集和建图服务未重启。网页构建通过，dist 无变化。缺少视频尺寸的回放保留原分栏宽度。
- 截图、窗口诊断和更新前二进制归档于 `~/workspaces/insight_capture_tests/native_layout_20261012/`。

## 2026-10-12 · Ego 四路建图、Insight3 匹配与模型坐标修复

**提交**：[`7235d43`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/7235d43)（`feat/egohalo-native`）。[完整说明](https://github.com/NUSNiuMu/insight-capture-dashboard/blob/feat/egohalo-native/docs/EGOHALO_MAPPING.md)。

- Ego 四路只各解码一次，形成前置、左重叠、右重叠三组独立去畸变双目；四个物理相机都提供定位参考，地图与 BA 使用各组内外参及投影矩阵。标定版本不一致停止新观测，完整新标定使旧地图、参考和修正失效。
- Insight3 独立探索参考视角并保持成功视角积累一致性；在匹配前过滤低置信度对应，地图成熟后继续图像参考帧匹配，失败再走全局描述子。保留原 PnP、覆盖和 3/5 多帧门限，区分真正地图匹配与仅 VIO 外推。
- 用户完成现场运动后生成确认地图，最后观察为 827 点。Qt 原先仍显示三套独立原始 VIO，已接入统一地图位姿；用户确认 B 相对头部位置正确。没有用模型偏移补偿坐标错误，也没有修改设备固件。
- 127 项回归及 5 组 ROS/配置启动检查通过。最终 30 秒状态采样按源图像时间戳去重：A 29/29、B 30/30 通过；内点 13–16 / 16–20，重投影误差 0.617–1.368 / 1.112–1.942 px。独立 6 秒三路全局位姿各收到 180 条消息，同一地图坐标。
- 日常默认 Qt 保留，一套服务栈运行。`native-qt-stable-2026-10-10` 标签未变。测试、标定、真实匹配输入、配置备份和截图归档于 `~/workspaces/insight_capture_tests/egohalo_mapping_20261012/`。绝对精度、模型安装外参测量、完整运动范围和长期漂移仍待专门验收。

## 2026-10-10 · 本机 Qt 直接预览与姿态更新优化

**提交**：[`53c03bd`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/53c03bd)（`feat/egohalo-native`）。优化前稳定基线仍为 [`native-qt-stable-2026-10-10`](https://github.com/NUSNiuMu/insight-capture-dashboard/tree/native-qt-stable-2026-10-10)。

- 本机 Qt 复用现有 ROS reader，经 loopback 直接消费 Insight3 原始图像和 Ego 原始 H.264；省掉本机编码/WebRTC 中转，网页与远程 Qt 保留旧链路。默认入口仍为 `./native_dashboard/run.sh`，`INSIGHT_NATIVE_TRANSPORT=webrtc` 可作对照。
- 任务/录制状态读盘移到线程并缓存统计；隐藏或不变轨迹跳过几何更新，夹爪节点缓存，保留显示轨迹最多 4096 点、完整录制不抽稀。离线视频释放连接、恢复后自动重连。
- 116 项 Python 回归与 Qt C++ 检查通过；保存的 Ego H.264 六路隔离实窗、三模型、回放暂停/跳转/继续/返回实时、离线连接恢复通过。
- 真实 Insight3 A/B 90.10 秒输出 29.99/30.00 FPS，主机预览队列接收到 sink 入口 P95 8.92/8.33 ms，最大帧间隔 51.18/43.61 ms；不是曝光到屏幕扫描延迟。姿态推送约 30 Hz、最长间隔 53.95 ms；任务/录制状态抽样最大 10.37/12.40 ms。
- 实机 Qt 旧 WebRTC 显示对照通过；开发 Chromium 不支持 H.264，网页检查显式禁用 RTC，验证 JPEG/API/WS 与 Qt 共存，无页面异常，未声称网页 H.264 呈现验收。默认客户端与唯一服务栈已部署，逐帧诊断关闭。
- Ego 实物重连、运动统一定位、长期六路录制、光学端到端验收仍待安排。详见 [性能记录](https://github.com/NUSNiuMu/insight-capture-dashboard/blob/feat/egohalo-native/docs/NATIVE_PERFORMANCE.md)；数据、二进制与脚本归档在 `~/workspaces/insight_capture_tests/native_optimization_20261010/`。

## 2026-10-10 · 稳定版本地 Qt 基线

- 标记并推送 [`native-qt-stable-2026-10-10`](https://github.com/NUSNiuMu/insight-capture-dashboard/tree/native-qt-stable-2026-10-10)，对应提交 `723ed28`，名称为“稳定版本地 Qt”。后续性能优化在当前分支继续，标签保持不变。
- 基线验证：108 项回归通过；Ego 离线时 Insight3 A/B 约 90 秒实际输出 29.86/29.92 FPS，窗口内没有超过 100 ms 的 sink 帧间隔。
- 本机另存二进制、配置和 SHA-256 于 `~/workspaces/insight_capture_tests/native_optimization_20261010/stable/`。源码标签不包含未跟踪的现场配置和编译产物。
- 稳定标记限定于已验证行为；Ego 实物重连、运动统一定位和长期六路录制仍待验收。

## 2026-10-10 · 修复 Ego 拔掉后两台 Insight3 断续

**提交**：[`723ed28`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/723ed28)（`feat/egohalo-native`）。

- 抓包定位失效 Ego USB 地址仍被 DDS 通告，Insight3 反复 ARP 查询后出现约 2 秒发送间断；本地域排除 Ego 专用地址，跨域桥接在源地址消失时退出、重新出现时重建。
- 输入/处理 FPS 以墙钟窗口统计，停顿进入分母，避免间断流仍标称 30 FPS。
- 108 项回归与独立 ROS 桥接断开/恢复检查通过；现场约 90 秒 Qt 实测 A/B 29.86/29.92 FPS，观察窗口内无超过 100 ms 的 sink 帧间隔。默认 Qt 和唯一后端已恢复，Ego 实物重连复核待后续。

## 2026-10-10 · EgoHalo Native 接入与单配置低延迟预览

**提交**：[`b97431b`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/b97431b)、[`90e1e82`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/90e1e82)（`feat/egohalo-native`）。

- 新增 Insight3 A/B + EgoHalo 配置、原始 H.264 四路转发/录制/回放、标定去畸变建图输入；视频占约三分之二，轨迹约三分之一。
- 关闭重复测试服务，保留一套 domain 20 运行配置；减少 CDR 拷贝、调度竞争、解码缓冲占用和错误的参考帧缺失恢复。
- 95 项回归通过；实际六路录制、Qt 回放完成。六路在线短测 Ego 约 29–30 FPS，主机接收至显示入口 P95 82–87 ms，不是光学端到端延迟。
- 日常目录和 Native 二进制已更新；Ego USB 在 15:59:56 断开，重连后的最终六路复核仍待进行。运动统一定位与长期录制验收未完成。详见 [EgoHalo 专题](EgoHalo-Native-Qt)。

## 2026-10-10 · 数采背包硬件说明手册

**提交**：[`d6ac89c`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/d6ac89c)（`experiment/qt-native-dashboard`）。

- 新增 12 页硬件说明 PDF、HTML 源、五张安装手册实物图及本机核验记录，并在 README 与 Wiki 提供入口。
- 将电池 D-Tap / 12V 分路、三相机 USB CDC-NCM 网络拓扑与 Orin NX 8GB 本机盘点合并，补全安装、启停、存储、串口/CAN 和排查说明，避免把软件接口存在写成实际硬件已接入。
- 对两份旧文档上电顺序的差异按独立供电开关能力作区分；明确电池容量、线束针脚等仍未确认。
- 验证：12 页 A4、图片全部加载、内容无越界、中文可提取、页码完整，完成逐页目视检查。没有录制验收、没有改变服务或设备配置。
