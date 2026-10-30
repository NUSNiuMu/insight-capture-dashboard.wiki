# Changelog 2026-10

新条目加在顶部。每条包含“做了什么、为什么、如何验证”。

---

## 2026-10-30 · 三相机纠偏与源位姿平移跳变处理

**提交**：[`5ddeaf1`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/5ddeaf1)（`feat/egohalo-native`，Jetson 定位服务已部署）。

- **做了什么**：图像绑定 SDK 同曝光位姿；设备 UTC 不再叠加传输延迟。以相邻运动与 IMU 加速度范围识别超出现有 5 cm 边界的平移修订，在连续坐标中吸收偏移；不限制正常移动速度、不改写原始录制。可靠大重定位也使用现有平滑输出，旋转按相机间距离计入杠杆效应。
- **修正错误**：视觉重算失败只拒绝观测，保留同一滤波器有效预测；只有滤波接受后才提交腕部查询缓存；地图点合并后追踪替换身份，避免未接受结果和丢失关联污染后续更新。没有新增停发、录制前门槛或覆盖率验收标准；新图像40内点、地图重算10内点沿用原值。
- **验证**：五个新包使用冻结图像/特征对照，统计从校准完成后开始，共同输出时刻三组相对位姿的大幅相邻变化均下降；扣除实际运动输入后，额外纠偏单步变化从约73–298 mm降至8.3 mm以内。真实C++几何/缓存/重置、滤波连续性、强加速度/不等间隔、隔离ROS三路订阅测试通过。原始包保留；未运行浏览器预览。
- **解释与现场**：上述变化不是定位RMSE，包含真实运动；平移修订使用运动模型，未补偿SDK旋转突跳，大修正平滑有过渡时间。离线未复现完整在线调度，也未把原1.89m事件称为旧版回放逐帧复现。手机HTTP200，新服务API与二进制指纹已核验；现场EgoHalo USB已断开、腕A NOT_INITED，部署后完整三真机动态录制尚未完成。
- **证据**：`/home/nvidia/workspaces/insight_capture_tests/pose_epoch_fix_20261030/`，见`跳变修复对照.txt`、`paired_relative_steps.json`、`jump_comparison.json`、`deployment_state.json`与测试日志。

## 2026-10-30 · 八路 H.264 硬编录制与起录关键帧

**提交**：[`ceefbb4`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/ceefbb4)（`feat/egohalo-native`，已部署）。

- **做了什么**：头部四路保留 EgoHalo 原始 H.264；四路腕部 NV12 由独立 `recording-h264-encoder` 服务硬编为 Baseline H.264，每路 8 Mbit/s、无 B 帧，保留原始图像时间戳与 frame_id。默认包仅八路图像，定位和预览仍消费原始输入；没有软件编码回退。
- **关键帧与停止**：四个编码器预热完成后才订阅输入；起录恢复 MCAP 写入后请求 IDR，并携带 SPS/PPS，合包从完整可解码关键帧计算共同区间。停止前等待当时已接收帧完成编码；队列溢出、时序回退或编码异常明确报错。本机 HTTP 控制避免 FastDDS/CycloneDDS 服务请求超时；编码统计随包保存。
- **验证**：20 项双端录制/八路合包回归、11 项手机回归通过。真实手机页面连续录制两条，停止后分别约 8.87/6.72 秒保存成功，第二条可立即开始，未自动合包。随后手动合包，共同有效时长 64.633/19.804 秒；八路合计 20,539 帧全部完整解码，输入/输出时间戳与帧数逐一一致，合并包各路首帧均带完整 IDR/SPS/PPS；两条包四路腕部均约 30 Hz、内部缺帧为零。两条包及旧 NV12 话题选择通过回放检查。
- **数据边界**：两条各有一处头部约 66.7 ms 原始采样间隔，Ego 导出原包已存在，编码参考序号连续，合包 CDR 一致；未更改或剔除。编码状态为累计计数，不以累计计数替代包内区间统计。两次录制期间本机测试浏览器预览持续播放，采样显示 CPU 负载较高；结果不作为任意负载下零丢帧保证。用户要求后已关闭测试浏览器，离线检查已结束，原任务已恢复；原始包保留，备用存储告警保留。
- **证据**：`/home/nvidia/workspaces/insight_capture_tests/wrist_h264_switch_20261030/`，包括 `recording_quality.json`、`head_source_gaps.json`、`mobile_record_results.json`、回归日志及实际页面截图。无前端源码或定位算法修改。

## 2026-10-30 · EgoHalo 八路原始图像录制

**提交**：[`dcfc3e1`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/dcfc3e1)（`feat/egohalo-native`）。

- **做了什么**：默认录制保留头部四路 H.264、两腕各两路 NV12，共八路原始图像；移除两路建图校正图像及标定参考图的录制。建图仍使用原有校正输入，CameraInfo、TF、VIO、统一位姿与定位状态保留。双端合包的共同有效区间、时间戳缺帧及完整性检查覆盖全部八路。
- **验证与部署**：真实默认话题构造得到且仅得到八路图像，Jetson 侧四路腕部图像；实际 ROS 域查询八路均有发布者，手机状态接口和建图接口正常。确认两端未录制后重载 Dashboard，建图核心未重启。未新起录制，因此不将发布者检查视为零丢帧证明。
- **H.264 边界**：本机单路 544×640 硬件编码探针通过；腕部仍为 NV12，未切换为四路实时编码。统一八路 H.264 还需验证四路并行编码与录制、建图、预览同时运行时的帧数及时间戳；Jetson 编码仅降低磁盘写入，不能减少腕部源端原始传输量。
- **证据**：`/home/nvidia/workspaces/insight_capture_tests/eight_stream_contract_20261030/`。原始历史录制不变。

## 2026-10-29 · 小幅纠偏 EKF 与三路共同输出

**提交**：[`6516d87`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/6516d87)（`feat/egohalo-native`，已部署）。

