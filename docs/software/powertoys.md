# Microsoft PowerToys

[软件目录](README.md) · [首页](../../README.md)

微软开源效率工具集：窗口布局、快捷启动、批量重命名等。

- 分类：系统增强
- 平台：Windows
- 官网：<https://learn.microsoft.com/windows/powertoys/>
- 版本：v0.102.3290
- 状态：正常
- 最近成功检查（UTC）：2026-12-05T08:59:46+00:00
- 最近尝试（UTC）：2026-12-05T08:59:46+00:00
- 上游发布时间：2026-12-01T04:59:17Z

上游发布/下载页：<https://github.com/microsoft/PowerToys/releases/tag/v0.102.3290>

## 官方下载

按文件名核对系统、架构和安装类型，下载前核对上游签名或校验值。

- [GroupPolicyObjectFiles-0.102.3290.0.zip](https://github.com/microsoft/PowerToys/releases/download/v0.102.3290/GroupPolicyObjectFiles-0.102.3290.0.zip)
- [PowerToysSetup-0.102.3290.0-arm64.exe](https://github.com/microsoft/PowerToys/releases/download/v0.102.3290/PowerToysSetup-0.102.3290.0-arm64.exe)
- [PowerToysSetup-0.102.3290.0-x64.exe](https://github.com/microsoft/PowerToys/releases/download/v0.102.3290/PowerToysSetup-0.102.3290.0-x64.exe)
- [PowerToysUserSetup-0.102.3290.0-arm64.exe](https://github.com/microsoft/PowerToys/releases/download/v0.102.3290/PowerToysUserSetup-0.102.3290.0-arm64.exe)
- [PowerToysUserSetup-0.102.3290.0-x64.exe](https://github.com/microsoft/PowerToys/releases/download/v0.102.3290/PowerToysUserSetup-0.102.3290.0-x64.exe)
- [symbols-arm64.zip](https://github.com/microsoft/PowerToys/releases/download/v0.102.3290/symbols-arm64.zip)
- [symbols-x64.zip](https://github.com/microsoft/PowerToys/releases/download/v0.102.3290/symbols-x64.zip)

## 上游更新说明（原文）

以下为上游原文的纯文本展示；官网来源可能提供完整历史日志，不仅当前版本。

```text
This patch improves upgrade reliability, fixes Mouse Without Borders IP mapping and clipboard file handling, and makes generated diagnostic reports safer to share. See the [v0.102.2933.0 release notes](https://github.com/microsoft/PowerToys/releases/tag/v0.102.2933.0) for the full list of changes in PowerToys v0.102.

## Installer Hashes

| Description | Filename | SHA256 |
| --- | --- | --- |
| Per user - x64 | [PowerToysUserSetup-0.102.3290.0-x64.exe](https://github.com/microsoft/PowerToys/releases/download/v0.102.3290/PowerToysUserSetup-0.102.3290.0-x64.exe) | `5B65A6711D21B3AD6B44D84FE7944E1B9CD605D95F4C1533049465D31431884F` |
| Per user - ARM64 | [PowerToysUserSetup-0.102.3290.0-arm64.exe](https://github.com/microsoft/PowerToys/releases/download/v0.102.3290/PowerToysUserSetup-0.102.3290.0-arm64.exe) | `BA50050D5B34BA86E5902DEBB76B7E536DE8703D76656036AF813A3ED859DDCF` |
| Machine wide - x64 | [PowerToysSetup-0.102.3290.0-x64.exe](https://github.com/microsoft/PowerToys/releases/download/v0.102.3290/PowerToysSetup-0.102.3290.0-x64.exe) | `7EC1E8A10B32F663CB665EEE0ECACEBEFAD06E45EC332AD77846E67DD298AC28` |
| Machine wide - ARM64 | [PowerToysSetup-0.102.3290.0-arm64.exe](https://github.com/microsoft/PowerToys/releases/download/v0.102.3290/PowerToysSetup-0.102.3290.0-arm64.exe) | `540DACDDC4C3CA21244798F3B8EFB3D12B00F52520FC6F178EAFCED48D92E3CE` |

## Highlights

### Advanced Paste

- Shows an AI compliance notice when Paste with AI is enabled, in [#52055](https://github.com/microsoft/PowerToys/pull/52055)

### Installer

- Fixes an upgrade issue that could leave a mix of old and new files, while keeping the installer size savings from Smart Cabbing, in [#52038](https://github.com/microsoft/PowerToys/pull/52038).

### Mouse Without Borders

- Applies administrator-configured IP mappings even when there are no user-defined mappings, in [#51127](https://github.com/microsoft/PowerToys/pull/51127). Thanks, [@rarepops](https://github.com/rarepops)!
- Rejects network paths in clipboard and drag-and-drop file handoffs while retaining support for local files, in [#48904](https://github.com/microsoft/PowerToys/pull/48904).

### Diagnostics

- Masks sensitive settings and identifiers in generated diagnostic reports without changing the original files, in [#52242](https://github.com/microsoft/PowerToys/pull/52242).

```
