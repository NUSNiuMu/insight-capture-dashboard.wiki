# Changelog 2026-10

新条目加在顶部。每条包含“做了什么、为什么、如何验证”。

---

## 2026-10-10 · EgoHalo Native 接入与单配置低延迟预览

**提交**：[`b97431b`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/b97431b)、[`90e1e82`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/90e1e82)（`feat/egohalo-native`）。

- 新增 Insight3 A/B + EgoHalo 配置、原始 H.264 四路转发/录制/回放、标定去畸变建图输入；视频占约三分之二，轨迹约三分之一。
- 关闭重复测试服务，保留一套 domain 20 运行配置；减少 CDR 拷贝、调度竞争、解码缓冲占用和错误的参考帧缺失恢复。
- 95 项回归通过；实际六路录制、Qt 回放完成。六路在线短测 Ego 约 29–30 FPS，主机接收至显示入口 P95 82–87 ms，不是光学端到端延迟。
- 日常目录和 Native 二进制已更新；Ego USB 在 15:59:56 断开，重连后的最终六路复核仍待进行。运动统一定位与长期录制验收未完成。详见 [EgoHalo 专题](EgoHalo-Native-Qt)。

## 2026-10-10 · 数采背包硬件说明手册

**提交**：[`d6ac89c`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/d6ac89c)（`experiment/qt-native-dashboard`）。

- 新增 12 页硬件说明 PDF、HTML 源、五张安装手册实物图及本机核验记录，并在 README 与 Wiki 提供入口。
- 将电池 D-Tap / 12V 分路、三相机 USB CDC-NCM 网络拓扑与 Orin NX 8GB 本机盘点合并，补全安装、启停、存储、串口/CAN 和排查说明，避免把软件接口存在写成实际硬件已接入。
- 对两份旧文档上电顺序的差异按独立供电开关能力作区分；明确电池容量、线束针脚等仍未确认。
- 验证：12 页 A4、图片全部加载、内容无越界、中文可提取、页码完整，完成逐页目视检查。没有录制验收、没有改变服务或设备配置。
