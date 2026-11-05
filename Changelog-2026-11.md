# Changelog 2026-11

## 2026-11-05 · USB 网口重建收流恢复、定位启动恢复与诊断

**提交**：[`8bd9280`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/8bd9280)，分支 `codex/stream-startup-recovery`。本轮仅编译及隔离验证，未生成升级包，未部署客户机或重启本机生产服务。

- 修复“topic 存在但旧订阅不再收到数据”：SDK 图像、VIO、CameraInfo、静态 TF 使用单一可重建的输入参与者。USB CDC-NCM 网口的索引、地址或上下线发生变化时重建输入连接，保留应用、地图与录制管理状态；删除原有辅助组播维护及失真的整机恢复判断。仅更新 Fast DDS QoS 或在旧参与者内重建订阅的实测不足以恢复，因此未保留这些尝试路径。
- 定位移除 `failed` 永久停处理状态。CameraInfo/TF 不齐时明确列出缺项，后续到齐继续处理；Python 与 C++ 将推理连接失败明确分类，当前帧失败后继续处理后续帧，保留地图。不可恢复错误输出堆栈并交由现有容器监管，不切换估计、DDS 或软件推理路径；未调整定位算法和验收阈值。
- 图像输入、SDK VIO 与定位状态分别报告，Qt 视频区保留解码/连接原因，不再统一显示 `Camera offline`。状态变化输出结构化日志，仅保留最近 100 条，重复状态不刷屏。Qt `Copy diagnostics` 复制 JSON（含客户端管线），手机 `Save diagnostics` 下载共享后端快照。
- 在独立网络/ROS 域实跑网口晚于订阅出现、断开及同 IP 重建：接收计数 0→68→140，应用 PID、应用 ROS 节点不变，仅输入代数更新。真实 ROS 图像输入与 Qt 两腕原生显示、头部 H.264 解码均已运行；测试使用既有灰度图像，不是切换硬件彩色模式。
- 同一冻结输入对照：旧版启动时推理短暂不可达后，即使连接恢复仍为错误、地图 0、头部位姿 0；新版自动建出 34 个点并发布头部位姿。运行期再中断后恢复，地图与会话/代数不变。C++ 原生 IPC 单独验证中保留 50 个地图点并在原连接上继续定位。延迟 CameraInfo、未填充 CameraInfo、延迟静态 TF 均覆盖。
- 44 项相关检查通过。Qt 实际点击复制获得有效 JSON；手机页面实际点击下载成功、无 JS 运行异常。所有隔离进程及测试窗口验证后关闭；现场物理设备、完整录制质量和定位精度不计为本轮验收结论。
- 证据：`~/workspaces/insight_capture_tests/stream_startup_recovery_20261105/`；说明见仓库 `docs/STREAM_RECOVERY.md`。

## 2026-11-04 · v2.1.2 单文件升级包

**版本**：`v2.1.2`，源码 `a106741`。交付 `insight-dashboard-v2.1.2.run`，2,154,145,460 字节；SHA-256：`27eb9f2f25526124a755168de29795f29973bdfe2c72c962d76ae21aa78fc395`。

- 汇入本页最近的 Qt 预览/回放、手机重连、录制 DDS、Optimize 与三机自然校准修复。Qt 与原生定位核心重新编译；后端依赖和推理镜像沿用 v2.1.1 已验证版本，替换整份应用目录，不保留旧应用执行入口。新包不包含开发机临时二进制覆盖文件。
- 使用干净提交构建，包含 Insight9/EgoHalo 配置模板；新装默认 Insight9，升级保留原设备选择。升级器、迁移及清理逻辑未变，沿用 v2.1.1 兼容基线，本次仅做上一正式版到新版本的针对性实跑。
- 在独立安装目录、ROS 域、端口和 Compose 项目中，实际安装 v2.1.1 后运行新 `.run` 升级。Qt 在实体桌面连接成功，手机静态页面版本正确，建图/匹配服务健康。设备、外参、任务、操作员和配置保留；原始 MCAP/metadata 哈希不变，新版读回全部 30 条原始 ROS 消息。隔离环境不接相机，不冒充本次实时定位精度验证。
- 升级后成功移除未使用的 v2.1.1 主镜像/定位镜像及测试目录旧安装包，清理无警告；正式采集配置、容器镜像和原始录制未改动。验证期间端口 8875 被其他服务占用，隔离验证改用空闲 18875/18876 后完成，未改客户默认端口。
- 已传至用户电脑 `192.168.11.0:/home/niumu/下载/insight-dashboard-v2.1.2.run`，两端 SHA-256 一致。证据：`~/workspaces/insight_capture_tests/release_v2.1.2_20261104/`，含构建来源、镜像、升级、数据保留及传输记录。

## 2026-11-04 · 恢复弱纹理场景三机自然校准

**提交**：[`a106741`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/a106741)。本机源码与建图二进制已更新；未构建发布镜像或升级包。

- 双目细化沿校正极线做归一化相关和亚像素调整，保留原种子位移/往返约束；腕部初始化使用SuperGlue图像匹配，再对参考帧与共视成熟地图点精修，修复精修漏用参考帧本身。10内点、双参考一致性、覆盖和退化检查保留，无描述子初始化回退。使用zlib无损保存主参考灰度图，避免保留完整帧或增加图像编解码库。
- 固定内部SuperGlue IPC路径，移除不能同时控制两端的feature-socket选项；开发及发布Compose为原生建图服务挂载同一推理socket。
- 现场头部约49个成熟点时，两腕18/19内点均通过。真实手机Start→Calibrate→Stop保存84.9秒、164074消息、32话题；重建后约7.092秒三路定位恢复。校准完成后18.880秒544次坐标更新三路均有效，未出现超过50mm的相对相邻跳变。当前现场不是独立板精度测量。
- 相同旧包、板参考配对、校准完成后原生几何对照：静态头—A/头—B/A—B相对位置RMSE由2.132/2.480/2.850降至1.877/1.882/2.138mm；运动由9.367/9.133/11.922变为8.925/9.476/11.645mm。运动头—B仍增加0.343mm，不能说全项改善；匹配耗时也增加。几何比较未把计算耗时算入可用时间，不能冒充实时融合精度或延迟验收。
- 真实完整性按钮显示当前录制图像流无标称频率缺口，头部VIO98.43Hz仍触发既有99Hz检查，整体结果保留false。校准期间定位告警有开始/恢复记录。源包SHA256核对后归档，正式库恢复原49包、原任务及统计。
- 证据：`~/workspaces/insight_capture_tests/functional_fixes_20261104/`。本地开发覆盖文件将`.native-build/insight_mapping`挂入已有容器；下次正式重建镜像时移除该覆盖，避免覆盖新镜像二进制。原LooperVIO项目只读。

