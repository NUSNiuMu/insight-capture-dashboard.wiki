# Insight9 手机采集

手机与 Jetson 连接同一个 Wi-Fi，浏览器打开 `http://<Jetson 地址>:8765/mobile`。本次部署现场地址是 `http://192.168.19.222:8765/mobile`；地址以实际网络为准，无需安装 App。

页面显示三台相机的图像/VIO、剩余空间和备用存储提示。点击开始，等待“采集中”；点击停止，等待“保存完成”。手机锁屏、断网和关闭页面不停止采集，重新打开后可以继续控制手机启动的那条。桌面启动的录制由桌面停止。

只有一条采集链路，复用本机 Insight 录制器；不要求语音任务、建图或全局定位成功，不调用 Ego API。数据进入当前录制根目录的 `insight9_mobile/`。Ego 分布式配置明确拒绝此入口。

预览按需开启单台相机，复用 WebRTC/H.264，目标最高 15 fps；不做图片回退。浏览器不支持 H.264 或服务未就绪时明确报错。

## 2026-10-27 验证

- 11 项手机接口与并发/断线/隔离检查，以及 12 项已有存储、建图接口、标定录制检查通过。
- 手机尺寸浏览器实际启停，关闭页面后重连仍在采集，最终保存 5.818 秒、19 话题、10,749 消息的 MCAP；三路图像各 175 帧，图像和 IMU 深度检查通过。Insight3 A VIO 报告缺失 3 条（0.52%），该录制不能记作全部质量通过。
- 支持 H.264 的 Chromium 对三路预览均实际解码，约 6 秒分别 83/88/89 帧；320、390、768 像素页面无横向溢出、无 JS 异常。
- 现有任务测试有一处中文文案断言不一致，未修改任务接口。
- 用户随后调整硬件、头部相机脱离 USB，页面正确禁止新起录；按用户要求先完成部署，不再启动额外现场录制。未切换 Wi-Fi、热点、相机网络或 profile。

源码与详细边界：[手机采集说明](https://github.com/NUSNiuMu/insight-capture-dashboard/blob/feat/egohalo-native/docs/MOBILE_CAPTURE.md)。提交：[`a38e22a`](https://github.com/NUSNiuMu/insight-capture-dashboard/commit/a38e22a)。证据：`~/workspaces/insight_capture_tests/mobile_capture_20261027/`。
