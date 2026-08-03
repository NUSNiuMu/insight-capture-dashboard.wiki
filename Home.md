# Insight Capture Dashboard — 文档中心

实时多相机监控仪表盘：多路相机图像 + 全局建图/重定位轨迹 3D 显示。运行在 Jetson 上，Docker 部署。

## 变更日志

按月分页，每条记录包含：做了什么、为什么、怎么验证的。

- [Changelog 2026-08](Changelog-2026-08)
- [Changelog 2026-07](Changelog-2026-07)

## 专题文档

（随功能演进逐步补充）

- [产品需求文档（PRD）](产品需求文档-PRD) — 全模块功能与需求总览
- [使用手册](使用手册) — 日常使用/采集流程/故障排查，镜像自仓库 `docs/USAGE.md`
- [CLAUDE.md 工作须知](CLAUDE-md工作须知) — 其他设备用 Claude Code 开发时下载到项目根目录
- [部署与发布手册](部署与发布手册) — 开发者打包 / 使用者升级 / 全新设备部署，含使用者路径的 JetPack/docker/nvidia-container-runtime 前置条件核对命令，镜像自仓库 `docs/DEPLOYMENT.md`
- [Insight9 建图回环检测](Insight9-建图回环检测) — 历史地标 PnP、三帧共识、`map -> odom` EKF 平滑与当前边界
- [Insight3 自适应重定位](Insight3-自适应重定位) — 大漂移立即跳回、小漂移 EKF 平滑及可调阈值

## 设备与部署对照

> 2026-07-13 起：不再是"一个设备一个 git 分支"——`main` 是唯一代码分支，三台设备的
> 差异收敛到 `config/devices/<name>/` 下的 config profile，用 `scripts/select_device.sh
> <name>` 切换。`deploy/lite`、`deploy/lite-779` 已经不是分支名，只是 profile 名（历史
> 上曾经是分支，实际审计发现两边代码早已被 main 反向吸收，没有丢东西）。

| 设备 profile | 部署机器 | 相机机群 | 图像流 | 是否打正式发布镜像 |
|---|---|---|---|---|
| `jetson-nx` | Orin NX | insight3_a / insight3_b（红外）+ insight9_a | `infra1` | 是——COLMAP 镜像内编译、WebRTC 硬件显示、断电录制恢复 |
| `lite-779` | 779（Jetson，开发机） | insight7_a / insight7_b / insight9_a（彩色） | `color_compressed` | 否，仅开发机本地 config |
| `lite` | 另一台开发机 | insight3_a / insight3_b（红外） | `infra1` | 否，仅开发机本地 config |

三个 profile 只应该在 `config/devices/<name>/{cameras.json,post_processing.json}`
不同；代码只有一份（`main`），不再需要跨分支 cherry-pick。