## 2026-11-04 · 手机预览随回放与后端重连恢复

**提交**：[`8d3da62`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/8d3da62)。源码和手机静态页面已更新；未构建镜像或升级包。

- 手机在桌面回放时明确暂停预览，返回 Live 自动重建同一路 WebRTC；页面隐藏、切换相机、关闭预览共用连接生命周期。
- WebRTC 断开或停止出帧后自动重连，关闭预览会取消待重连。没有新增 JPEG 或其他传输回退。
- 真实手机先打开头部1088×1920预览，再从实体 Qt Settings 点 Restart backend/OK；无需手动关闭重开，视频自动恢复并持续播放。再从 Qt Load/Live 切换，手机依次显示 Preview paused for desktop playback 与 Live，实测恢复后视频时间29.747秒。证据同 `functional_fixes_20261104/`。

## 2026-11-04 · 修复实体 Qt、手机与回放实际故障

**提交**：[`0f74369`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/0f74369)。源码及实体 Qt 已更新；未重建发布镜像或升级包。

- 三处任务下拉统一按任务 ID 保持选择，修复列表刷新后回到首项、编辑/启用作用于错误任务的问题。真实 Qt 新建、启用、修改任务并跨页复验；原任务及统计恢复。
- H.264 回放直接使用现有 Jetson 硬件编码器，移除对已删除 `_video_writer` 的引用。真实 Tasks 的 Play 已准备并播放原 EgoHalo take 10，约164秒准备、160秒编码。缺少全局位姿的录制允许视频回放，明确标记缺失轨迹和覆盖率0，不用 SDK VIO 或零位姿补齐；真实 QA 包副本约30fps播放，并显示 `No global pose: insight3_a`。
- 修复回放轨迹随当前位姿有效标记反复清空的问题，绘图结构只初始化一次。位姿缺口时保留历史轨迹及上一有效设备显示，标注 `Pose gap`，当前有效标记与统计保持缺失；实体 Qt 定位到原包14秒时三个模型及各69个历史点均保留。实时输入连接断开不再隐藏正在回放的模型。
- Optimize Stop 与监视线程共享停止状态，用户主动取消最终为 Stopped；文件生成前 View log 禁用，完整日志限制在240px滚动区。真实界面 Run 经 VIO、图像提取进入 COLMAP 后 Stop，并实际打开日志、查看仍可达的结果按钮。
- 手机在桌面回放期间显示 Desktop playback/Paused，提示返回 Live，不再把暂停输入误报为三机掉线。真实 USB 手机 Chrome 已查看该状态及恢复实时。
- 本轮不以单元测试、模拟服务、虚拟屏或接口写请求替代按钮。QA包副本经 Recordings Delete/确认移除，正式录制库恢复原49包；源 QA 包仍在前轮归档目录。证据：`~/workspaces/insight_capture_tests/functional_fixes_20261104/修复与实机复验.md`、截图、动作记录和包清单。
- 三机自然校准另做独立原图/旧包对照；候选匹配改动尚在验证，不把初始化成功率或静止离散度冒充定位精度。

## 2026-11-04 · 录包复用实际 DDS 配置，修复 Qt 预览重建闪黑

**提交**：[`9e742c2`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/9e742c2)、[`41c5e0b`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/41c5e0b)。当前 Jetson 已更新源码和 Qt 程序；未重建镜像或制作升级包。

- 去掉录包专属 CycloneDDS 设置，后端初始化后将实际 RMW 标识传给子进程环境。录包和载荷探测继承同一域及通信配置；开发与发布 Compose 的原始图像编码服务也移除固定 CycloneDDS。没有新增尝试多种 DDS 的回退。
- 修复前手机录制虽提示保存成功，两腕 SDK 话题实际均为零。8 秒 VIO 对照中，当前多 USB 网口场景的 CycloneDDS 仅一路有数据，Fast DDS 三路均有数据。这是当前环境发现/传输差异，不能概括为 CycloneDDS 不支持录制。
- 修复后真实手机约 21.738 秒 MCAP 共 40775 条消息，两腕图像各 652 帧、头部彩色 652 帧，三路 VIO 为 2147/2156/2136 条。另用实体 Qt 录制约 13.6 秒，共同区间内独立订阅收到的 VIO 时间戳均在包中。156 项单元测试、11 项手机流程测试通过，Fast DDS/CycloneDDS 环境继承均覆盖。
- 不再在图像订阅审计中虚报写入队列零丢失。实包图像/IMU 未发现缺帧；头部 VIO 仍约 98.26 Hz，相对既有 99 Hz 检查有约 0.74% 缺口，保留告警。独立订阅未发现录包额外遗漏，尚不能宣布源端及网络全程无损。
- Qt 固定使用配置尺寸维护实时视频对象，避免预览缓存首次得到尺寸时三路一起销毁重建；未知尺寸也始终经 VIC 分离解码表面。受控旧版复现重建，修复后对象保持；实体桌面 35 秒截图观察无黑帧，三路代数不变。
- 七个 Qt 页面及任务、录制互锁、设置、评分、Optimize、重启确认/取消、隔离条目删除完成交互检查。真实手机三路 WebRTC 均实际播放。USB 拔插/供电调整后腕部 B 自动恢复。
- 当前现场两腕尚未全局定位，新包两腕全局位姿为零；手动回放准备明确失败为 `insight3_a has fewer than two pose samples`，未用 VIO 替代全局位姿。USB 音频及 EgoHalo 未连接，未计为硬件通过。复核详情与三段 QA 原包保存在 `~/workspaces/insight_capture_tests/full_function_validation_20261104/`，原任务和原有 49 包已恢复并核对。

