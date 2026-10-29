# LooperVIO 共享定位与 EgoHalo 适配

更新日期：2026-10-29。源代码提交：[`447ee5c`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/447ee5c039bcfb151a98edbe0bc510ba8c9c987f)，分支 `feat/egohalo-native`。

## 当前实现

Insight9 和 EgoHalo 共用一个 LooperVIO C++ 地图核心、一个三路 ROS 适配器及 SuperPoint/SuperGlue 推理服务。原始 LooperVIO 项目保持只读；迁入版本、改动和指纹见主仓库 `native_mapping/third_party/loopervio/ORIGIN.json`。

关键帧按时间采样，静止也可建图；主定位使用经多帧验证的优化地标。局部 BA 和回环更新后，保留腕部观测的地标身份并同步更新三路修正。地图版本在一次事务内提交，三路位姿在共同的 30 Hz 网格发布。各设备保留自身 VIO，软件接收时间偏移估计不等同于硬件同步。

旧 Python 建图、EKF 融合、无调用的兼容入口和备用录制恢复路径已移除。历史 SQLite/composite 包的实际读取能力继续保留。此前 Wiki 中关于旧融合和 cube-marker 定位的说明属于历史方案，当前链路以本页及主仓库 `docs/INSIGHT9_SPARSE_MAPPING.md` 为准。

## EgoHalo 与 Insight9 输入

设备 profile 的 `mapping` 显式指定头部双目图像、CameraInfo、VIO、IMU、物理双目中心及输出坐标系。Insight9 直接使用红外校正图；EgoHalo 经过原有跨域中继和鱼眼校正，输入前置双目图。两者共用地图优化、匹配和发布逻辑。

EgoHalo 使用带标定版本的校正帧查询 TF；物理双目中心由 `center_left_frame` 和 `center_right_frame` 计算。外参未到齐时等待，旧标定坐标系的迟到图像不进入当前几何。原始内外参没有被交换、拟合或改写。

## 配置、录制与状态

`config/runtime.json` 是唯一运行配置，腕部遮罩读取 `localization.gripper_mask_height_ratio`，从下一次特征处理生效，实际应用值写入状态。现场旧配置需显式迁移到该结构，并为相机配置补齐 `mapping`；缺失配置直接报错，不回读旧文件。

新录制采用单 MCAP。中断恢复先复制原始目录；SQLite 只在副本写回 WAL，然后重建索引、完整转换，并核对全部子包各话题的消息数量与类型。失败不跳过坏子包、不换转换器。全部通过后发布恢复包，原始目录保留为 `_staging/.<录制名>.original`，输出清单记录其路径。

媒体能力与实际运行状态分别报告，逐相机记录最近成功的 JPEG 输出。无预览时按需暂停的 worker、存储探针和已恢复原始归档不再误报故障或待恢复；备用存储提示继续保留。

## 验证与部署范围

- 54 项相关 pytest、7 项输入/几何适配测试、13 项坐标链路测试通过；设置、编码及真实 MCAP/SQLite 恢复验证通过，覆盖 WAL、损坏子包及转换失败。
- 六路模拟图像/VIO 经真实录制器写入单 MCAP，共 360 条测量消息，无丢失或重复。
- 一段静态和两段动态包的 23,436 个位姿发布样本，在清理前后逐字段一致；Insight9 内外参计算也与适配前一致。这是无回归验证，不表示新的实测精度数值。
- 真实 EgoHalo 标定可输入当前 C++ 核心并通过合成投影几何检查。旧 EgoHalo 包缺腕部 TF，该检查显式使用另一段录制的腕部标定夹具，不作为三机实测精度。
- 全量 unittest 中另有四项既有断言失败：旧脚本清单、界面英文限制、旧启动循环源码断言和任务拒绝文案；修改前快照可复现。两项启动器测试在宿主机通过，不能在 Docker 内按相同条件运行。

当前 Jetson 已更新上述代码，仍运行 Insight9 的 `jetson-nx` 配置；未自动切换为 EgoHalo。手机页、设置页、API 与 ROS 图谱已验证，Qt 已构建。EgoHalo 的实际三设备定位误差仍需接回设备后录制完整数据测量。提交和推送代码不代表已为其他设备安装新镜像或切换 profile。
