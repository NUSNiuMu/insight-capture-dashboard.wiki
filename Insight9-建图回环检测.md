# Insight9 建图回环检测

## 目标与边界

Insight9 的设备 VIO 继续作为低延迟、连续的 `insight9_odom` 运动来源；稀疏
mapper 在其上维护 `T_map_odom`。当相机返回较早访问区域时，历史三维地标提供
绝对约束，mapper 更新 `T_map_odom`，把 Insight9 的全局 Pose 拉回稳定地图。

当前实现解决“Insight3 能在地图中重定位，但 Insight9 自己漂移后不会回来”的
问题。它是历史地标 PnP 回环前端和连续全局校正层，尚不是完整的 SE(3) 位姿图
优化：已经写入地图的历史关键帧和地标不会被全局重优化。如果闭环前地图已经
产生明显内部形变，后续仍需增加关键帧图、回环边和后台图优化。

## 坐标关系

```text
insight9_map
  └─ T_map_odom（回环 PnP + EKF）
       └─ insight9_odom（设备原始 VIO，不写回）
            └─ Insight9 左目 / 双目中心
```

- 左目负责 SuperPoint 特征、PnP 和双目三角化。
- Dashboard Pose、Path 和 TF 的物理锚点是 Insight9 双目中心。
- `T_map_odom` 初始为单位阵，因此首次回环也进入正常 EKF 更新，不会把任意
  坐标原点作为第一次观测直接跳过去。

## 回环检测流程

1. Insight9 按平移 5 cm 或旋转 3° 选取建图关键帧。
2. 每两个关键帧尝试一次回环。候选地图只包含至少 30 个关键帧以前首次建立的
   已确认地标，避免把连续局部跟踪误判成闭环；历史地标再次被观察后仍可继续
   用于连续三帧确认。
3. 复用该关键帧左右目匹配时已经提取的左目 SuperPoint 描述子，不额外执行
   一轮 GPU 特征提取。
4. 当前描述子与历史三维地标描述子做余弦相似度匹配，要求双向最近邻、0.78
   ratio test 和至少 0.70 相似度；历史地图少于 80 个特征时不检测。
5. 至少 20 对 2D–3D 匹配后执行 PnP-RANSAC，并要求：
   - 至少 15 个内点；
   - 内点率至少 55%；
   - 中位重投影误差不超过 2.5 px；
   - 内点至少覆盖 4x4 图像网格中的 5 格。
6. 候选 `T_map_odom` 必须连续三次一致，相邻候选差异不得超过 0.20 m / 10°，
   才作为一次接受的回环观测。

错误回环比漏检更危险，因此默认阈值偏保守。状态消息会发布描述子匹配数、PnP
内点、拒绝原因、确认进度和累计接受次数，便于用真实数据调参。

## 轨迹如何修正

这里不使用未来帧，也不是离线前后向平滑；全部是因果更新：

1. 三帧共识产生当前时刻的绝对 `T_map_odom` 观测。
2. 误差状态 EKF 更新内部目标。默认过程噪声为 `0.02 m/√s`、`0.5°/√s`，
   观测噪声为 `0.08 m`、`2.5°`。
3. 对外发布的校正不会在观测到达当帧直接替换，而是随后续 VIO 帧按 0.75 秒
   时间常数逐步逼近 EKF 目标，因此实时模型和 Pose 没有单帧跳变。
4. 最近 200 个 Path 点保存的是原始 VIO 位姿。Path 以 5 Hz 发布时，会用当前
   平滑后的 `T_map_odom` 重新变换整个可视窗口，因此已显示的最近轨迹会整体、
   渐进地移动到新坐标，不是只有回环后的未来点才修正。
5. 新地图点使用 EKF 的未做显示延迟的滤波目标写入，以免在 0.75 秒视觉收敛
   期间把同一静态点写进一串不同体素。这个差异只影响地图几何写入；Dashboard
   仍使用平滑输出。

因此它和 Insight3 的 EKF 思路相同，都是连续的 `map -> odom` 校正；区别是
Insight9 同时拥有地图写入职责，并会用 EKF 目标约束新地标。

## 状态与验收

`/insight9_sparse_map/status` 的主要回环字段：

- `loop_checked`：当前关键帧是否执行了回环检查；
- `loop_historical_features`：参与候选匹配的历史地标数；
- `loop_descriptor_matches`、`loop_inliers`、`loop_inlier_ratio`；
- `loop_rejection`：拒绝原因；
- `loop_confirmation_progress` / `loop_confirmation_required`；
- `loop_accepted`、`loop_closures`；
- `loop_ekf_innovation_translation_m` / `loop_ekf_innovation_rotation_deg`。

Dashboard 的 Mapping 状态栏显示累计 `loops`，确认过程中额外显示
`loop check x/3`。

代码完成了合成漂移 PnP、历史地标时间窗、三帧共识和 EKF 平滑检查；实机确认
TensorRT、ROS mapper、状态 API 与页面正常。正式验收仍需拿相机走小闭环和长
闭环，并补充重复纹理、无闭环序列，确认正确回环能降低首尾误差且不会接受错误
闭环。