## 2026-11-04 · Optimize 支持实际录制的 MCAP 与 H.264

**提交**：[`abe63cc`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/abe63cc)，已更新当前 Jetson 后端、Qt 源码与程序并推送 main；未生成升级包。

- 原失败包使用标准MCAP，旧外部提取脚本却固定SQLite，触发“file is not a database”；同时图像提取不支持当前H.264，Qt又从现场设备配置生成选项，导致EgoHalo旧录制在Insight9现场配置下选择不存在的彩色流。现在使用仓库已有MCAP读取器和硬件H.264解码器，按包内元数据列出设备与图像流，复用原始/JPEG/PNG解码；取消SQLite提取路径和现场配置兜底。
- 所选流的CameraInfo和TF均取自同一包，将SDK VIO换算到其光心，按实际解码尺寸缩放内参。校正图、原始鱼眼和常规畸变各使用对应COLMAP模型。缺少TF时说明具体帧；早期缺少腕部TF的包不会借用当前设备外参。运行目录按录制、设备、流命名，结果读取不再固定彩色目录。
- 启动与停止等待移至工作线程；进度识别实际的`stdbuf`命令。模拟400ms停止等待期间，其他HTTP请求约3ms。真实Qt在隔离服务完成包内EgoHalo/Insight3选择、H.264左右目切换、Run/Stop和轨迹加载；当前设备配置为Insight9时仍正确列出EgoHalo录制输入。
- 原失败包 `egohalo_4x4_static_20261029_take_0010_20261030_114327` 已实际完成全流程：4417个光心VIO位姿、215张H.264图像；COLMAP注册210/215张。复用的既有导出工具按原规则过滤7个离群位姿，导出203点；Sim3关联199点，实体Qt成功加载2000个显示VIO点与203个重建点。COLMAP工具记录约1954秒（32.6分钟），保留实际耗时。结果是离线重建流程验证，实时校准问题见本页独立诊断条目。
- 另验证Insight9 JPEG与腕部原始图像、EgoHalo鱼眼内参、已知90度旋转下的光心杠杆变换、错误输入/缺包响应、实际重启后的输入接口和结果读取。原始MCAP未改写。临时Qt/Xvfb/私有API均已停止，生产Qt继续运行。
- 证据：`~/workspaces/insight_capture_tests/optimize_failure_20261104/`，含原始失败、实包日志、最终状态、接口轨迹、实体Qt结果/曲线、隔离UI操作及部署校验。

## 2026-11-04 · 统一腕部定位的十点设置

**提交**：[`0a2c161`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/0a2c161)，已更新当前 Jetson C++ 定位程序、ROS 适配器和 main；未生成升级包。

- 腕部初始 PnP 已要求10点，但地图就绪和后续精修仍要求40点，导致低于40个成熟地标时始终 `map_not_ready`，或初始求解通过后仍被精修拒绝。地图就绪、腕部初始求解、精修、保留观测更新现在共用同一个10点常量；头部回环40点及重投影、覆盖、退化检查保持原设置。原始 LooperVIO 项目未修改。
- 同样的20点查询，旧版返回 `no_geometric_match`，修复版两腕均通过；仅20个成熟地图点时，旧版返回 `map_not_ready`，新版通过。完整几何、异常对应点拒绝、接受后地图更新、重置和位姿图测试通过。这些是合成几何功能验证，不是实机精度结果。
- 现场同一纸箱场景已从 `map_not_ready` 进入实际匹配，但仍未完成腕部校准。只读灰度快照中，头部90个原始双目匹配，经亚像素及几何检查后保留14个；22点成熟地图与腕部A/B分别只有9/6个候选对应。三路图像、VIO、时钟正常，当前有效三维对应仍不足。已请用户改用共同可见、有文字/图案、避免背光的场景，未将本次现场校准写为通过。
- 用户要求维持当前场景，继续完成只读细分诊断：89个可运行LK的初始点中，27个满足既有1.5px种子位移范围，20个通过往返，最终14个通过极线/视差。7–41窗口扫描只保留10–15点。离线极线相关原型在同一20组三路帧中得到53个成熟地标（LK为9），但只让A成功7帧、B仍为0；B通常只有7–9个初始PnP内点。相同41个三维点的单帧查询试算，BF对应数A/B为19/14，SuperGlue为30/22，几何内点由12/12增至22/16。这些替代匹配仅保存在测试目录，未上线；单帧PnP与静态离散不作为实机精度结果。
- 证据：`~/workspaces/insight_capture_tests/calibration_live_20261104/`，含旧新程序、构建、几何对照、实体屏幕、实际灰度图及只读匹配统计。

## 2026-11-04 · Recordings 刷新与删除提速

**提交**：[`c435614`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/c435614)，已更新当前Jetson后端、Qt源码和程序；未重建镜像或升级包。