- **纠偏规则**：在物理双目中心计算位置创新，5 cm 以内由六维误差状态 EKF 融合，以 50 ms 时间常数渐进注入；三路共同 30 Hz 输出每路每周期最多注入 5 mm，设备原始 VIO 运动不受限制。头部全局修正统一作用于三路，腕部在头部 VIO 坐标系中融合相对定位。超过 5 cm，按用户要求，仅在可靠重定位通过后允许直接修正，仍可能出现大幅跳变。
- **几何验证**：腕部新图像仍需至少 40 内点，并通过同一图像对两个地图参考的位置 10 mm / 旋转 1° 一致性。头部大修正需至少 40 个成熟地标位姿优化支持或共视回环。地图更新改为复用原图像像素与地标身份，共用重投影求解器，至少 10 内点、80% 比例、四个图像网格和深度归一化位姿可观测性；删除旧三维刚体形变拟合。几何失败明确停止该路输出，没有旧地图回退。
- **融合与频率**：地图修订按原卡尔曼贡献替换同一图像约束，不重复作为新测量加权。特征提取与唯一 C++ 求解线程重叠执行，两个有界逐路最新帧队列；头部目标 2 Hz，腕部目标 4 Hz。真实服务送帧实测腕部约 3.3–3.4 Hz，处理延迟约 163–166 ms；不改变原始录制链路。
- **精度对照**：同包、同内外参、同图像特征及 VIO，统计起点为两版完成三路初始化后，共同有效观测不裁残差。运动标定板三组相对位置 RMSE（头–腕 A / 头–腕 B / 腕 A–腕 B）由 5.60 / 12.24 / 11.36 mm 变为 5.52 / 11.82 / 9.30 mm；静态由 2.169 / 2.485 / 2.877 mm 变为 2.181 / 2.510 / 2.887 mm，基本不变。角度误差未一致改善，完整结果保留在附件 JSON；标定板位姿未输入在线建图与定位；本次回放用于参数验证，仍需独立新录数据复核。运动标定板存在 VIO 插值空档，保留两版各自和共同样本数。
- **连续性与整链**：EgoHalo take 3、4 完成定位后覆盖率均为 100%；超过 5 mm 的纠偏步长全部对应获准的 >5 cm 可靠直接重定位。take 5、6 两版均未初始化，不作为精度证据。隔离 ROS 域完整原始输入回放得到每路 533 个位姿、533 组三路相同时间戳，无算法错误；平面接受、共线/小范围退化拒绝、三点拒绝/十点接受、原点不变性、共享坐标与注入上限检查通过。
- **部署证据**：核心 SHA256 `061b72c212b8d3a5d334f9c547178a6233b48d7137f83034988e3594d455585f`，ROS 状态已包含 `fusion`。现场输入当前不完整，因此上述精度为离线对照，不表述为当前实机新录结果。证据及原始输入清单：`/home/nvidia/workspaces/insight_capture_tests/retained_landmark_guard_20261029/ekf_validation.json`；原始包不变。

## 2026-10-29 · 地图更新的保留地标验证

**提交**：[`2d622bf`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/2d622bf)（`feat/egohalo-native`）。

- **做了什么**：删除“三个地标即可接受刚体更新”的门槛。按要求改为至少 10 个成熟内点、80% 内点比例；采用稳健拟合，并检查点集空间分布及对齐残差。允许平面，拒绝近共线、过小及非有限点集；对齐 RMS 不超过 3 mm、内点最大残差不超过 10 mm。图像初次定位仍保持原来的 40 内点要求。
- **失败处理**：不能验证的地图更新明确使该路全局输出失效，记录保留数、内点数、残差和原因，等待新的图像定位；不沿用旧地图修正，不增加定位回退。三路地图版本仍一次加锁提交。
- **验证与部署**：三点拒绝、十点接受、异常点、平面/共线/小点集、原点不变性，以及真实核心建图、两腕定位和重置检查通过；正式镜像中的几何检查通过。已有静止、运动标定板回放精度基本不变。原始数据不变；不能把拒绝输出算作精度提高。C++ 核心及 ROS 适配已部署，默认视觉频率仍为 2 Hz；该提交不包含尚在验证的 EKF 候选。
- **证据**：`/home/nvidia/workspaces/insight_capture_tests/retained_landmark_guard_20261029/`；部署核心 SHA256 为 `3f4910967ff21b7e0f0f85582022e03193e40d2be56123acfe7a83878cc18513`。现场两腕尚无有效输入，因此当前三路实机精度未复测。

## 2026-10-29 · 原始保存与手动后处理合包分离

**提交**：[`4c86161`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/4c86161)（`feat/egohalo-native`）。

- **做了什么**：两端确认原始数据落盘后显示保存完成，允许开始下一条；删除保存后的自动回传合包触发。每条共同编号清单独立持久化，在网页录制库“后处理 / 双端原始录制”选择“回传并合包”。CLI 调用同一接口，删除重复离线合包流程。
- **为什么**：长包回传与合并占用采集间隔。头部原件保留在 Ego TF 卡，腕部原件保留在 Jetson；手动后处理期间互斥起录。历史合包按任务及共同编号更新对应 take，保留实际结束时间与原始质量记录；未合包的完整 QC 仍为待处理。
- **如何验证**：9 项新增生命周期检查、20 项双端回归和 11 项手机检查通过；实机连续两条停止到保存分别约 3.88、3.74 秒，都未产生 Ego 副本或合并输出。之后通过手机尺寸网页手动合并第一条，回读 43 话题、16,861 条消息与合并报告计数一致；第二条仍待合包，元信息逐字段不变。网页无脚本错误，Qt 构建及离屏加载通过。
- **质量与部署**：严格时间戳、分片哈希及原始数据保留规则不变；第一条头部侧面一路时间戳缺口提示原样保留，不把合包成功称为零丢帧。后端、网页和默认 Qt 构建已更新。现场证据：`~/workspaces/insight_capture_tests/deferred_merge_20261029/`。操作见 [手机采集](Insight9-手机采集) 与仓库双端录制说明。

## 2026-10-29 · 重连后的时钟失效处理与 H.264 手机实测

**提交**：[`9ff0c2b`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/9ff0c2b)（`feat/egohalo-native`）。

