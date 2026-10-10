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

迁回后仅两台 Insight3 在线时再次抽测，实际显示约 11 FPS、解码约 5–7 ms，位姿接收也有秒级间断；不能将此前六路结果作为最终环境已达标的结论。去除后端 DISPLAY 的对照未改善，已恢复原启动环境；独立 domain 20 ROS 探针在 6 秒内仅收到 A/B 图像 64/72 帧、VIO 228/196 条，最大到达间隔约 1.99/2.09 秒，证明间断也存在于 Dashboard 之外的接收路径；根因及重连恢复仍待验证。

原外置录制盘当前不可用，后端沿用 NVMe 回退目录，保留外盘来源检测。切换前 live config 和旧 Native 二进制已备份至本机测试目录。

待验收：现场运动建图、头部与双手统一定位精度及恢复、长时间六路无丢帧录制、光学源到屏幕延迟。没有修改设备固件或设备配置。
