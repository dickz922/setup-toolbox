# Microsoft PowerToys

[软件目录](README.md) · [首页](../../README.md)

微软开源效率工具集：窗口布局、快捷启动、批量重命名等。

- 分类：系统增强
- 平台：Windows
- 官网：<https://learn.microsoft.com/windows/powertoys/>
- 版本：v0.103.3622
- 状态：正常
- 最近成功检查（UTC）：2027-01-01T08:11:08+00:00
- 最近尝试（UTC）：2027-01-01T08:11:08+00:00
- 上游发布时间：2026-12-29T08:26:51Z

上游发布/下载页：<https://github.com/microsoft/PowerToys/releases/tag/v0.103.3622>

## 官方下载

按文件名核对系统、架构和安装类型，下载前核对上游签名或校验值。

- [GroupPolicyObjectFiles-0.103.3622.0.zip](https://github.com/microsoft/PowerToys/releases/download/v0.103.3622/GroupPolicyObjectFiles-0.103.3622.0.zip)
- [PowerToysSetup-0.103.3622.0-arm64.exe](https://github.com/microsoft/PowerToys/releases/download/v0.103.3622/PowerToysSetup-0.103.3622.0-arm64.exe)
- [PowerToysSetup-0.103.3622.0-x64.exe](https://github.com/microsoft/PowerToys/releases/download/v0.103.3622/PowerToysSetup-0.103.3622.0-x64.exe)
- [PowerToysUserSetup-0.103.3622.0-arm64.exe](https://github.com/microsoft/PowerToys/releases/download/v0.103.3622/PowerToysUserSetup-0.103.3622.0-arm64.exe)
- [PowerToysUserSetup-0.103.3622.0-x64.exe](https://github.com/microsoft/PowerToys/releases/download/v0.103.3622/PowerToysUserSetup-0.103.3622.0-x64.exe)
- [symbols-arm64.zip](https://github.com/microsoft/PowerToys/releases/download/v0.103.3622/symbols-arm64.zip)
- [symbols-x64.zip](https://github.com/microsoft/PowerToys/releases/download/v0.103.3622/symbols-x64.zip)

## 上游更新说明（原文）

以下为上游原文的纯文本展示；官网来源可能提供完整历史日志，不仅当前版本。

```text
This hotfix release resolves Mouse Without Borders crashes, localized service-account detection, and NTFS junction IPC failures, and disables PowerDisplay refresh-rate control by default. See the [v0.103.3551 release notes](https://github.com/microsoft/PowerToys/releases/tag/v0.103.3551) for the full list of changes in PowerToys v0.103.

## Installer Hashes

| Description | Filename | sha256 hash |
| --- | --- | --- |
| Per user - x64 | [PowerToysUserSetup-0.103.3622.0-x64.exe][ptUserX64] | `F401C5FBE76AD0CAE0245748773B60F38C0018B258909E068B7BAE5064AFE3D8` |
| Per user - ARM64 | [PowerToysUserSetup-0.103.3622.0-arm64.exe][ptUserArm64] | `88F250CCC2780E9AD062AD4D1BC37F8EC08D1E550DF14F40F0A4FD58102B8EBD` |
| Machine wide - x64 | [PowerToysSetup-0.103.3622.0-x64.exe][ptMachineX64] | `85FD478A7BFE3AA88106881A099EB59895242035DCBA013C0167475CF556B8F7` |
| Machine wide - ARM64 | [PowerToysSetup-0.103.3622.0-arm64.exe][ptMachineArm64] | `0D55902A84F15BBC375022B8DE6170E762B85744FD3B71D2C2F8493B8B86B5FC` |

## Highlights

### Mouse Without Borders

- Fixes unhandled `COMException` and `UnauthorizedAccessException` crashes in `InputInjector` during startup and mouse movement by falling back to `SendInput`, preventing repeated TCP disconnect/reconnect loops, in [#51392](https://github.com/microsoft/PowerToys/pull/51392). Thanks, [@wandugu](https://github.com/wandugu)!
- Resolves canonical target paths during named-pipe peer verification so Mouse Without Borders clipboard sharing and Settings IPC continue working when PowerToys or user profile directories reside under NTFS junctions or symlinks, in [#53114](https://github.com/microsoft/PowerToys/pull/53114).
- Identifies the LocalSystem account using its well-known SID instead of the localized English `"system"` string, fixing service-mode launch and user resolution on non-English Windows installations, in [#53164](https://github.com/microsoft/PowerToys/pull/53164).

### PowerDisplay

- Disables refresh-rate control by default for newly discovered monitors and existing configurations without an explicit preference, while preserving explicit user opt-ins, in [#53035](https://github.com/microsoft/PowerToys/pull/53035).

### Development

- Hardens Mouse Without Borders Windows 11 Sandbox CI setup timeouts and idle-stub cleanup, in [#53206](https://github.com/microsoft/PowerToys/pull/53206).

[ptUserX64]: https://github.com/microsoft/PowerToys/releases/download/v0.103.3622/PowerToysUserSetup-0.103.3622.0-x64.exe
[ptUserArm64]: https://github.com/microsoft/PowerToys/releases/download/v0.103.3622/PowerToysUserSetup-0.103.3622.0-arm64.exe
[ptMachineX64]: https://github.com/microsoft/PowerToys/releases/download/v0.103.3622/PowerToysSetup-0.103.3622.0-x64.exe
[ptMachineArm64]: https://github.com/microsoft/PowerToys/releases/download/v0.103.3622/PowerToysSetup-0.103.3622.0-arm64.exe
```
