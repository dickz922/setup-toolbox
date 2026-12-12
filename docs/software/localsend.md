# LocalSend

[软件目录](README.md) · [首页](../../README.md)

跨平台局域网文件传输工具；移动平台可能需通过官方应用商店安装。

- 分类：文件传输
- 平台：Windows / macOS / Linux / Android / iOS
- 官网：<https://localsend.org/>
- 版本：v1.19.1
- 状态：正常
- 最近成功检查（UTC）：2026-12-12T15:34:28+00:00
- 最近尝试（UTC）：2026-12-12T15:34:28+00:00
- 上游发布时间：2026-12-12T13:22:09Z

上游发布/下载页：<https://github.com/localsend/localsend/releases/tag/v1.19.1>

## 官方下载

按文件名核对系统、架构和安装类型，下载前核对上游签名或校验值。

- [LocalSend-1.19.1-android-arm32v7.apk](https://github.com/localsend/localsend/releases/download/v1.19.1/LocalSend-1.19.1-android-arm32v7.apk)
- [LocalSend-1.19.1-android-arm64v8.apk](https://github.com/localsend/localsend/releases/download/v1.19.1/LocalSend-1.19.1-android-arm64v8.apk)
- [LocalSend-1.19.1-android-google-play.apk](https://github.com/localsend/localsend/releases/download/v1.19.1/LocalSend-1.19.1-android-google-play.apk)
- [LocalSend-1.19.1-android-x64.apk](https://github.com/localsend/localsend/releases/download/v1.19.1/LocalSend-1.19.1-android-x64.apk)
- [LocalSend-1.19.1-linux-arm-64.deb](https://github.com/localsend/localsend/releases/download/v1.19.1/LocalSend-1.19.1-linux-arm-64.deb)
- [LocalSend-1.19.1-linux-arm-64.tar.gz](https://github.com/localsend/localsend/releases/download/v1.19.1/LocalSend-1.19.1-linux-arm-64.tar.gz)
- [LocalSend-1.19.1-linux-x86-64.AppImage](https://github.com/localsend/localsend/releases/download/v1.19.1/LocalSend-1.19.1-linux-x86-64.AppImage)
- [LocalSend-1.19.1-linux-x86-64.AppImage.zsync](https://github.com/localsend/localsend/releases/download/v1.19.1/LocalSend-1.19.1-linux-x86-64.AppImage.zsync)
- [LocalSend-1.19.1-linux-x86-64.deb](https://github.com/localsend/localsend/releases/download/v1.19.1/LocalSend-1.19.1-linux-x86-64.deb)
- [LocalSend-1.19.1-linux-x86-64.rpm](https://github.com/localsend/localsend/releases/download/v1.19.1/LocalSend-1.19.1-linux-x86-64.rpm)
- [LocalSend-1.19.1-linux-x86-64.tar.gz](https://github.com/localsend/localsend/releases/download/v1.19.1/LocalSend-1.19.1-linux-x86-64.tar.gz)
- [LocalSend-1.19.1-windows-arm-64.zip](https://github.com/localsend/localsend/releases/download/v1.19.1/LocalSend-1.19.1-windows-arm-64.zip)
- [LocalSend-1.19.1-windows-x86-64.exe](https://github.com/localsend/localsend/releases/download/v1.19.1/LocalSend-1.19.1-windows-x86-64.exe)
- [LocalSend-1.19.1-windows-x86-64.zip](https://github.com/localsend/localsend/releases/download/v1.19.1/LocalSend-1.19.1-windows-x86-64.zip)
- [LocalSend-1.19.1.dmg](https://github.com/localsend/localsend/releases/download/v1.19.1/LocalSend-1.19.1.dmg)
- [LocalSend-CLI-1.19.1-linux-arm-64-musl.tar.gz](https://github.com/localsend/localsend/releases/download/v1.19.1/LocalSend-CLI-1.19.1-linux-arm-64-musl.tar.gz)
- [LocalSend-CLI-1.19.1-linux-arm-64.tar.gz](https://github.com/localsend/localsend/releases/download/v1.19.1/LocalSend-CLI-1.19.1-linux-arm-64.tar.gz)
- [LocalSend-CLI-1.19.1-linux-x86-64-musl.tar.gz](https://github.com/localsend/localsend/releases/download/v1.19.1/LocalSend-CLI-1.19.1-linux-x86-64-musl.tar.gz)
- [LocalSend-CLI-1.19.1-linux-x86-64.tar.gz](https://github.com/localsend/localsend/releases/download/v1.19.1/LocalSend-CLI-1.19.1-linux-x86-64.tar.gz)
- [LocalSend-CLI-1.19.1-macos-arm-64.tar.gz](https://github.com/localsend/localsend/releases/download/v1.19.1/LocalSend-CLI-1.19.1-macos-arm-64.tar.gz)
- [LocalSend-CLI-1.19.1-macos-x86-64.tar.gz](https://github.com/localsend/localsend/releases/download/v1.19.1/LocalSend-CLI-1.19.1-macos-x86-64.tar.gz)
- [LocalSend-CLI-1.19.1-windows-arm-64.exe](https://github.com/localsend/localsend/releases/download/v1.19.1/LocalSend-CLI-1.19.1-windows-arm-64.exe)
- [LocalSend-CLI-1.19.1-windows-x86-64.exe](https://github.com/localsend/localsend/releases/download/v1.19.1/LocalSend-CLI-1.19.1-windows-x86-64.exe)

## 上游更新说明（原文）

以下为上游原文的纯文本展示；官网来源可能提供完整历史日志，不仅当前版本。

```text
Contains crucial bug fixes and QoL changes for Android TV.

- feat: show a banner in the receive tab instead of a popup for what's new after an update (@Tienisto)
- feat(android): draw a focus ring around the focused control on TV (@Tienisto)
- security: verify the saved fingerprint when sending to a favorite device (@Tienisto)
- security: limit the size of JSON request bodies to prevent memory exhaustion (@Tienisto)
- perf: stop the rotating logo animation when idle, covered or in background (@juanjomurillo12)
- fix: show loading indicator while importing a large file selection from "Send to" or launch arguments (@zhangkom)
- fix: keep multicast discovery working on old kernels without `SO_REUSEPORT` (@k6G52m4Dz75W)
- fix: remove dead Ko-fi donate button (@Bittu-the-coder)
- fix(cli): remove the file of an upload that did not complete (@imeerkhurram)
- fix(android): navigation fixes for TV (@Tienisto)
- fix(linux): drag and drop from Dolphin and other portal-based file managers adds no files (@mehmetbahadirgungor)

[Full Changelog](https://github.com/localsend/localsend/blob/main/app/assets/CHANGELOG.md)

Windows binaries are signed according to the [Code signing policy](https://github.com/localsend/localsend/blob/main/CODE_SIGNING.md).
```
