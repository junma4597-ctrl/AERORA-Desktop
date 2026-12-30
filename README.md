# AERORA 飞行模拟器 1.0.0

Windows x64 桌面端。画面由本机显卡渲染，账号和机型授权需要联网。

桌面端内置「风洞信使 / aero pilot」入口，可在同一窗口切换固定翼 / 旋翼风洞；风洞通道采用设备绑定动态加密票据（RSA-OAEP + AES-256-CBC + HMAC-SHA256，30 秒轮换，服务端逐请求校验）。

[下载 Windows 64 位安装包](https://github.com/junma4597-ctrl/AERORA-Desktop/releases/download/v1.0.0/AERORA-Setup-1.0.0.exe) · [版本说明与校验文件](https://github.com/junma4597-ctrl/AERORA-Desktop/releases/tag/v1.0.0)

## 安装与启动

1. 下载 AERORA-Setup-1.0.0.exe 并运行。安装程序会检查更新，默认创建桌面快捷方式。安装完成后，客户端启动时及每 6 小时自动检查新版本，发现新版会弹窗提示并可下载最新安装包。
2. 打开 AERORA，等待进入飞行大厅。登录 Cosmos Echo 账号后开始试飞。
3. 按 F11 切换全屏。

需要 Microsoft Edge WebView2 运行时。可用 PowerShell 命令 `Get-FileHash .\AERORA-Setup-1.0.0.exe -Algorithm SHA256` 核对 SHA256SUMS.txt。

本次发布仅包含 Windows 安装包和校验文件。已验证大厅加载和授权续签，尚未使用真实普通账号逐一试飞所有机型。