- **做了什么**：VIO 收发时间增量发生不连续时，统一清除该路时钟和定位；头部失效同步清空公共地图。时钟预热完成后才接收建图图像，普通传输抖动保留原有冻结偏移。没有增加定位分支或回退。
- **为什么**：设备重连后从开机计时切换到系统时间，旧版未检测向前跳变，沿用开机期偏移造成 ROS 秒字段溢出。腕部 A 此次另有源端相机管线停滞，单独重启设备后恢复图像和 VIO。
- **如何验证**：6 项时钟回归（包含旧版溢出复现）、7 项几何适配和 11 项手机生命周期检查通过。真实手机尺寸页面完成“起录 → 录制中校准 → 三路重新定位 → 关闭重开页面 → 停止 → 双端回传及合并”；回读 43 个话题、34,384 条合并消息、17 个 TF 帧及两代校准状态，计数一致、派生点云无时间倒退。系统 Chromium 实际播放 1200×1600 头部 H.264 直通画面；容器测试 Chromium 缺 H.264 解码，不把其失败认作相机问题。
- **短包定位复核**：只统计本次校准完成后的实际共同发布时间，约 5.1 秒、每组 150 点；固定 4×4 小板独立解算参考，头—A、头—B、A—B 位置 RMSE 分别为 **1.11、0.68、0.51 mm**，未拟合参考对齐、未裁掉残差。该结果对应此次静止流程验证。
- **质量与现场**：原有 10 ms 校时门槛及可见备用存储提示保留。该短包头部右侧一路估计缺 1 帧时间戳间隔，编码参考连续；保留原始数据与质量提示，不宣称零丢帧。验证证据位于 `~/workspaces/insight_capture_tests/egohalo_reconnect_20261029/`。

## 2026-10-29 · 手机共用双端录制与录制中校准

**提交**：[`6b55eac`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/6b55eac)（`feat/egohalo-native`）。

- **做了什么**：手机页复用普通录制的预检、任务、起停和 EgoHalo 双端协调器，删除手机专用录制模式和头部类型限制；按配置显示设备、预览视角及录制质量提示。允许普通采集中重新校准，起录和保存阶段仍禁止重置。
- **为什么**：支持先录制再校准，完整保存原始输入和定位建立过程。新地图拒绝重置边界前的曝光帧，空点云使用重置边界时间，解决派生点云时间倒退；停止操作等待后台校时释放同一生命周期锁，保留原子路径核验。
- **如何验证**：25 项录制/运行时回归、11 项手机流程、7 项几何适配与重置边界检查通过。候选服务实机浏览器完成一次启录、录制中校准、三路重新定位、关闭重开页面、停止及保存；回读 43 话题、38,343 条合并消息、17 个 TF 帧及两代校准状态，计数一致、无派生点云时间倒退。320/390/768 像素宽度无溢出，正式部署后再次验证页面/API。
- **数据质量与现场**：验证包头部左目估计缺 2 帧时间戳间隔，四路编码参考连续；原始数据和质量提示保留，不作为零丢帧验收。腕部持续向 Jetson 校时，原有 10 ms 门槛保留。验证保存后 EgoHalo 离线，正式页面正确禁止新起录、提示缺图像/VIO；未用回退数据伪造就绪。
- **使用**：手机连接 Jetson 同一 Wi-Fi，打开 `/mobile`，选择任务后“开始采集 → 开始校准 → 停止并保存”。保存完成须等待双端回传与合并。详见 [三相机手机采集](Insight9-手机采集)。

## 2026-10-29 · EgoHalo 完整录制与三设备静止定位实测

**提交**：[`488d846`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/488d846a8a7aa935f406184fe01ba268703913b0)（`feat/egohalo-native`）。

- **做了什么**：切换 EgoHalo profile 和设备 H.264 输出；补齐本地校正输入、腕部双目和定位诊断录制。静态 TF 接收保留各发布器的启动样本，完整包含 17 个外参帧；定位核心和测量门槛不变。
- **为什么**：此前远端话题前缀会误滤本地产生的校正图，启动接收队列过小会遗漏部分锁存外参，导致离线包无法独立复算。
- **如何验证**：30 项录制、7 项适配测试和实际 ROS 四发布器缓存验证通过；新录制保留完整参与者、合并 MCAP、三路一致的实际位姿时刻及约 30 Hz 原始图像。固定 4×4 小板静止测量，校准后约 62.23 秒、每组 1,832 个配对点，头—A、头—B、腕间位置 RMSE 分别为 0.92、0.55、0.68 mm。
- **数据情况**：两路腕部图像无时间戳缺口；头部前置左目间隔估计缺 1 帧，编码参考连续。三路统一位姿共同缺少 38 个目标发布时刻，未补造输出。详见 [共享定位与 EgoHalo 适配](LooperVIO-共享定位与EgoHalo适配)。

## 2026-10-29 · LooperVIO 共享定位、EgoHalo 适配与旧栈清理

**提交**：[`447ee5c`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/447ee5c039bcfb151a98edbe0bc510ba8c9c987f)（`feat/egohalo-native`）。

- **做了什么**：以单一 LooperVIO C++ 核心和三路 ROS 适配器统一 Insight9/EgoHalo；保留多帧优化地标和地标身份，地图修正原子提交、位姿统一采样。补齐 EgoHalo 鱼眼输入和版本化 TF；清理旧 Python 定位、兼容入口和备用恢复路径，修复无效遮罩及媒体状态误报。
- **为什么**：降低局部地图更新及异步纠偏引入的三设备相对定位不稳定，减少并行实现与隐式配置；中断恢复应完整验证并保留原始数据。
- **如何验证**：54 项相关 pytest、7 项适配和 13 项链路测试通过；真实录制器 360 条测量消息完整；一静两动共 23,436 个位姿发布样本清理前后逐字段一致。记录四项既有断言失败，EgoHalo 合成几何检查不替代实测精度。
- **部署**：当前 Jetson 已更新，仍使用 Insight9 profile；EgoHalo 接回后需新录制验证实际误差。详见 [LooperVIO 共享定位与 EgoHalo 适配](LooperVIO-共享定位与EgoHalo适配)。


## 2026-10-28 · 三相机当前视觉观测与完整协方差融合

**提交**：[`2a5dcc9`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/2a5dcc9be14c61513e2527344d5c3836c870901a)（`feat/egohalo-native`）。

- 头腕共用 BA 地标；三取五共识确认当前解。当前视觉更新先于历史图优化，图/BA 不再覆盖实时 EKF；完整协方差在实际相机位姿处融合，删除第二层平滑、静止保持和自动 VIO 拼接。
- 独立进程整链旧新对照：静止头—A/B 位置 RMSE 2.407/2.359→0.994/0.860 mm；含运动头—B 118.658→20.035 mm。静止腕间约 1.40 mm 基本持平；六组位置 P95 和时间波动改善。
- 用户按位置验收，保留静态角度回升和动态腕 B 约 2 cm 问题。73 项运行时测试通过，已部署两个算法服务，现场 BA 建图、两腕定位、协方差及 ROS 输入/输出验证通过。详见 [三相机漂移修复与整链对照](三相机漂移修复与整链对照)。

