# x86 ArUco 最小数采

2026-09-08，功能分支 `feat/x86-aruco-capture`，功能提交 `ac5091b`、部署提交 `0da48c5`；尚未合并 main。

面向个人采集的独立单页：Insight9 自身 VIO + RGB 观察夹爪 cube，直接生成统一参考系下的左右 TCP。沿用现有 cube 几何和 TCP 外参，允许单面标记，完全不需要 SuperPoint/SuperGlue 或夹爪 VIO。

保留采集、回看、手动划分片段/填写任务文本、质量评估和 LeRobot v3 导出。普通 RGB 配置列表可由两路扩到四路；串口暂定逐行 JSON 与线性开合度标定，实际设备协议待定。未连接编码器时宽度无效，不使用常数伪造训练数据。

## 启动

在目标 Ubuntu 主机获取该分支后执行：

```bash
docker compose -f deploy/aruco/compose.yml up --build -d
```

浏览器访问 `http://localhost:8770`。唯一配置入口为 `config/devices/x86-aruco/capture.json`。不切换原 Dashboard 的 live profile。

[完整部署、配置和数据语义说明](https://github.com/NUSNiuMu/insight-capture-dashboard/blob/0da48c5/docs/X86_ARUCO_CAPTURE.md)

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
- 已部署到 `muniu`（Ubuntu 22.04、x86_64），源码位于 `~/workspaces/insight-capture-dashboard-x86-aruco`。主机没有 Compose/Buildx，使用文档中的 Docker 直接构建和运行方式；容器名 `insight-aruco-capture`，端口 8770，自动重启策略 `unless-stopped`。
- x86 镜像约 553 MB；在目标主机完成合成 ROS + 伪终端串口全流程，导出 70 帧、1 个片段，完整有效帧占比 98.8%。局域网 Chromium 页面 HTTP 200，无脚本错误；服务无重启。
- 正式服务检查时尚未收到相机、VIO 数据，内参/外参尚未就绪；普通 RGB 和编码器规格仍待确定。以上是合成链路和页面验证，尚未验证真实设备采集或物理定位精度。临时验证容器已清理。
