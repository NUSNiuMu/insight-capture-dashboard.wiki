# Insight3 自适应重定位

## 目标

Insight3 的重定位不再把所有修正都固定交给 EKF 缓慢收敛。通过三帧 PnP 共识
得到可靠的绝对位置后，根据新观测相对当前对外 `T_map_odom` 的差异选择：

- 正常小幅漂移：继续由 EKF 平滑拉回；
- 相机大幅漂移、飞走后重新找到地图：立即跳回正确全局位置。

大小修正分流不会降低描述子匹配、PnP-RANSAC 或三帧一致性要求；只有已经通过
原有几何和时间验证的观测才会进入该判断。

## 判断规则

默认阈值：

- 平移差异：`0.50 m`；
- 旋转差异：`25°`。

平移或旋转任一达到阈值即进入直跳模式。差异以当前实际发布的
`T_map_odom` 为参考，而不是上一次 PnP 观测或 EKF 尚未显示出来的内部目标，
因此判断对应用户此刻在 Dashboard 看到的位置偏差。

阈值可通过以下参数调整：

```text
--jump-translation-m 0.50
--jump-rotation-deg 25.0
```

这两个阈值与三帧共识的 `0.20 m / 12°` 不是同一概念：后者检查连续三次 PnP
结果是否彼此一致，前者在共识通过后检查“可靠新位置”和“当前显示位置”相差
多远。

## 三种更新模式

### `initialize`

本次地图会话第一次定位成功时，直接以观测初始化 `T_map_odom`，并从当前位置
开始全局轨迹。

### `ekf`

新观测小于 `0.50 m` 且 `25°` 时，作为误差状态 EKF 的绝对观测。EKF 更新
内部目标，对外校正继续按默认 1 秒时间常数随 100 Hz VIO 渐进收敛，因此没有
单帧跳变，旧 Path 段继续保留。

### `jump`

平移或旋转任一达到阈值时：

1. EKF 的内部目标和对外校正同时直接重置为新 `T_map_odom`；
2. EKF 协方差清零，从找回后的状态重新累计过程不确定度；
3. 下一帧全局 Pose 直接发布跳回后的正确位置；
4. 清空旧的可视 Path 段，只保留最新原始 VIO 样本并从新位置重新画轨迹，
   避免在飞走位置与找回位置之间绘制跨空间长线。

Insight3 A 和 Insight3 B 各自独立判断、计数和重置，任一路直跳不会清除另一
路相机轨迹。

## 状态诊断

`/insight_global/insight3_a/status` 和
`/insight_global/insight3_b/status` 增加：

- `correction_mode`：`none`、`initialize`、`ekf` 或 `jump`；
- `correction_translation_m`：新观测相对当前发布校正的平移差；
- `correction_rotation_deg`：对应旋转差；
- `hard_relocalizations`：本次地图会话累计直跳次数；
- `jump_translation_m`、`jump_rotation_deg`：当前生效阈值。

发生直跳时 localizer 同时记录 warning：

```text
insight3_a hard relocalization 1: 0.812 m / 4.20 deg
```

New map 或设备 VIO 时间戳复位会清空 EKF、共识、Path 和直跳计数。

## 验证边界

合成检查覆盖：

- `0.10 m / 5°` 进入 `ekf`，观测到达当帧对外校正不跳，后续逐步收敛；
- `0.80 m` 进入 `jump`，内部目标和对外校正立即等于新观测；
- 单独超过 `25°` 同样进入 `jump`；
- 直跳后协方差清零。

实机 localizer 已正常加载，两路状态均发布 `0.50 m / 25°` 生效阈值，图像、
地图和 SuperPoint 推理链路正常。现场相机尚未实际执行“大幅飞走、重新对准
地图并连续三帧定位”的动作，仍需用真实操作确认直跳时机和阈值是否符合使用
体验。