## 2026-10-28 · 亚像素双目、优化地标主定位与完整校准录制

**提交**：[`5eb273b`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/5eb273bd9ba49a78925088556c157a5e3f3401b8)（`feat/egohalo-native`）。

- 右目亚像素 LK 细化并做前后向检查，保留左目特征身份；定位地图只接收 BA 优化共享点，删除单参考帧定位路径。共识判据和 BA 整窗门限未更改。
- 手机录制中允许校准，预检头部双目和相机参数，保存配置快照及校准重置时间；mapper 的 OpenBLAS/OpenCV 工作线程限制为 1。
- 相关几何、主定位 worker、页面及接口检查通过；隔离域实际 MCAP 回读 32 话题及校准前后状态，完整测试 TF 与配置快照均保留。四包上游深度残差改善不作为整链路精度通过结论。
- 现场 USB 主盘未接，按部署前既有 NVMe 备用路径恢复网页服务，页面保留备用存储提示；未改主盘配置。
- 已部署指定四项，需重新建图校准。完整步骤见 [手机采集](Insight9-手机采集)，方法与边界见 [重建图与数据复测](Insight9-重建图与数据复测)。


## 2026-10-27 · 多视角重三角化与重建录制输入补齐

**提交**：[`28c5422`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/28c5422)（`feat/egohalo-native`）。

- BA 使用跨关键帧左右像素重三角化初值，拒绝负深度、无穷远及视差角小于 0.5° 的轨迹；整体地标修正仍相对旧均值受原门限约束。
- TF 按 child frame 汇总全部发布者；手机默认 32 话题，补齐头部双目与 CameraInfo、VIO 状态、地图特征/关键帧和两腕定位状态。实测双目约 20 Hz，新增数据约 14 MB/s。
- 20 项检查与回归通过；6 组合成场景在相同 10 次求值预算下均通过新 BA；生产录制器在隔离域回读 32 话题、各图像 90 帧和完整测试 TF。已部署，手机页面/API 正常。
- 当前真实双目采样几乎全黑，4 匹配、0 三角化点，不能宣称现场精度提升。用户需恢复可用双目/VIO、重建地图后重新采集。见 [重建图与数据复测](Insight9-重建图与数据复测)。

## 2026-10-27 · 地标身份关联与鲁棒自然特征定位

**提交**：[`959d3ca`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/959d3ca)（`feat/egohalo-native`）。

- 修复同体素不同特征被平均：邻域描述子轨迹关联，每帧仅计一次观测，定位地图优先稳定地标；PnP 用 Huber 损失细化以降低阈值内错误匹配影响。
- 23 项检查通过，生产 TensorRT 特征与已录图像的 109/109 查询定位成功。65–80 秒受控窗口的头部/B、A/B 相对位置 RMSE 分别 15.16→10.77 mm、16.84→12.91 mm；其余改善较小或基本持平，不宣称全部指标改善。
- 测试用板平面提供深度，未原样重跑缺失左右目图像的原双目建图。地图更新中位耗时 16.3→57.5 ms，查询 16.1→18.0 ms。已在未录制、无活动地图时部署 mapper/localizer；当前缺有效头部位姿，端到端复测尚未完成。见 [三相机地图定位精度优化](三相机地图定位精度优化)。

## 2026-10-27 · 补充双目 fx／fy 内参

**提交**：[`a6fb992`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/a6fb992)（`feat/egohalo-native`）。

- 硬件手册 V1.2 第 7 页增加每目 544×640 对应的双目焦距：Insight9 fx=fy=306.2473 px、右手 Insight3 307.9021 px、左手 Insight3 307.4051 px，各设备左右目相同。
- 重新核对六路实时 CameraInfo，K/P 焦距项及此前归档数据一致；说明校正图像使用 P、图像缩放需同步缩放内参，避免与工厂原始镜头参数混淆。
- 13 页 PDF 几何、图像加载、焦距文本提取及更新页目视检查通过，无内容越界。见 [硬件说明手册](数采背包硬件说明手册)。

## 2026-10-27 · Insight9＋Insight3 相机分辨率与双目基线

**提交**：[`742b190`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/742b190)（`feat/egohalo-native`）。

- 硬件手册更新至 V1.1／13 页，第 7 页补充 Insight9 RGB 1088×1920、三台设备双目每目 544×640；内部双目基线分别为头部 100.16 mm、右手 34.86 mm、左手 34.95 mm。
- 明确当前发布尺寸与传感器上限、内部双目基线与动态头手间距的区别，并保存原始 CameraInfo／TF 证据，便于复核。
- 7 路实时图像尺寸与 CameraInfo 一致；TF 与投影矩阵推导基线一致。13 页 PDF 页码、中文参数、图片和版式检查通过，新增页目视检查通过；未启动录制或重启服务。见 [硬件说明手册](数采背包硬件说明手册)。

## 2026-10-27 · Cube 标记亚像素角点细化

**提交**：[`2c67eeb`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/2c67eeb)（`feat/egohalo-native`）。

- 为腕部 cube 标记启用亚像素角点，降低整数角点引入的位姿误差；不新增分支，不修改双面约束、外参或 EKF 参数。
- 80 个含模糊与噪声的合成视角均通过：位置 RMSE 7.86 → 3.38 mm、角度 RMSE 0.569° → 0.440°；12 项几何与重置隔离回归通过。服务重启后确认检测参数为 SUBPIX。
- 这不是三相机实测精度提升：现有 76 张头部抽样没有可接受的双面 cube 观测；独立测板方法对照仍得到约 11–13 mm 的固定窗口偏差。原测试报告保持不变。现场缺少有效头部位姿，端到端复测尚未完成。

## 2026-10-27 · Insight9 标定板精度评估与实时外参导出

**提交**：[`b5a5167`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/b5a5167)（`feat/egohalo-native`）。

