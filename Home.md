# Insight Capture Dashboard — 文档中心

实时多相机监控仪表盘：多路相机图像 + 多路 VIO 轨迹 3D 显示 + AprilTag 板在线对齐标定。运行在 Jetson 上，Docker 部署。

## 变更日志

按月分页，每条记录包含：做了什么、为什么、怎么验证的。

- [Changelog 2026-07](Changelog-2026-07)

## 专题文档

（随功能演进逐步补充）

- [产品需求文档（PRD）](产品需求文档-PRD) — 全模块功能与需求总览
- [校准原理与参数](校准原理与参数)
- [CLAUDE.md 工作须知](CLAUDE-md工作须知) — 其他设备用 Claude Code 开发时下载到项目根目录
- 部署与运维手册 — 待写

## 分支与部署对照

| 分支 | 部署机器 | 相机机群 | 图像流 |
|---|---|---|---|
| `deploy/lite-779` | 779（Jetson） | insight7_a / insight7_b / insight9_a（彩色） | `color_compressed` |
| `deploy/lite` | 另一台部署机 | insight3_a / insight3_b（红外） | `infra1` |

两分支只应相差 `config/cameras.json` 与 `config/board_calibration.json`；代码修复需同时进两个分支。
