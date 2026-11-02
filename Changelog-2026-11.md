# Changelog 2026-11

## 2026-11-02 · 未引用代码清理（待审查，未部署）

**提交**：[`2031cb8`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/2031cb8)，审查分支 `codex/cleanup-unused-code-20261102`。

- **做了什么**：复查源码、测试、工具与入口后，删除旧 Python 三角化及返回类型、旧多视角输入与参考选择器、无调用的夹爪宽度统计、旧录制话题分组和 `bagplay_topic` 转发，共7个定义；清理12个无调用或随删除失效的导入/转发名称，修正一条将腕部主定位特征提取称作地图回退的旧注释。9个文件净减少202行，没有引入替代路径。
- **保留依据**：`StereoCalibration` 仍供稠密几何验证使用；`normalize_transcript` 仍被测试从语音入口导入；历史包读取、现有采集功能与明确保留的手动 PyTorch 对照实现不按无生产调用盲删。旧 `api.bagplay_topic` 和 `voice.service.LOCAL_COMMAND_ALIASES` 导入面移除，真实实现路径保留，供审查时核对外部私有脚本使用情况。
- **验证**：清理前后同一组87项录制、校准、映射重置、语音、存储、导出测试均通过；实际几何、姿态插值、双目中心、共享最新帧队列及四套配置检查通过。对照基线AST，其余536个顶层函数/类实现保持一致；差异格式检查通过。未修改测试源码或依赖。
- **状态**：仅审查分支已提交推送，未合并 `feat/egohalo-native`，现场仍为 `5ddeaf1`；没有部署、重启服务或操作录制数据。
- **审查材料**：`/home/nvidia/workspaces/insight_capture_tests/unused_cleanup_20261102/删除清单_待审查.txt`、`清理差异.patch`、`review_manifest.json`、前后测试日志与定义对比。
