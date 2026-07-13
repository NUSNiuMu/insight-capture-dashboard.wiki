# Insight Capture Dashboard — 文档中心

实时多相机监控仪表盘：多路相机图像 + 多路 VIO 轨迹 3D 显示 + AprilTag 板在线对齐标定。运行在 Jetson 上，Docker 部署。

## 变更日志

按月分页，每条记录包含：做了什么、为什么、怎么验证的。

- [Changelog 2026-07](Changelog-2026-07)

## 专题文档

（随功能演进逐步补充）

- [产品需求文档（PRD）](产品需求文档-PRD) — 全模块功能与需求总览
- [使用手册](使用手册) — 日常使用/采集流程/故障排查，镜像自仓库 `docs/USAGE.md`
- [校准原理与参数](校准原理与参数)
- [CLAUDE.md 工作须知](CLAUDE-md工作须知) — 其他设备用 Claude Code 开发时下载到项目根目录
- 部署与发布手册 — 见仓库 [docs/DEPLOYMENT.md](https://github.com/NUSNiuMu/insight-capture-dashboard/blob/deploy/jetson-nx/docs/DEPLOYMENT.md)（开发者打包 / 使用者升级 / 全新设备部署，含使用者路径的 JetPack/docker/nvidia-container-runtime 前置条件核对命令；随代码走，不放 wiki 避免脱节）

## 分支与部署对照

| 分支 | 部署机器 | 相机机群 | 图像流 | 专属能力 |
|---|---|---|---|---|
| `deploy/jetson-nx` | Orin NX | insight3_a / insight3_b（红外）+ insight9_a | `infra1` | COLMAP 镜像内编译、WebRTC 硬件显示、断电录制恢复 |
| `deploy/lite-779` | 779（Jetson） | insight7_a / insight7_b / insight9_a（彩色） | `color_compressed` | — |
| `deploy/lite` | 另一台部署机 | insight3_a / insight3_b（红外） | `infra1` | — |

三分支日常应只有 `config/cameras.json` 与 `config/board_calibration.json` 不同；
通用代码修复需同步到相关分支，`deploy/jetson-nx` 的专属能力不必反向合并。