- 现场49个标准MCAP的目录发现、列表生成和ID解析，约97%的耗时来自重复使用Python解析器解析YAML。删除前也会全库解析，而且原删除直接阻塞HTTP主线程。现使用已有PyYAML的安全C解析器，按内容复用有界元数据解析结果；每次读取仍检查当前内容，快速改写也会失效，返回独立副本。
- 回放清单按内容指纹缓存小型状态标识，缓存保留状态与质量信息，帧数组随本次读取释放；刷新继续发现新目录、检查文件存在性并计算当前大小。目录扫描跳过没有metadata的普通目录。没有增加持久索引、恢复路径或新依赖。
- 删除的目录解析和实际磁盘删除移至工作线程，确认实际完成后返回成功；Qt显示 `Deleting…`，完成、失败或取消后清除状态。
- 同49包逐字段比较，元数据、列表内容和标识一致；验证快速写入、删除后读取、返回值隔离、回放状态变化及404/400错误。模拟加入400ms磁盘延迟时其他HTTP请求约4ms，事件循环最大间隔约23ms。真实Qt通过取消确认、删除进度和删除后列表刷新。
- 实际Qt刷新 **14918ms → 868ms**；接口重复刷新约0.9–1.3秒，空缓存首次加载约3.3秒。用临时标准MCAP验证生产删除接口，约0.70秒，期间健康接口约5–76ms；测试后49个原录制仍在。临时包与原有大包不是同一个文件，删除数值用于验证当前接口响应。
- 建图服务保持同一session，三路仍已定位。证据保存在 `~/workspaces/insight_capture_tests/recordings_latency_20261104/`，含原始分析、49包一致性、缓存更新测试、临时删除测试、真实Qt交互和实际接口计时。

## 2026-11-04 · Native 英文界面、紧凑画布与建图启动时钟修复

**提交**：[`38a50cb`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/38a50cb)、[`ddb18f6`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/ddb18f6)，已更新 main 及当前 Jetson 源码、Qt 程序与 ROS 定位服务。本次未重建镜像或升级包；按用户要求，全部修改结束后统一打包。

- Native 七页导航、按钮、弹窗、状态与错误提示统一简洁英文，任务文字和路径保留用户输入；移除中文翻译资源依赖。七页真实 Qt 控件与任务、录制、评分、优化、设置、删除流程通过隔离 API 验证，拒绝连接场景显示英文 `Connection refused`。
- 两路腕部上下排列，头部占相邻整列。按实际解码尺寸收紧画框，图像保持完整比例；直接预览没有 JPEG 尺寸时也能正确布局，更新尺寸不重建视频实例。实体 2560×1440 屏幕实测腕部画框宽约435像素、头部约622像素，3D区域由约760扩至1219像素。另覆盖Insight9、EgoHalo、尺寸尚未就绪三种布局及1280/1600宽度六种组合。
- 建图停在0点的直接原因是时钟域：Insight9消息使用设备启动计时，旧 `SourceClock` 却固定偏移为0，预热100条即声明就绪，导致头部帧持续被重置时间门槛丢弃。现以初始接收差最小值建立并冻结设备到ROS时钟映射，状态如实报告方法；录制前NTP检查保持独立。没有增加重启看门狗或第二条定位路径。Qt状态同步使用当前 `map_match/confirmed` 字段，建图未完成时不再直接显示正常建图。
- 旧新时钟对照验证UTC/启动计时、重置门槛、100样本预热及后续抖动不移动偏移。完整关闭再启动建图服务后产生92个地图点和头部位姿；第二轮启动遇设备断开，接回后在相同服务session、进程未重启的情况下自动恢复三路定位，取得约250个地图点。
- 三路实机Pose在8秒观察中各收到219–221条消息，时间单调且落在共同30Hz网格，三路共有219个相同时间戳；实体Qt三路各有300个轨迹样本，视频持续更新约29–30fps。该检查验证输出与启动恢复，不代表新增定位精度评估。
- 证据：`~/workspaces/insight_capture_tests/qt_english_layout_20261104/` 与 `mapping_clock_startup_20261104/`。后者保留设备断开期间的超时记录及接回后的恢复结果，未将缺设备阶段标为通过。

## 2026-11-04 · v2.1.1 单文件升级与固定兼容基线

**提交**：[`a5d2208`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/a5d2208)。交付 `insight-dashboard-v2.1.1.run`，2,092,960,214 字节，SHA-256 `958b3a220f74f772172de2c74a24c0cfdcd4951c3997b50c771a229b6f2dee62`；只需 `bash insight-dashboard-v2.1.1.run /原安装目录`。

- 使用原始发布镜像和安装器，分别实际安装 v2.0.6、v2.0.7、v2.0.8、v2.1.0，再执行同一个 v2.1.1 文件直接升级，四组均通过。旧版为 Insight9，v2.1.0 另覆盖 EgoHalo。未增加旧版运行兼容栈或版本拒绝门槛。
- 验证设备配置、ROS domain、相机外参、操作员、任务、自定义标定、环境配置保留；旧安装下生成的 MCAP 与 metadata 哈希一致，30条ROS消息完整读取。安装后的真实 Qt 程序在私有 Xvfb 中连接成功，新英文手机页可访问。旧正式镜像和旧安装包按现有策略清理。另有25项迁移/服务/清理回归和完整包检查通过。
- 验证在独立目录、ROS domain 219 和独立缓存进行；完成后恢复现场服务，生产配置哈希未变。升级包已传到用户本地并核对 SHA-256。证据保存在 `~/workspaces/insight_capture_tests/release_v2.1.1_20261104/`。
- 按用户要求，**v2.1.1 固定为后续升级基线**。普通版本复用这次旧版兼容结果，仅检查构建产物、上一正式版到新版的基本升级及本次改动功能。只有升级器、配置迁移、安装布局、Compose、依赖或数据格式变化时，针对受影响旧版补测，不再每次重复全量历史版本矩阵。规则见仓库 `docs/DEPLOYMENT.md`。

## 2026-11-03 · 补齐异常提示语言并验证热点自动恢复

**提交**：[`ccc09b4`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/ccc09b4)，已更新当前 Jetson 源码、手机静态页面和 Qt 程序/运行库。

