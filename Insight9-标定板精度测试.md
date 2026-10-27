# Insight9 标定板精度测试

使用一块固定 ChArUco 板评估 Insight9 建图输出的相机轨迹，离线读取已有 rosbag2，不依赖 Ego。方法参考 TUM/UZH 的轨迹误差定义与 OpenCV ChArUco/IPPE；起始静止段只对齐一次 SE(3)，尺度固定为 1，后续统计位置/角度误差和 1 s RPE。采集时段和检测质量门限是项目规程，未默认设置所谓行业合格限值。

操作与方法依据：[完整中文规范](https://github.com/NUSNiuMu/insight-capture-dashboard/blob/feat/egohalo-native/docs/BOARD_ACCURACY_PROTOCOL.md)。提交：[`b5a5167`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/b5a5167)。

## 当前设备的外参

2026-10-27 直接订阅实时 `/tf_static`（RELIABLE / TRANSIENT_LOCAL），读到左目→右目和左目→RGB 的厂家外参。按建图代码相同的双目中心定义得到 `T_center_rgb`：平移 `[-0.057925, 0.020649, -1.171018] mm`，旋转角约 0.304891°；RGB CameraInfo.R 为单位矩阵。这是当时所接设备的参数，未硬编码到模板。

本机已导出 `outputs/board_accuracy_live_20261027/config.json` 与原始 `config_tf.json`。以前的短试录文件内未保存这些相机 TF，但实时设备确实有；不能把包中缺失当作设备缺外参。

## 使用顺序

1. 用 `python3 -m insight_capture.postprocess.quality.board_accuracy make-board` 生成 A3 PDF：7×5 方格、40 mm 方格、28 mm 标记、DICT_4X4_50。100% 打印并量取双轴尺寸，粘到平整刚性板上。
2. 用 `python3 -m tools.mapping_validation.capture_board_extrinsic` 从实时 TF 导出独立评估配置，记录原始变换、相机校正 R 与来源 SHA256。工具按当前 cameras.json 设置 ROS_DOMAIN_ID，不改在线配置。
3. 手机完成建图校准后再录制；固定板，按规范依次采起始静止、静态、板可见运动和离开后返回。默认至少 112 秒、独立重复 5 次，过程中不重置地图或移动板。
4. 对保存完成的包执行 `inspect`、`evaluate`。报告包含 Markdown、JSON、逐帧 CSV 和误差图；缺外参、时间戳回跳、内参变化、覆盖不足等明确拒绝或记为 INVALID，不换算法、不拟合尺度/时间来消除误差。

完整命令及参数见仓库规范。当前工具通过源码挂载在 Jetson 容器内可用，不需要重启采集服务。手机仍只负责校准和启停，没有新增手机端离线评估流程。

## 验证与边界

- 10 组真实 MCAP 读取链路的合成测试涵盖已知外参/运动、漂移、尺度误差、阈值通过/失败、缺外参、无板、时钟回跳、内参变化和时段截断；另检查四元数正负等价、无效 R 和平面歧义。15 mm/s 漂移的 1 s RPE 位置 RMSE 为 14.99 mm。
- 真实旧包读到 175 帧图像、173 条全局位姿，因未按规程拍板和时段不足，评估正确为 INVALID。A3 页尺寸与打印预览已检查。
- 证据：`~/workspaces/insight_capture_tests/board_accuracy_20261027/`。本轮未新起现场录制、重置地图或重启服务。
- 标定板参照与待测系统共用相机/内参，只覆盖板可见帧；不是独立动捕真值，也不能代表整屋地图点云、手部相机或 TCP 精度。目前没有现场精度数值，需按规程采集后评估。
