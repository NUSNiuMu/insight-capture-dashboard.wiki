# x86 ArUco 最小数采

2026-09-08，功能分支 `feat/x86-aruco-capture`，提交 `ac5091b`；尚未合并 main。

面向个人采集的独立单页：Insight9 自身 VIO + RGB 观察夹爪 cube，直接生成统一参考系下的左右 TCP。沿用现有 cube 几何和 TCP 外参，允许单面标记，完全不需要 SuperPoint/SuperGlue 或夹爪 VIO。

保留采集、回看、手动划分片段/填写任务文本、质量评估和 LeRobot v3 导出。普通 RGB 配置列表可由两路扩到四路；串口暂定逐行 JSON 与线性开合度标定，实际设备协议待定。未连接编码器时宽度无效，不使用常数伪造训练数据。

## 启动

在目标 Ubuntu 主机获取该分支后执行：

```bash
docker compose -f deploy/aruco/compose.yml up --build -d
```

浏览器访问 `http://localhost:8770`。唯一配置入口为 `config/devices/x86-aruco/capture.json`。不切换原 Dashboard 的 live profile。

[完整部署、配置和数据语义说明](https://github.com/NUSNiuMu/insight-capture-dashboard/blob/ac5091b/docs/X86_ARUCO_CAPTURE.md)

## 数据边界

- 每次录制以第一帧可同步 RGB 对应的 Insight9 IMU 位姿为参考，双臂共用；VIO 自身仍可能累计漂移。
- 图像时刻严格插值头部 VIO；单面多解使用重投影及时间先验选择，遮挡、跳变或缺少定位时标为无效。
- 附加 RGB 与串口使用主机接收时间最近邻同步，硬件到位后须实测延迟；不是硬件同步保证。
- 原始图像、VIO、TCP 和编码器数值保存在一个 SQLite 中。QC 分母包含缺失时段，图像和位姿不重复计数。
- 仅导出人工标注范围内全部必需维度有效的连续片段；下一帧绝对状态作为 action，不跨缺失帧或任务边界。

## 验证与部署状态

- 13 项针对性测试通过，包含移动头部补偿、单面定位、缺帧、重复采样、停录排空、色彩和磁盘失败。
- 合成 ROS + 伪终端串口完成录制、标注、QC、导出和正常停机；Chromium 实际操作流程通过，无页面脚本错误。
- 官方 LeRobot 0.4.4 逐帧读取两片段、三视频测试数据通过；最终镜像生成的 66 帧、两片段数据也完成跨片段读取。
- 最终精简镜像 ARM64 构建约 507 MB，CycloneDDS 端到端合成测试整体有效率 96.3%；这不是物理定位精度或现场采集性能结论。
- 用户指定部署目标为 `muniu`，当前会话机器为 `nvidia-desktop`。尚缺 muniu 的连接地址，未完成 x86 实机部署，也未验证真实普通 RGB/编码器。临时验证容器已清理。
