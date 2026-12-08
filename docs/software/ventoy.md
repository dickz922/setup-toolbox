# Ventoy

[软件目录](README.md) · [首页](../../README.md)

多镜像启动 U 盘工具。首次安装会涉及磁盘分区和格式化，操作前务必备份。

- 分类：装机与启动
- 平台：Windows / Linux
- 官网：<https://www.ventoy.net/>
- 版本：v1.1.19
- 状态：正常
- 最近成功检查（UTC）：2026-12-08T11:51:09+00:00
- 最近尝试（UTC）：2026-12-08T11:51:09+00:00
- 上游发布时间：2026-12-04T11:46:38Z

上游发布/下载页：<https://github.com/ventoy/Ventoy/releases/tag/v1.1.19>

## 官方下载

按文件名核对系统、架构和安装类型，下载前核对上游签名或校验值。

- [sha256.txt](https://github.com/ventoy/Ventoy/releases/download/v1.1.19/sha256.txt)
- [ventoy-1.1.19-linux.tar.gz](https://github.com/ventoy/Ventoy/releases/download/v1.1.19/ventoy-1.1.19-linux.tar.gz)
- [ventoy-1.1.19-livecd.iso](https://github.com/ventoy/Ventoy/releases/download/v1.1.19/ventoy-1.1.19-livecd.iso)
- [ventoy-1.1.19-windows.zip](https://github.com/ventoy/Ventoy/releases/download/v1.1.19/ventoy-1.1.19-windows.zip)

## 上游更新说明（原文）

以下为上游原文的纯文本展示；官网来源可能提供完整历史日志，不仅当前版本。

````text
**Changelog**
1. Fix the grub2 mode regression introduced in 1.1.18. (#3772 #3817)
2. Fix the storage probe issue for Ubuntu Server 2204/2404/2604 (#3810)
3. Fix the data sync issue in Ventoy2Disk.sh (#3806)
4. Add a cleanup service for VentoyPart udev rules files.
5. Fix the boot issue for nixos 2605+. (#3813)
6. Fix the boot issue for latest coreos. (#3797)
7. Fix the plugson check for conf replace setting. (#3793)





**SHA256**
```
7eaa775fc5ecaef75ee81b5f0e98c976560db8e1d4032190ea8d70144da1e4a9  ventoy-1.1.19-linux.tar.gz
3ef9d79c62c266f1eaadcd992b7c60fd77f2ec317e47a1fe1ad5359eb8685cc3  ventoy-1.1.19-livecd.iso
08c5b2ffabcb81da89eb24fc3607842cb58ada3ee67579f16682208aef685b00  ventoy-1.1.19-windows.zip
```


<br><br>
------------------------------------------------------------------------------------------------------------------------
Wana boot and install OS through network? Welcome to my new project iVentoy.

About iVentoy https://www.iventoy.com/
iVentoy is an enhanced PXE/HTTP(s) Boot server software with **IPv4/IPv6 dual-stack** support.
Extremely easy to use, Many advanced features.
x86 Legacy BIOS, IA32 UEFI, x86_64 UEFI (Secure Boot), ARM64 UEFI (Secure Boot) and LoongArch64 UEFI mode supported.
120+ common types of OS supported (Windows/WinPE/Linux/Unix/VMware)
Turn any PC, laptop, server, NAS, or Raspberry Pi into a IPv4/IPv6 PXE/HTTP(s) Boot server instantly!
......


[![Download Ventoy](https://a.fsdn.com/con/app/sf-download-button)](https://sourceforge.net/projects/ventoy/files/v1.1.19/)
````
