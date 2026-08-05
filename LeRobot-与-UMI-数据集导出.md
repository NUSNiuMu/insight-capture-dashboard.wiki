# LeRobot 与 UMI 数据集导出

> 当前基线：2026-08-05。入口为 Dashboard `/umi-dataset`；标准归档格式为
> LeRobot v3（HiFi-UMI profile），UMI Zarr 仅用于旧训练栈兼容。

## 工作流

1. 在 Bags 或数据集页面选择已经停止录制、完成合并的 rosbag。
2. 选择 LeRobot 或 Legacy UMI、任务名、episode 模式和图像模式。
3. 导出器把图像、TCP pose 和夹爪宽度统一对齐到 20 Hz。
4. 查看任务日志，并抽查视频、Parquet/Zarr 元数据、episode 边界与有效性掩码。

每个源 rosbag 生成一个独立目录：

```text
outputs/lerobot_datasets/<bag>_lerobot/
outputs/umi_datasets/<bag>_umi/
```

导出器不会把多条选中 bag 静默拼成同一数据集。

## LeRobot v3 数据布局

标准状态固定为 20 维：

```text
[right_10d, left_10d]
right_10d / left_10d = xyz + rot6d + width
```

- 位置和夹爪宽度单位为米。
- 手别由相机配置中的 `teleop_role` 决定，不依赖设备名称后缀。
- TCP 坐标系由 `tcp_frame_id` 明确指定，左右手使用相同右手坐标系，不镜像左手。
- 单臂录制仍保留固定 20 维布局；缺失的一臂写零，并用有效性掩码表示缺失。
- action 是下一时刻绝对状态。π0.5 等模型所需的相对动作和输入字段映射由训练
  adapter 处理，不在归档文件中固化。

TCP 定义和 Jetson NX 外参见主仓库 `docs/UMI_TCP_FRAMES.md`。

## Episode 与图像

- `Auto-split` 在约 1 秒停顿处切分 episode。
- `One rosbag` 保持一条 bag 对应一个 episode。
- 网页当前默认 `224×224`：先取水平居中、底部对齐的最大正方形操作区，再等比
  缩放，避免 portrait 画面被拉伸。
- `384×384` 使用同样裁剪规则；`Original` 显式保留各路原始分辨率。

修改默认图像模式前应确认训练 adapter、存储预算和模型输入要求，不能只因为
“分辨率更高”就改变标准归档。

## 质量与删除边界

只有导出器明确判定为质量不合格的 bag 才会自动删除。页面在导出区
提前警告该规则，当前不会对每个被拒绝的 bag 再弹一次确认。以下失败必须保留源 bag：

- camera/profile 配置错误；
- TCP 或夹爪宽度标定缺失；
- pose/topic 缺失等现场系统问题；
- 导出器崩溃、磁盘或编码错误。

这是为了避免把可修复的环境问题误判成坏数据。删除是永久操作；批量清理前先在
Bags 页核对目录和体积。

## 采集前检查与当前限制

- 两路手持相机的 `teleop_role`、`tcp_frame_id`、全局 pose 和 gripper width
  必须与物理设备一致。
- Jetson NX 已配置 camera center 到左右 TCP 的静态平移；其他 profile 不能复用
  其机械尺寸，必须现场标定。
- 当前 `insight3_b` 尚缺可靠夹爪宽度标定，因此双臂 LeRobot 导出会安全失败。
  完成标定并人工复核开合曲线与 overlay 前，不应绕过该检查。
- 导出成功不等于数据可训练；仍需抽查时序、episode 切分、图像方向、TCP 轴、
  夹爪宽度范围和缺失臂掩码。
