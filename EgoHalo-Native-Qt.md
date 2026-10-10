# EgoHalo 与 Native Qt

当前候选分支为 [`feat/egohalo-native`](https://github.com/NUSNiuMu/insight-capture-dashboard/tree/feat/egohalo-native)，不是已合并的客户发布。完整说明见 [EGOHALO_NATIVE.md](https://github.com/NUSNiuMu/insight-capture-dashboard/blob/feat/egohalo-native/docs/EGOHALO_NATIVE.md)。

## 做了什么、为什么

- 新增 `jetson-nx-egohalo` profile，Insight3 A/B 加 EgoHalo；运行时只保留一套后端、建图定位服务和一个 Native Qt 窗口，入口仍为 `./native_dashboard/run.sh`。旧 Insight9 profile 仅作可选模板，不同时启动。
- EgoHalo 四路原始 H.264 直接转发和硬件解码，保存原始分辨率；实时显示经 VIC 转为独立缓冲。修复跨域 Python 拷贝/调度和时间戳缺口误判参考帧丢失导致的延迟。
- 界面约三分之二显示视频、三分之一显示轨迹；Insight3 左列两路，EgoHalo 四宫格。
- Ego domain 0 原样转发到现有 domain 20；Insight3 直接接入。双目前置图像按设备标定去畸变供建图，原始录制不去畸变。
- 六路录制与同步回放、三个设备位姿、建图前置状态接入；多路 H.264 的 LeRobot/UMI 导出尚未适配。

## 如何验证

95 项回归检查通过。真实跨域 241 条图像、784 条 VIO 的 CDR 哈希一致；1541 个录制帧核对 H.264 参考关系。约 12 秒六路样本实际在 Qt 回放到结尾，三个模型显示。样本有 3 次源间断、180 个同步选帧重复，质量结果为警告，不能当作无丢帧验收。

单套配置、六路预览和建图同时运行的 25 秒采样：Ego 四路 29.0–29.6 FPS，主机源域接收同一编码帧至 Qt 显示 sink 入口 P95 82.2–86.9 ms，最大 167.2 ms；硬件解码 P95 20.5–22.2 ms。Insight3 约 25 FPS。三路轨迹约 27 Hz；Ego 位姿从源域主机接收至 Qt 应用模型变换 P95 94.7 ms。

上述时延不含相机曝光、设备内部编码、主机订阅前的 USB 传输和显示屏扫描；尚未完成光学源到屏幕延迟验收。

## 当前部署与待验收

2026-10-10 日常目录已切至上述分支和 `jetson-nx-egohalo`，Native 二进制已更新；临时验证容器停止。现场当前预览使用原始 VIO，不能据三个模型可见声称坐标系已经对齐；模板使用统一定位输出，待现场运动建图和精度验收后启用。

迁回日常目录期间，内核在 15:59:56 记录 EgoHalo USB 断开，随后没有重新枚举；源域和目标域短时计数均无 Ego 图像/VIO。最终六路部署复核需重连设备，以上性能数字来自断开前的实测。

修复前迁回日常目录后，仅两台 Insight3 在线时抽测，实际显示约 11 FPS、解码约 5–7 ms，位姿接收也有秒级间断；不能将此前六路结果作为最终环境已达标的结论。去除后端 DISPLAY 的对照未改善，已恢复原启动环境；独立 domain 20 ROS 探针在 6 秒内仅收到 A/B 图像 64/72 帧、VIO 228/196 条，最大到达间隔约 1.99/2.09 秒，证明间断也存在于 Dashboard 之外的接收路径；后续已定位并修复失效 Ego DDS 地址导致的发送停顿，见下节。

原外置录制盘当前不可用，后端沿用 NVMe 回退目录，保留外盘来源检测。切换前 live config 和旧 Native 二进制已备份至本机测试目录。

待验收：现场运动建图、头部与双手统一定位精度及恢复、长时间六路无丢帧录制、光学源到屏幕延迟。没有修改设备固件或设备配置。

## 2026-10-10 · Ego 离线时 Insight3 帧率恢复

提交 [`723ed28`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/723ed28)。Ego 拔掉后，旧 DDS participant 仍保留 `169.254.10.2`，抓包看到 Insight3 A 对该失效地址的重复 ARP 查询；两种 DDS 接收器都复现约 2 秒间断，主机 UDP 缓冲丢包没有增长。刷新唯一 ROS 服务栈后恢复。

新增本地域 Fast DDS 网卡排除规则和 Ego 桥接的 USB 在线生命周期，避免离线 Ego 地址继续进入本地域 DDS 通告。仅候选 profile 启用，用户显式 DDS XML/RMW 配置优先。相机 API 按两秒墙钟统计帧率，把停顿也计入。

108 项回归通过；独立 ROS 域真实验证桥接上线、离线停止和重新上线恢复。部署后约 90 秒实际 Qt 显示 A/B 为 29.86/29.92 FPS，输入中位 30.0、最低 29.5 FPS；观察窗口最大 sink 帧间隔 87.4/90.9 ms，超过 100 ms 的间隔为零。解码 P95 5.6/6.4 ms。诊断缓存中窗口开始前的启动帧另计。以上是显示入口与接收指标，光学端到端验收仍待进行。

恢复默认 `./native_dashboard/run.sh`，逐帧诊断关闭，保留唯一服务栈。用户已确认 Ego 暂时拔下；实物重新接入后的六路复核按用户安排后续进行。