- Qt 将官方 Qt Base / QML 中文翻译直接嵌入程序；不要求目标机额外安装语言包。真实拒绝连接场景中，旧版提示 `Connection refused`，新版为“连接被拒绝”；补齐任务审核状态/作废原因的中文显示，七页导航通过。
- 手机补齐三个常见手动合包错误的英文说明，已验证列表中的错误和操作失败提示均为英文。任务→录制→录制中校准→保存→合包→结束任务流程及320/390/768布局再次通过，资源版本已更新。
- 真实断开 DEEP-RD 后重新连接，没有手动重启热点，系统在约9秒内恢复 AP 和 NAT。手机重新选择采集热点后网关与域名访问均通过，Insight9 视频连续更新、约15fps。Android 可能在断开期间选择其他已保存的网络，不能把这误称为自动保持原热点。
- 未重启 Jetson、未重打旧升级包；三机实录与物理屏幕显示仍待设备条件恢复。证据为 `ui_hotspot_20261103/` 下的 `qt-framework-translation.json`、`qt-take-translation.json`、`mobile-followup-result.json`、`uplink-reconnect.log` 与手机视频统计。

## 2026-11-03 · Qt 中文、手机英文与单网卡采集热点

**提交**：[`9428a1f`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/9428a1f)，已推送 main，当前 Jetson 的源码、Qt 程序、手机页面和主机热点配置已更新；未重打原 v2.1.0 单文件升级包。

