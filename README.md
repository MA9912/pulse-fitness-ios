# PULSE 运动健身打卡 · iOS 版（未签名 IPA 云端构建）

把 `pulse-fitness` 的 iOS 原生外壳（Swift + WKWebView）在 GitHub Actions 的 macOS runner 上编译成未签名 IPA，并自动发布到 Releases，供免费 Apple ID 自签安装到 iPhone。

- 产物：`Pulse-unsigned.ipa`（Bundle ID `com.ma9912.pulse`，最低 iOS 15，仅 iPhone 竖屏）
- 构建：`swiftc` 直接编译 arm64 可执行文件 + `actool` 编译图标与 Assets.car，打包成 `Payload/Pulse.app` → `Pulse-unsigned.ipa`
- 触发：push 到 main 或 Actions 页面手动 Run workflow，每次都会重建并更新 Release `v1.0.0-ios`
- 失败日志：写入 `ci-logs` 分支的 `logs/run-<id>.log`
- 签名安装：用爱思助手 / Sideloadly 选择 IPA → 用 Apple ID 自签 → 安装到 iPhone；装好去「设置 → 通用 → VPN与设备管理」信任证书，iOS 16+ 开启开发者模式

App 是 WKWebView 外壳，运行时连接电脑上 `start-lan.bat` 启动的 PULSE 服务（iPhone 与电脑连同一 Wi-Fi）。