- 新增独立离线 ChArUco 轨迹评估：制板、读包检查、一次起始 SE(3) 对齐、位置/角度误差、1 s RPE、有效率与报告；参考 TUM/UZH/OpenCV，明确板参照与独立动捕的区别，验收阈值由项目单独设定。
- 实时可靠持久订阅 `/tf_static`，读到并导出当前头部 RGB 相对双目中心外参：平移约 `[-0.058, 0.021, -1.171] mm`、旋转角约 0.305°。保存原始 TF、相机 R 和配置指纹，避免把旧包没保存 TF 误认为设备没有外参。
- 10 组合成 MCAP/配置评估及几何检查通过，15 mm/s 注入漂移恢复 14.99 mm 的 1 s RPE；实际旧包读入成功并因无板/时段不足判 INVALID。生成 A3 PDF 与中文采集规范；无新现场录制、地图重置或服务重启。见 [标定板精度测试](Insight9-标定板精度测试)。

## 2026-10-27 · 手机停止保护与重复逻辑精简

**提交**：[`b14c6cb`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/b14c6cb)（`feat/egohalo-native`）。

- 录制与建图分别轮询，修复建图请求失败也禁用停止按钮的问题；在录制器锁内核验停止请求的路径和模式，防止旧请求停止新录制。
- 手机/桌面共用 WebRTC 信令，移除重复实现；命令编号只用一种算法，删除重复容量查询和校准保护的可选依赖分支，集中预检模式判断。必要的状态保护和原有存储策略保留。
- 27 项 Python 检查、浏览器状态与错误流程、信令顺序和过期回调检查通过；两端均实际解码独立 H.264 测试流。已部署当前 Jetson，未触发现场录制或地图重置。详见 [Insight9 手机采集](Insight9-手机采集)。

## 2026-10-27 · 手机建图校准与定位状态

**提交**：[`1ab396f`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/1ab396f)（`feat/egohalo-native`）。

- 手机页新增“开始校准”和头部建图、左右手定位；复用现有接口，无新建图实现。区分 VIO 推算、未定位和已定位，重置请求受理不作为校准完成。
- 缺图像/VIO、启动、录制和保存期间禁用按钮，后端拒绝录制/保存期间清图；仅采原始数据仍不要求地图就绪。
- 2 项保护检查、3 项既有建图接口检查及模拟浏览器交互通过；实际手机尺寸页面加载正常，无 JS 异常，未发出现场重置或录制请求。已部署到当前 Jetson，刷新 `/mobile` 即可使用。见 [Insight9 手机采集](Insight9-手机采集)。

## 2026-10-27 · Insight9 独立手机采集入口

**提交**：[`a38e22a`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/a38e22a)（`feat/egohalo-native`）。

- 新增 `/mobile` 手机页面，显示三相机图像/VIO、空间、备用存储、启停和保存状态。复用本机录制器，不依赖 Ego、语音任务或建图成功；输出独立 `insight9_mobile/` 目录。
- 命令后台执行，断网/关页不取消录制和收尾；重复命令只执行一次，旧页面不能停止新的一条。修复空闲停止时的锁重入死锁。
- 单路按需 WebRTC/H.264 预览，无图片回退。11 项针对性检查、12 项既有检查通过；真实浏览器启停/关页重连保存成功，三路预览实际解码。
- 5.818 秒真实 MCAP 的三路图像各 175 帧、IMU 检查通过；一条 VIO 报缺失 3 条（0.52%），不宣称全部质量通过。用户随后调整硬件，头部相机离线时起录正确被阻止；按要求先部署，不继续录制。
- 当前页面可通过同一 Wi-Fi 访问，未修改 Wi-Fi/热点/相机网络。详见 [Insight9 手机采集](Insight9-手机采集)。

## 2026-10-27 · EgoHalo 建图专用通道与几何诊断（未部署）