- Qt 七个页面的导航、状态、结果、对话框与常用术语统一中文；手机采用英文、系统字体、浅灰背景与白色卡片，保留共用录制、录制中校准、手动回传合包链路。
- 七页真实 Qt 控件通过隔离 API / Xvfb 测试，覆盖任务新增/编辑/进入、评分、优化启停、话题录制、设置与删除确认。手机 11 项接口回归通过；真实 Chromium 完成任务、起录、录制中校准、保存、手动回传和结束任务操作，320/390/768 像素布局正常。隔离输入不等同于三机现场采集。
- Jetson RTL8822CE 原驱动只启用一个接口。用完全同版本 R36.4.3 官方源码开启双接口，实际加载后同时运行 DEEP-RD 上网与 JETSON_CAPTURE_3189C2 热点；NetworkManager shared 使用 iptables 提供 DHCP/DNS/NAT。系统服务和联网事件同步热点信道，原驱动仅留安装备份，没有运行时换驱动回退。
- 真机 OnePlus HD1910 从热点获得 10.77.0.170，网关和 DNS 为 10.77.0.1，Android 标记 Wi-Fi VALIDATED；访问 Jetson、外网 IP 和域名均通过。热点下 Insight9 1088×1920 预览约15fps，14秒内解码帧12→194，页面无脚本错误。测试不是借用手机蜂窝网络。
- 当前只有 Insight9，未进行新的三机实录/校准。没有连接物理显示器，Qt 最终屏幕显示待补测；Xvfb 的 CUDA/GL 互操作异常不能归为实际显示结果。热点服务已启用并启动成功，未重启 Jetson 验证开机恢复。
- 使用说明：[单网卡采集热点](https://github.com/NUSNiuMu/insight-capture-dashboard/blob/main/docs/CAPTURE_HOTSPOT.md)。证据：`~/workspaces/insight_capture_tests/ui_hotspot_20261103/validation-summary.json`、真机截图和网络/界面日志。

## 2026-11-03 · 修复手机预览首次冷启动失败

**提交**：[`700984a`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/700984a)，已推送 main 并更新当前 Jetson 手机静态页面，无需重启后端。

- 根因已复现：预览进程空闲45秒退出，首次请求触发懒启动；旧页面只读取一次就绪状态，把启动中误判为失败。旧版实际手机冷启动报“服务未就绪”，随后worker已健康，页面仍没有视频连接。这解释了此前预热后测试能播放、正常首开却失败。
- 改为在同一路WebRTC连接前等待服务就绪，显示启动状态；限定等待时间并保留明确错误。取消、切换相机时旧请求不再连接，没有备用图片或其他传输路径。
- OnePlus HD1910 的 Chrome 和自带 Heytap 浏览器均确认worker已完全退出后首开成功；Chrome短测1088×1920、138帧解码，2帧丢弃、16个RTP丢包，未声明零丢帧。Heytap首开画面已截图保存；未起录或做定位精度测试。
- 6项生命周期检查通过；证据在 `~/workspaces/insight_capture_tests/mobile_insight9_preview_20261103/cold-start-result.json`、`冷启动对照.md` 和截图。只改页面启动等待，定位、录制和编码未改；现有v2.1.0单文件升级包未重新构建。

## 2026-11-03 · Insight9 手机预览恢复与真机检查

**提交**：[`349b53f`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/349b53f)，已部署当前 Jetson，配置为 `jetson-nx`。

- 按头部设备优先排列手机预览选项，保留头部多视角顺序；离线相机立即提示无图像输入，更新页面资源版本。复用原 WebRTC 硬编链路，没有增加图片回退或修改录制、定位算法。
- 实际 OnePlus HD1910 经 Wi-Fi 使用 Chrome 播放 Insight9 1088×1920：约15fps、209帧解码、解码丢帧0、RTP丢包0。自带 Heytap 浏览器同样显示实时画面，关闭重开通过；不是只在 Jetson 本机播放验证。
- 本次重启空闲后端并刷新页面、重建预览连接后恢复。此前失败时的连接状态未捕获，初始根因未确定，不能据此判定浏览器不兼容。腕部当前无图像输入，未进行新录制或三设备精度测试。
- 证据：`~/workspaces/insight_capture_tests/mobile_insight9_preview_20261103/`。已传出的 v2.1.0 单文件升级包未重新构建，本条变更只更新源码与当前运行实例。

## 2026-11-03 · 升级成功后清理旧 Release，并完成真实复测

**提交**：[`aa2492d`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/aa2492d)，当前单文件 `insight-dashboard-v2.1.0.run` 已更新。

- 升级器验证新后端和所需容器的运行、健康及镜像版本后，清理未被容器引用的旧正式 Dashboard/LooperVIO 镜像和被替换的无标签推理镜像。清理安装目录、其 release/ 和当前安装器目录中的已知旧版本发布包；当前安装器、配置、标定、录制数据及无关文件保留。失败时保留旧版本，移除原 `--rollback` 入口；没有新增自动回退。清理记录写入安装目录 `.upgrade-cleanup.json`。
- 停止旧容器时覆盖全部 Compose profiles。清理遇到权限/引用等问题会明确记录，不把已启动的新版本判为升级失败。
- 10项清理边界、10项服务/升级、6项单文件安装器测试通过；真实使用原始v2.0.8安装后执行新.run，删除v2.0.8 Dashboard及旧推理镜像、3个旧包文件。被额外容器引用的v2.0.6/v2.0.7镜像保留，当前安装器和无关文件保留；任务/外参/操作员等保留，MCAP及metadata哈希不变，30条消息完整读取，手机/API/Qt启动正常。
- 结束后已恢复EgoHalo的7个生产服务，生产配置哈希与保存状态一致。测试使用独立交付目录，原始发布文件作为复测素材保留在范围之外；证据在 `/home/nvidia/workspaces/insight_capture_tests/release_cleanup_20261103/`，结果见 `升级清理验证结果.md` 和 `e2e/result.json`。

## 2026-11-03 · 原始 Release 到单文件安装器的真实升级验证

- 暂停当前采集服务，在独立目录和 Compose 项目使用原始 v2.0.8 发布包、原始 `update.sh`、原始 Dashboard 与推理镜像实际安装，4 个旧版服务成功运行。
- 原样执行交付的 `insight-dashboard-v2.1.0.run` 升级，没有模拟 Docker/HTTP。新版手机/API、原生核心与推理服务正常，安装到宿主机的 Qt 在私有显示器上连接真实后端启动成功。
- 自定义外参、ROS 域219、操作员、任务、.env及独立现场配置保留；旧镜像生成的标准 MCAP 与 metadata 哈希不变，30 条 ROS 消息完整读取；缺少可选语音资源时提示后继续。复用了同机复制到独立测试卷的 GPU 引擎缓存。
- 验证后停止测试容器并清理专用卷，恢复原 EgoHalo 7 个服务，生产配置哈希和原保存任务状态一致。测试目录及完整日志在 `/home/nvidia/workspaces/insight_capture_tests/release_upgrade_e2e_20261103/`；本次无需修改升级器或重新发布文件。

## 2026-11-03 · Release 收敛为单文件离线升级

**提交**：[`24a5d02`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/24a5d02)，已推送 `main`。

- 发布脚本统一保存 Dashboard、LooperVIO、SuperGlue 三个镜像，连同当前更新器封装为单个 `insight-dashboard-v2.1.0.run`。客户只需 `bash insight-dashboard-v2.1.0.run /原安装目录`，无需手动解压或分别加载依赖。
- 保留旧 Release 一次性迁移、配置/标定与原始数据，删去外部依赖压缩包发现逻辑；安装临时文件结束后清理。升级说明只保留准备事项、一条命令和目录含义。
- 6 项自解包/打包测试和 10 项服务/升级回归通过，包括含空格路径、错误传播、损坏载荷、帮助命令、三镜像单次导出、旧配置与可选语音失败。真实交付文件另行校验内置更新器、三个镜像标签与 gzip 完整性。
- 重新构建主镜像末端应用层以携带最新升级器。此次只修改部署和交付工具，未重启正在运行的采集/定位服务。以单文件交付替代此前三个压缩包。

## 2026-11-03 · 清理遗留功能、独立位姿发布及旧 Release 升级适配

**提交**：[`a677a49`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/a677a49)、[`9fb4507`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/9fb4507)，已合入并推送 `main`，当前 Jetson 已部署 v2.1.0，配置保持 `jetson-nx-egohalo`。

- **清理**：删除 WiLoR、系统医生、通用设备维护 CLI、单相机 ChArUco 工具、未用稠密双目模块及 Torch 对照/兼容入口；删除 Torch 等主镜像依赖。在线 SuperGlue/LooperVIO、COLMAP、必要开机网络/时钟工具、离线语音保留。JPEG 与回放视频采用既定硬件单路径，不再生成 Native/WebRTC 隐藏备用 JPEG。默认定位遮罩 20%→0。
- **三路输出**：改为每路根据实际可用 VIO 独立发布，保存同一 30 Hz 时间点的共享纠偏快照；一台缺帧不再拖停其余设备。延迟到达的位姿采用该时间点对应的地图变换，避免错用更新后的变换。SDK 跟踪异常时清除定位状态的策略仍未修改。
- **旧 Release 升级**：新增安装阶段一次性迁移，运行时保持当前单一配置格式。v2.0.6/v2.0.7/v2.0.8 的实际镜像配置均已用新镜像迁移并通过 Compose 检查；补齐 mapping、迁移 post_processing→runtime、任务/会话索引，保留 .env、设备外参和原始录制，修改前自动备份。新更新器支持 `--install-dir` 指向旧目录；不按旧版本号拒绝升级，可选语音失败提示后继续。必须从新部署包启动更新器；老更新器仍引用已删除工具。推理镜像包在主包旁边时一并加载；稳定旧健康探针路径链接到同一规范模块，没有第二套实现。
- **验证**：156 项回归、14 项独立位姿验证、6 项硬件媒体路径模拟检查、5 项配置迁移及 10 项服务/更新器测试通过。真实主镜像 NVJPEG、H.264 12 帧硬编硬解和时间戳、COLMAP 3.9.1 通过；新 TensorRT worker 现有引擎缓存校验、预热和探针通过。Qt 六个工作页面和空间视图在隔离模拟后端验证；实际发布包解压启动器通过。实际归档已生成，包含 Dashboard+同版本原生核心、单独推理镜像、新升级部署包。
- **构建**：主镜像 Docker 列示 10.8GB→4.09GB，原生核心129MB未改，推理镜像2.13GB。复用与旧源码/编译配置核对一致的 COLMAP 二进制、相同 ONNX/TensorRT/CUDA 库完成本机构建，工厂 Dockerfile 仍可完整构建。打包时复用这批已验证镜像与 Qt 产物，未重复编译。
- **现场**：7个容器运行且无重启，建图核心与推理健康；/healthz、/mobile、录制及定位 API 正常，WiLoR API 404。原保存会话保持不变。当前没有新相机定位输入、地图点仍0，与部署前一致，本次没有新增精度测量。USB采集盘缺失仍明确显示NVMe备用存储；未连接USB音频设备使可选语音服务不可用，不影响手机/Qt入口。
- **交付**：`/home/nvidia/insight-capture-dashboard/release/INSTALL-UPGRADE-v2.1.0.md`、三个 `.tar.gz`、`SHA256SUMS-v2.1.0.txt`；验证和构建证据在 `/home/nvidia/workspaces/insight_capture_tests/deploy_prune_20261103/`。

## 2026-11-02 · 按审查清理可选功能，统一单 MCAP 与手动回放准备

**提交**：[`e8d9c63`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/e8d9c63)、[`cd08b1e`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/cd08b1e)，已推送 `main` 并部署当前 Jetson，配置保持 `jetson-nx-egohalo`。

- **删除**：UMI Zarr/LeRobot、夹爪追踪与开合提取、设备骨架叠加、固定检测位、Lite/Lite779、自定义组合包/SQLite/多文件分包兼容、稠密地图/RViz、OpenClaw、假位姿；清理对应API、Qt入口、配置、文档及专用依赖。保留WiLoR、COLMAP、在线SuperGlue/LooperVIO、定位遮罩、固定离线语音和设备CLI。宿主捕获插件绑定与项目缓存同步清理，其他OpenClaw插件保留；已运行语音服务重启加载新代码。
- **格式与触发**：每条录制一个标准MCAP，内部多Chunk，保留metadata.yaml和任务元数据；EgoHalo两端原始暂存仍手动合成一个MCAP。移除回放后台队列与自动触发，Qt点击“准备并回放”后才生成缓存。原录制文件未删除、迁移或转换；现场相机配置和其余调参保留。
- **已完成验证**：182项回归、8项配置/升级隔离测试、Qt八入口、手机交互和发布包装配通过；真实合成MCAP内2个Chunk，手动准备、fast/deep检查与双端合包后CDR一致性通过，旧格式拒绝。最终镜像CUDA/FP16、COLMAP、NVJPEG、H26412/12帧及时间戳通过；部署后API正常、删除接口404、Qt两路腕部各绘制150帧以上。发布包装配中的Docker构建/保存为模拟，不表示已导出客户镜像压缩包。
- **部署**：7个服务运行、未发生容器重启；主镜像Docker显示11.0GB→10.8GB，原生建图129MB未改。复用SHA256核验后的相同COLMAP/WiLoR产物完成本次构建，工厂Dockerfile仍保留固定版本获取流程。定位算法源码未改。
- **现场与停止点**：头部EgoHalo原本无输入；部署后腕部A图像正常但VIO未到，新旧镜像独立订阅8秒均A0条/B795条，尚未确定设备或DDS端原因。用户要求不再验证，已停止进一步检查和录制；未进行定位精度验收或后续音频测试。
- **记录**：`/home/nvidia/workspaces/insight_capture_tests/feature_cleanup_20261102/功能清理与单MCAP验证.txt`、执行清单、镜像/构建材料指纹与已完成测试日志。

## 2026-11-02 · Qt + 手机双入口与运行镜像精简

**提交**：[`f470e97`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/f470e97)，已推送 `main` 并部署当前 Jetson；设备配置保持 `jetson-nx-egohalo`。

- **做了什么**：移除电脑 Web 页面、Babylon、Firefox kiosk 和 Playwright/Chromium 镜像层，保留本地 Qt 与手机页共用后端。两端提供任务管理、保存后手动合包；Qt 发布分发已编译客户端和独立运行库，镜像升级同步宿主客户端并保留现场配置。原生建图服务独立为最小 Ubuntu 运行镜像，不携带 ROS、Python、模型或编译器。
- **体积**：同一机器 Docker 显示主镜像 **13.1 GB→11.0 GB**，建图镜像 **13.6 GB→129 MB**；推理镜像不变。共享层使这些数字不能相加作为释放磁盘量，未批量删除旧镜像与缓存。
- **验证**：55 项相关测试、8 项配置/升级隔离测试通过；手机与 Qt 真实交互、手动合包、Qt 产物发布包装配/解压启动通过。最小建图镜像实际协议和位姿图检查通过；最终主镜像 CUDA、COLMAP3.9.1、硬件 H.264 编解码12/12帧及时间戳验证通过。部署后7个服务无重启，API/手机/模型资源正常，旧电脑页面404；现场 Qt 两路腕部均收到并绘制100帧以上，关闭测试客户端不影响后端。
- **边界**：EgoHalo 头部部署前后均无图像/VIO，未录新包或宣称三设备精度验收；腕部约30Hz。USB未接入，保留可见NVMe提示。发布包装配验证中的Docker构建/保存为模拟，不表示已导出完整客户镜像压缩包。未修改定位算法。本次构建复用现有相同COLMAP3.9.1产物；干净工厂构建仍按Dockerfile编译。
- **复核**：`/home/nvidia/workspaces/insight_capture_tests/qt_mobile_cleanup_20261102/精简与部署验证.txt`、镜像元数据、测试日志和部署快照。

## 2026-11-02 · 配置切换自动联动服务

**提交**：[`e8b8748`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/e8b8748)，已合入并推送 `main`，部署当前Jetson，最终保持 `jetson-nx-egohalo`。

- **做了什么**：设备选择校验配置与采集状态，停止旧配置读取者后替换配置，按跨ROS域、校正与编码配置启停服务；普通启动、开机unit模板、镜像升级复用 `deploy/device_services.sh`。升级同时刷新Compose与宿主工具，保留现场配置/标定；发布支持两种Jetson头部配置。未增加定位路径或自动算法回退。
- **保护与行为**：录制、保存或手机命令执行期间拒绝切换；后端运行但状态不可查询时停止操作。`--no-start` 供离线安装准备使用。保留现有可见USB/NVMe存储策略，切换保留模型推理进程。
- **验证**：21项相关测试和8个隔离服务切换/升级场景通过，两份Compose及Bash语法检查通过。真实Jetson完成EgoHalo→Insight9→EgoHalo；专用服务按配置停启，手机设备及预览列表同步，推理进程未重启。两项原有全仓结构检查失败在基线已存在，未扩展到本次功能之外。
- **边界**：头部EgoHalo前后均无图像/VIO输入，腕部输入新鲜，本次不宣称完整预览、录制或定位精度验收。未开启浏览器，未重新打包客户镜像；开机unit模板更新但现场未新增systemd服务。
- **复核**：`/home/nvidia/workspaces/insight_capture_tests/device_profile_services_20261102/配置切换与服务联动验证.txt`、API/容器快照及测试日志。

## 2026-11-02 · 当前部署统一合入 main

用户授权后，将 `feat/egohalo-native` 的43个后续提交快进合入 `main`，主线从 `c51314a` 更新到 `2031cb8`，已推送。生产目录切换至 `main`；前后均为同一 `2031cb8` 提交，源码内容不变，没有重启服务或切换设备配置。当前仍使用 `jetson-nx-egohalo`。

删除已完整合并的 `feat/egohalo-native` 本地及远端引用，不归档。现在只保留 `main` 与另一产品线 `hz-capture-v1-aruco`（本地main，远端两条）。同一部署提交已有87项相关测试通过；此次只更新分支归属，无新代码变更。设备配置选择与Compose服务自动联动、发布打包支持多配置仍是后续事项，本次未修改。

## 2026-11-02 · 删除六个历史专项分支

按用户明确要求不归档，删除下列分支的本地及远端引用：`codex/jetson-hwdecode-poc`、`deploy/lite-779`、`experiment/preview-rendering`、`experiment/qt-live-frame-deadlines`、`feat/insight7-triple-camera`、`perf/egohalo-mapping-pipeline`。前两项原本仅有远端引用；其余本地引用同步删除。

删除前核对工作区绑定与远端提交，远端删除带精确提交校验。旧 pipeline 工作区转为原提交的分离HEAD，保留文件和未提交内容；没有创建归档、标签或备份分支。未删除录制和设备配置，也未重启服务。当前仅保留 `main`、`feat/egohalo-native`、`hz-capture-v1-aruco` 三个不同名称的分支（本地2、远端3），运行版本仍为 `feat/egohalo-native` 的 `2031cb8`。

## 2026-11-02 · 无用代码清理合并部署与已合并分支删除

**版本**：`feat/egohalo-native` 已从 `5ddeaf1` 快进到 [`2031cb8`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/2031cb8)，已推送云端。

- **部署**：用户审查后授权合并部署。确认无录制、无保存任务后，重启 Dashboard 和 Python 定位服务；当前设备配置保持 `jetson-nx-egohalo`。本机通过源码挂载生效，没有重新打包客户发布镜像。
- **验证**：相同提交已有87项相关测试通过；实际容器导入通过，健康、手机、录制、相机及建图接口正常，手机页面HTTP200。两路腕部输入新鲜；头部EgoHalo在部署前后均无图像/VIO，地图等待输入，未宣称完成三相机精度验证。
- **分支**：删除已完整包含于部署分支的 `codex/cleanup-unused-code-20261102` 本地和远端引用，工作区分离HEAD保留文件。保留默认 `main`、当前部署分支及 `hz-capture-v1-aruco` 产品线；其余6个专项分支仍有独立提交而保留。现有本地6、远端9、同名去重9个分支。
- **功能清单**：按分支列出产品能力与试验能力，区分当前部署与未合并工作；旧 `perf/egohalo-mapping-pipeline` 是旧栈试验，不作为当前新算法的线上能力。
- **复核材料**：`/home/nvidia/workspaces/insight_capture_tests/cleanup_deploy_20261102/部署及保留分支功能清单.txt`，并附分支引用、独立提交分析和前后API快照。

## 2026-11-02 · 未引用代码清理（待审查，未部署）

**提交**：[`2031cb8`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/2031cb8)，审查分支 `codex/cleanup-unused-code-20261102`。

- **做了什么**：复查源码、测试、工具与入口后，删除旧 Python 三角化及返回类型、旧多视角输入与参考选择器、无调用的夹爪宽度统计、旧录制话题分组和 `bagplay_topic` 转发，共7个定义；清理12个无调用或随删除失效的导入/转发名称，修正一条将腕部主定位特征提取称作地图回退的旧注释。9个文件净减少202行，没有引入替代路径。
- **保留依据**：`StereoCalibration` 仍供稠密几何验证使用；`normalize_transcript` 仍被测试从语音入口导入；历史包读取、现有采集功能与明确保留的手动 PyTorch 对照实现不按无生产调用盲删。旧 `api.bagplay_topic` 和 `voice.service.LOCAL_COMMAND_ALIASES` 导入面移除，真实实现路径保留，供审查时核对外部私有脚本使用情况。
- **验证**：清理前后同一组87项录制、校准、映射重置、语音、存储、导出测试均通过；实际几何、姿态插值、双目中心、共享最新帧队列及四套配置检查通过。对照基线AST，其余536个顶层函数/类实现保持一致；差异格式检查通过。未修改测试源码或依赖。
- **状态**：仅审查分支已提交推送，未合并 `feat/egohalo-native`，现场仍为 `5ddeaf1`；没有部署、重启服务或操作录制数据。
- **审查材料**：`/home/nvidia/workspaces/insight_capture_tests/unused_cleanup_20261102/删除清单_待审查.txt`、`清理差异.patch`、`review_manifest.json`、前后测试日志与定义对比。