**提交**：[`7f685d0`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/7f685d0)，独立分支 [`perf/egohalo-mapping-pipeline`](https://github.com/NUSNiuMu/insight-capture-dashboard/tree/perf/egohalo-mapping-pipeline)，没有合入现场展示分支。

- 去畸变服务在源 ROS domain 直接接收前置双目和 VIO，完整解码后通过有界 IPC 发送整对校正图像与独立位姿；输出域保留原接口，专用 VIO 改为 `/egohalo/mapping/vio_100hz`。通用 relay 的原始预览/录制不改，积压整对丢弃并报告计数。
- 三角化逐级计数，乱序图像不写入递增时间戳位姿图；Insight3 仅在点数/覆盖不足时复用推理作 0.5→0.4 重试，几何和多帧确认不降低。Ego 新增 2 Hz 历史地图观测，无新关键帧时仍可修正 VIO，使用三帧确认、15 cm/5° 修正上限和 1.5 秒观测过期；旧 profile 默认关闭。
- 72 项回归与新检查通过。`--network none`、独立 domain、软件解码和 CPU 限速验证收到 15 对同时间戳图像、367 条 VIO，故意漏一个左目 P 帧后在 IDR 恢复。真实 mapper worker 验证无新增关键帧时三次观测确认、旧帧拒绝和复位清空，四种 profile 可构造。推理使用确定性替身，不代表实机吞吐或 SuperGlue 精度通过。
- 真实录制源时间差 0.072834 ms 的图像对，在 90° 下 288 对 SIFT 对应仅 14 对通过三角化；232 对经独立基础矩阵复核后，校正纵向残差中位数仍 10.457 px。80° 也没有解决问题，保留原 90° 与原几何门限。需核对标定、图像坐标和编码帧/header 对应，不能由单个自然场景自动写回设备外参。
- 用户要求不影响展示：只在隔离工作树开发，当前 `jetson-nx`、Native PID 10548、后端/建图/定位 PID 和 1,792 点地图保持；没有重启、切配置、替换 Qt 或设备端修改。实机性能与物理精度待 EgoHalo 接入后验收。证据：`~/workspaces/insight_capture_tests/egohalo_pipeline_20261027/`；[候选实现及边界](https://github.com/NUSNiuMu/insight-capture-dashboard/blob/perf/egohalo-mapping-pipeline/docs/EGOHALO_MAPPING.md)。

## 2026-10-26 · Qt 录制前置条件与起录反馈

**提交**：[`62f909a`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/62f909a)（`feat/egohalo-native`）。

- 现场“开始录制没有反应”的直接原因是没有激活采集任务；任务框显示名称不等于已进入任务。设备、校时检查当时均通过，后端以 409 拒绝起录，原界面仅在底部小字显示原因。
- 空间页与 Recorder 均在任务未激活时显示“先进入任务”，页面顶部明确说明；Recorder 增加任务选择和进入入口。点击起录立即显示等待状态并防止重复提交；拒绝后恢复按钮，并优先展示后端中文具体原因，而不是英文概括。任务进入成功立即更新客户端状态。
- 独立 Xvfb/模拟 HTTP 验证 8 个交互流程：无任务拦截、进入任务解锁、即时起录反馈、校时拒绝及恢复、成功启停、Recorder 任务入口与错误反馈。Qt 日志无错误，未启动现场录制。
- 已构建并部署默认 Qt，采集后端及现场任务保持运行。用户随后进入的任务未被结束。说明见 [双端录制操作](https://github.com/NUSNiuMu/insight-capture-dashboard/blob/feat/egohalo-native/docs/EGOHALO_DISTRIBUTED_RECORDING.md)；证据在 `~/workspaces/insight_capture_tests/recording_feedback_20261026/`。

## 2026-10-26 · Ego TF 卡与 Jetson 腕部双端同步录制

**提交**：[`2064ae9`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/2064ae9)（`feat/egohalo-native`）。

- Qt 起停统一协调：Ego 将四路 H.264、IMU、VIO 和标定保存到自身 TF 卡，Jetson 保存腕部与统一定位数据。每条共用 session_id；两端保存确认后按版本锁和分片 SHA-256 取回，使用原始采集时间合并为标准 MCAP。原件不自动删除，内部参与者包不作为完整录制列入录制库。
- 起录前、确认后、每 5 秒及停止时测量三台设备 NTP；使用内核收包时间，单台和设备间偏差界限均设 10 ms 内部门槛。保留每轮四时间戳、偏差、RTT 和异常；它不等于相机硬件曝光同步。Qt 展示两端保存、时间检查和质量状态，支持失败后重试，断线和重启仅恢复原命令停止确认，不新起一条。
- 24 项功能检查通过；实际 Qt 启停得到 32.4805 秒共同可解码区间、26 话题及 66,698 条合并消息。全部 CDR 哈希与原件一致，Header 索引保持原始采集时间，TF 卡原件与副本 SHA-256 一致。8 轮 NTP 最大设备间界限 3.7401 ms，Ego 本机 13,044 条 IMU 连续，四路 H.264 编码参考序列缺口为零。Qt 同步六路和三个模型回放至约 32.47 秒结尾。
- 前置左路仍有 3 个采集时间戳缺口，估计 0.307%；回放报告 3 个重复选帧、最大选帧偏差 33.272 ms，已标为质量可疑。原始腕部 A/B 帧相位最大约 14.026/7.178 ms，不能当成 NTP 时钟误差。此功能不补齐分辨率、独立 2D 手点、六路 LeRobot 导出及其他规范要求，也不作为长期无丢帧验收。
- 已构建 Qt 并部署唯一后端与默认 Qt。保留原有 NVMe 回退提示，既有叠杯 69 条记录未变。操作、文件位置与恢复见 [双端录制说明](https://github.com/NUSNiuMu/insight-capture-dashboard/blob/feat/egohalo-native/docs/EGOHALO_DISTRIBUTED_RECORDING.md)；本机证据位于 `~/workspaces/insight_capture_tests/distributed_recording_20261026/`。

## 2026-10-26 · EgoHalo 默认只用前置双目建图和定位参考

**提交**：[`2656cec`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/2656cec)（`feat/egohalo-native`）。

- 用户反馈当前难以定位，按要求将 `jetson-nx-egohalo` 的 `mapping.stereo_views` 收敛为 `front`。去畸变仅解码前置左右两路，Insight3 仅订阅前置左右目参考；原始四路头环预览、录制和原几何/多帧确认门限保留。多视角实现仍可通过配置恢复。
- 旧 live config 和地图点 CDR 快照已备份；确认没有录制后，同步更新 live config，只重启去畸变、建图、重定位三个服务。Dashboard、跨域桥接和 TensorRT 引擎保持运行，不需要重新构建镜像或 Qt。
- 11 项几何、标定身份和定位回归检查通过。30 秒真实 ROS 验证：仅两路前置解码源、一个 `front` 建图视角，四个侧面校正图像话题发布者均为 0；两路前置校正各 144–145 帧，六路原始视频各 902–904 帧，三路原始 VIO 各 2967–2998 条，头部统一位姿 901 条。
- 当前场景前置双目三角化为 0、确认地图点为 0，A/B 尚未定位；这次验证证明配置和数据路径切换生效，不作为定位改善或精度验收。需要现场观察共同纹理场景并运动重新建图。备份、真实数据计数及状态记录位于 `~/workspaces/insight_capture_tests/egohalo_front_20261026/`。

## 2026-10-12 · Native 完整性、评分与录制状态展示

**提交**：[`e9733db`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/e9733db)（`feat/egohalo-native`）。

- 按网页版改为“结论 + 话题表格”：显示消息数、通过/失败、实际/标称帧率和丢帧率，去掉嵌套路径、网络计数、订阅审计和内部计时的逐字段展开。静态话题仅检查存在；未知帧率和静默事件话题不显示虚构丢帧结论。评分与录制库报告独立，评分输入切换时隐藏上一条完整性报告。
- 评分采用响应式相机卡片，只保留分数、异常扣分、可用比例、协方差指标与必要错误；兼容旧单话题结果并去掉重复清单。完整性未通过或检查失败仍按网页流程继续评分。
- Recorder 只显示采集/保存状态、输出、任务、活动目录和剩余空间。完整性检查位于评分/录制库；合并保存期间禁用开始录制及切换目录。
- Qt 构建、真实录制/评分 API 快照与已有报告、800/1152/1600 像素宽度共 30 组 QML 场景通过，无 QML 错误和横向溢出；覆盖静态/事件话题、读取/启动错误、评分上限、单相机失败和保存锁定。完整 Native HTTP/WS 模拟验证“完整性失败仍评分”、独立报告和三页加载通过。
- 当前 Native 窗口已更新，实际评分/录制页读取无错误、六路实时视频重新输出，最后恢复 `--fps 30 --fullscreen` 默认启动且关闭持续诊断。采集后端未重启，未新建或停止录制。脚本、截图、API 快照和诊断归档于 `~/workspaces/insight_capture_tests/native_reports_20261012/`。

## 2026-10-12 · 现有设备 Native Qt 断外网保障

**提交**：[`aaa765f`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/aaa765f)（`feat/egohalo-native`）。用户确认范围为现有设备断外网，保留本机后端和相机连接。

- 字体/控件嵌入可执行文件，模型通过本机 `/asset` 获取，本机直通视频无需公网信令。正常启动复用本地二进制与运行库，运行库未解包时从本地 tar 恢复。
- 正常编译改为复用本地 Qt 构建镜像，`--network none --pull=never`；镜像缺失立即提示，不自动联网拉取或 apt。联网准备单独通过 `build.sh --prepare-builder` 明确执行，当前设备镜像已存在。
- 真实无网络编译/运行库导出通过；私有用户网络命名空间仅有 lo、无 IPv4 默认路由，Qt 从本地 tar 启动并清空模型缓存，首次加载两种 GLB、三模型。九页实际控件/API 回归全部通过，Qt 日志为空；缺失镜像路径仅 image inspect、没有 build/run/pull。
- 测试复用当前主机依赖和 GStreamer 注册缓存，不是新设备离线安装验收；业务操作使用模拟后端，不代表推理/优化质量重新验收。当前 WiLoR 本地权重齐全，语音服务未运行，其不可用与公网无关。
- 构建、路由、请求、冷模型、截图与复测脚本归档于 `~/workspaces/insight_capture_tests/native_offline_20261012/`。采集服务、设备 profile 和驻留 Qt 保持运行；临时 worktree 合回并清理。

[Native Qt 离线使用](Qt-离线使用) · [源码说明](https://github.com/NUSNiuMu/insight-capture-dashboard/blob/feat/egohalo-native/native_dashboard/OFFLINE.md)

## 2026-10-12 · Native Qt 网页主题与页面切换优化

**提交**：[`0fe721d`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/0fe721d)（界面）、[`f000071`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/f000071)（切页），均已合回 `feat/egohalo-native`。

- 原生九页参照网页暖纸色主题，统一 Inter 字体、琥珀主按钮、白色分组卡片、状态标签、统计卡片和输入/弹窗；侧边栏补品牌、活动指示与紧凑模式，数据集/设置采用响应式分栏。
- 八个工作页面异步创建后复用，保留表单、选择和结果；共用录制库缓存 60 秒，业务修改、录制状态变化或显式刷新使缓存失效，扫描中改变范围会读取最后选择。按命名空间通知数据，隐藏场景只消费轨迹增量，返回时恢复最新几何。
- 隐藏实时页保留连接和 H.264 引用解码，丢弃隐藏显示输出，raw 跳过显示处理；返回等新输出才显示。MP4 跨页暂停保留时间与用户暂停状态。保留 H.264 解码仍占解码资源。
- 最终九页实际控件/API 回归、任务错误恢复、录制跨页保护、删除后导出选择失效通过，QML 日志无错误；1600×1000、1280×800、1152×864 验证通过。4 秒扫描模拟中 31 次切换、八页各创建一次、共用库只读取一次，缓存切页首次 Qt 帧交换中位 12 ms、最大 20 ms；隐藏轨迹序号增长，几何更新暂停。实际 Workspace 网络测试通过范围合并、途中失效和 TTL 复用。
- 同机六路模拟源旧/新对照：切离空间页首次 Qt 帧交换 784–1025 ms → 63–80 ms，返回 63–100 ms → 14–22 ms；新视频 sink 输出恢复 33–159 ms，中位 76.5 ms，四轮切换管线 generation 不变。另验证回放跨页、暂停、拖动至 5 秒、返回实时。计时不是曝光到屏幕延迟，模拟源不代表当前六路实物输入；旧版四轮点击有一轮未形成切页，只统计实际帧交换事件。
- 隔离 worktree 构建并验证，保留同时进行的静止约束修改；代码/Wiki 已推送，临时 worktree/分支清理。脚本、截图、诊断、请求与冻结二进制归档于 `~/workspaces/insight_capture_tests/native_ui_20261012/`。后端和驻留 Qt 未重启，新代码由 `./native_dashboard/run.sh` 在源码较新时自动构建并启动。

详见 [Qt 界面与切页优化](Qt-界面与切页优化)、[Qt 功能对齐清单](Qt-功能对齐清单)。

## 2026-10-12 · Insight3 静止约束、运动解除与计算预算

**提交**：[`50e7ef0`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/50e7ef0)（`feat/egohalo-native`）。

- 长采样区分了原始 VIO 缓慢漂移与地图修正变化；显示平滑不能消除定位层的误差。已定位的 Insight3 只有图像固定参考、原生 STATIC 状态、VIO 小运动和最近已收敛地图确认同时成立，才保持进入时世界位姿；没有写死间距，原始 VIO/图像录制保留，Ego 不约束。
- 检测运动、输入失效、时间戳间断/复位即解除，重新进入要求新的地图确认；开启权威 Cube Marker 修正的相机禁用，另有 CLI 对照开关。静止时继续检查图像证据并跳过重复 SuperGlue/PnP，Qt 黄色“静止约束”明确区分当前地图匹配。
- 61 项 Python 功能/回归、实际 ROS 消息回调中的运动解除与时间轴复位、Qt C++ 状态/模型检查通过。两分钟全静止采样 A/B 均 120/120 active、无解除，估计间距约 10.259 cm 保持不变；同期 60 秒 GPU/CPU 中位约 68%/83%，不同时间旧基线不是严格性能对照或光学时延验收。
- 180 秒现场两台实际移动：原始与统一位姿均更新，两台约束解除后重新进入，未新增大幅重定位；最后 60 秒间距范围约 56.063–56.264 cm（约 2 mm 变化），仍有保守解除。不同重启首次匹配曾得到约 11.18 cm，静止稳定不能代替首次匹配精度，实物测距与长期运动定位仍待验收。
- 最终定位服务与默认唯一 Qt 已部署，六路视频和三模型实际加载，持续诊断关闭。完整脚本/数据/构建/截图存于 `~/workspaces/insight_capture_tests/static_localization_20261012/`；[定位说明](https://github.com/NUSNiuMu/insight-capture-dashboard/blob/feat/egohalo-native/docs/EGOHALO_MAPPING.md)、[性能记录](https://github.com/NUSNiuMu/insight-capture-dashboard/blob/feat/egohalo-native/docs/NATIVE_PERFORMANCE.md)。稳定 Qt 标签保持不变。

## 2026-10-12 · Native Qt 原生侧边栏与九个功能页面

**提交**：[`f1c0fa5`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/f1c0fa5)（`feat/egohalo-native`）。

- 从当前分支建立独立 worktree，完成后合回原分支并删除临时分支与 worktree。侧边栏分组、编号与网页相同，九个入口均使用原生 Qt/QML；复用现有 API，没有嵌入网页。
- 接入任务创建/编辑、录制库与确认删除、UMI/LeRobot 导出、完整性/轨迹评分、WiLoR 骨架播放、优化及轨迹比较、话题/目录录制、相机功能与语音设置。空间页保留 NVIDIA 原生视频及 Qt Quick 3D。
- 切页释放本客户端实时预览，MP4 保持时间位置并暂停；后端录制与作业继续。固定状态栏避免轮询造成页面跳动，手部绘图范围仅在结果加载时计算；录制期间禁用任务与重操作。
- 独立模拟 API + Xvfb 实际点击验证九页加载、任务错误恢复、参数契约、处理进度/结果、录制跨页保护、设置以及删除取消/确认，Qt 日志无错误。启动脚本另验首次构建、复用与源码更新自动构建。
- 真实后端与驻留 Qt 未重启，保留主 checkout 同时出现的定位/显示修改；构建产物和截图、请求记录存于 `~/workspaces/insight_capture_tests/native_sidebar_20261012/`。`./native_dashboard/run.sh` 检测源码更新后自动重新构建。模拟验收不代表设备录制、WiLoR 推理、导出文件或重建质量已经验收。

## 2026-10-12 · 静止模型抖动的显示端平滑

**提交**：[`8be259e`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/8be259e)（`feat/egohalo-native`）。

- 用户确认当前两个 Insight3 间距大致正确，随后放大视图发现静止抖动。20 秒采样原始 VIO/统一位姿存在亚毫米逐帧噪声，期间没有新增大幅重定位；A 另有约 6.5 mm 的缓慢地图修正，不能全部视为细碎噪声。
- 只给实时模型显示添加位置与四元数自适应低通，低速 3 Hz、运动时提高截止频率，最多 30 Hz；没有固定死区、额外帧队列或渲染循环。超过 2 cm/5° 的瞬时跳变、输入间断、generation 变化和恢复显示直接采用新位姿，回放绕过过滤。原始位姿、轨迹、定位和录制不改。
- 同一真实输入回放：A/B/头部逐帧位置 P95 0.340/0.260/0.295 mm → 0.170/0.134/0.159 mm，角度 P95 约减少一半。模拟 20 cm/s、90°/s 最大残差 2.24 mm/0.39°，通过符号反转、断点、回放及 Qt 源/显示分离检查，不作为光学时延或定位精度改善。
- 新版实窗六路视频、三模型加载成功；某次显示间距 8.090 cm，原始输入 8.092 cm。诊断同时提供显示/源位姿；缓慢漂移仍会显示，不能靠平滑证明定位可靠。
- 已构建、部署默认唯一 Qt，关闭诊断；后端和地图未重启。[完整记录](https://github.com/NUSNiuMu/insight-capture-dashboard/blob/feat/egohalo-native/docs/NATIVE_PERFORMANCE.md)，采样、测试、诊断及旧二进制在 `~/workspaces/insight_capture_tests/native_jitter_20261012/`。

## 2026-10-12 · 六路建图竞争优化与定位确认修复

**提交**：[`3e7f139`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/3e7f139)、[`6cc38d8`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/6cc38d8)（`feat/egohalo-native`）。

- 两个 Insight3 接近重叠时，独立全局位姿中心间距约 1.7 cm，原始 VIO 14 秒仅毫米级变化；A 记录 28 次大幅重定位、B 为 0。当前地图仅 8 个确认点，不能套用此前 827 点验收结果。证据指向 A 地图修正不稳定，没有用模型偏移掩盖问题。
- 候选默认两两不超过 5 cm/3°，5 次中至少 3 次支持且含当前观测；重复替代解阻止确认，修正保留完整同一候选 SE(3)。PnP 门限不降低。几何通过但修正不一致时显示定位确认中，无新地图观测时显示 VIO 外推；后端连接和设备离线分别显示。
- 去畸变限制 OpenCV 内部并行、解码后先选帧再转换，并用 typed byte array 避免 ROS 逐字节校验。四路争抢时消息构造约 200–263 ms → 1.7–2.9 ms；真实 ROS CDR 和像素完全一致。14 秒各双目输出 70 帧、四路队列/参考重置均为 0，恢复发布 5 Hz。新增每秒 rig 管线计数。
- SuperPoint 使用最多 8 项图像内容缓存，变化像素/阈值重新计算，不缓存地图 XYZ 或定位修正；真实 TensorRT 重复请求输出一致。Qt 只在展示状态变化时通知，静态原始指标变化不会触发整组重绘。
- 51 项相关 Python 检查、Qt 真 HTTP/状态/轨迹/模型检查、60 个 AU 的硬件选帧像素对照及六路真实窗口通过。最终 60 秒 Ego sink 29.84–30.02 FPS，Insight3 A/B 28.77/28.41 FPS，A/B 大幅重定位均为 0；不是曝光到屏幕延迟。CPU/GPU 中位仍约 83%/93%，不声称整机负载已显著下降。
- Ego 地图保留；新版 Qt、去畸变及 TensorRT worker 已部署，最终一个默认 Qt 窗口、逐帧诊断关闭。后测相机中心间距约 19.3 cm，期间 A 实物视角也变动，尚未与实物测距对照，定位精度和长期漂移仍待验收。稳定标签保持不变。
- [完整性能记录](https://github.com/NUSNiuMu/insight-capture-dashboard/blob/feat/egohalo-native/docs/NATIVE_PERFORMANCE.md)、[定位修正说明](https://github.com/NUSNiuMu/insight-capture-dashboard/blob/feat/egohalo-native/docs/EGOHALO_MAPPING.md)；证据归档于 `~/workspaces/insight_capture_tests/native_perf_20261012/`。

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
