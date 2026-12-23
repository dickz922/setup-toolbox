# Microsoft PowerToys

[软件目录](README.md) · [首页](../../README.md)

微软开源效率工具集：窗口布局、快捷启动、批量重命名等。

- 分类：系统增强
- 平台：Windows
- 官网：<https://learn.microsoft.com/windows/powertoys/>
- 版本：v0.103.3551
- 状态：正常
- 最近成功检查（UTC）：2026-12-23T07:12:10+00:00
- 最近尝试（UTC）：2026-12-23T07:12:10+00:00
- 上游发布时间：2026-12-22T08:01:18Z

上游发布/下载页：<https://github.com/microsoft/PowerToys/releases/tag/v0.103.3551>

## 官方下载

按文件名核对系统、架构和安装类型，下载前核对上游签名或校验值。

- [GroupPolicyObjectFiles-0.103.3551.0.zip](https://github.com/microsoft/PowerToys/releases/download/v0.103.3551/GroupPolicyObjectFiles-0.103.3551.0.zip)
- [PowerToysSetup-0.103.3551.0-arm64.exe](https://github.com/microsoft/PowerToys/releases/download/v0.103.3551/PowerToysSetup-0.103.3551.0-arm64.exe)
- [PowerToysSetup-0.103.3551.0-x64.exe](https://github.com/microsoft/PowerToys/releases/download/v0.103.3551/PowerToysSetup-0.103.3551.0-x64.exe)
- [PowerToysUserSetup-0.103.3551.0-arm64.exe](https://github.com/microsoft/PowerToys/releases/download/v0.103.3551/PowerToysUserSetup-0.103.3551.0-arm64.exe)
- [PowerToysUserSetup-0.103.3551.0-x64.exe](https://github.com/microsoft/PowerToys/releases/download/v0.103.3551/PowerToysUserSetup-0.103.3551.0-x64.exe)
- [symbols-arm64.zip](https://github.com/microsoft/PowerToys/releases/download/v0.103.3551/symbols-arm64.zip)
- [symbols-x64.zip](https://github.com/microsoft/PowerToys/releases/download/v0.103.3551/symbols-x64.zip)

## 上游更新说明（原文）

以下为上游原文的纯文本展示；官网来源可能提供完整历史日志，不仅当前版本。

````text
![Hero image of what's new in version 0.103](https://github.com/user-attachments/assets/a8a7a07f-d272-4829-bca7-314962178f2c)

## Installer Hashes

| Description | Filename | sha256 hash |
| --- | --- | --- |
| Per user - x64 | [PowerToysUserSetup-0.103.3551.0-x64.exe][ptUserX64] | FA51B2C2760458A2D699C0D80DD3D5024368986C26CDCB00981717F14DED8C60 |
| Per user - ARM64 | [PowerToysUserSetup-0.103.3551.0-arm64.exe][ptUserArm64] | 976045DE8646A46BB04C61320288C0A6B5097618FE8254F06D480321C822CE6A |
| Machine wide - x64 | [PowerToysSetup-0.103.3551.0-x64.exe][ptMachineX64] | 6EC94B191A316722BEB02034FB001B7B6E1304CB77DDFCEAC946708E9336149E |
| Machine wide - ARM64 | [PowerToysSetup-0.103.3551.0-arm64.exe][ptMachineArm64] | 445C98BFDA4B3196CFC21942BC1C1CBC75A9B265B57DF2B044F02E83FD9E155D |

[ptUserX64]: https://github.com/microsoft/PowerToys/releases/download/v0.103.3551/PowerToysUserSetup-0.103.3551.0-x64.exe
[ptUserArm64]: https://github.com/microsoft/PowerToys/releases/download/v0.103.3551/PowerToysUserSetup-0.103.3551.0-arm64.exe
[ptMachineX64]: https://github.com/microsoft/PowerToys/releases/download/v0.103.3551/PowerToysSetup-0.103.3551.0-x64.exe
[ptMachineArm64]: https://github.com/microsoft/PowerToys/releases/download/v0.103.3551/PowerToysSetup-0.103.3551.0-arm64.exe

##

#### Highlights

For 0.103, we've been heads down on **making PowerToys faster** and **fixing crashes and hangs**, and we updated a lot of our infrastructure along the way. Most of this work happens under the hood, but you should feel it: PowerToys now does less work at startup and runs more reliably day to day. There's plenty of new stuff too, including a **Command Palette tray menu**, a redesigned **Performance Monitor**, **Paste as JPG** in Advanced Paste, and a **WinUI 3 Workspaces editor** with a command line to match.

**⚠️ Important**

- **Microsoft Store users:** If you installed PowerToys through the Microsoft Store, the 0.103 update might not show up yet. We're working on a fix.
- **Mouse Without Borders:** Update PowerToys on all connected PCs to the same version. This release can't connect to older versions. You can keep your existing pairing key.

## 🔄 A big reliability push

A lot of the 276 pull requests in this release went into the parts of PowerToys you don't see: performance, stability, and the infrastructure underneath. Here are the main improvements:

- **Improved performance:** PowerToys now only loads the utilities you've turned on, so it does less work at startup and in File Explorer's right-click menus.
- **Fewer crashes and hangs:** We fixed more than two dozen crashes and hangs across PowerToys, Settings, Command Palette, and individual utilities.
- **Sturdier command-line tools:** Several of the PowerToys [command-line tools](https://learn.microsoft.com/windows/powertoys/command-line-tools) now report invalid options clearly instead of crashing.
- **Better accessibility:** Settings and Shortcut Guide work better with the keyboard and screen readers.
- **Updated foundations:** PowerToys moved to .NET 11, and more of the suite moved from WPF to WinUI 3.

We also worked through the issue backlog and closed hundreds of issues that were already fixed or no longer apply, so it's easier to see what's still open.

PRs: [#52057](https://github.com/microsoft/PowerToys/pull/52057), [#51433](https://github.com/microsoft/PowerToys/pull/51433), [#51944](https://github.com/microsoft/PowerToys/pull/51944), [#52335](https://github.com/microsoft/PowerToys/pull/52335), [#50948](https://github.com/microsoft/PowerToys/pull/50948), and [#52054](https://github.com/microsoft/PowerToys/pull/52054) (Thanks, [@jiripolasek](https://github.com/jiripolasek), [@MarioHewardt](https://github.com/MarioHewardt), [@Alb11747](https://github.com/Alb11747), and [@snickler](https://github.com/snickler)!)

## ⚡ Command Palette: improved file search, a tray menu, and a new Performance Monitor

### Improved file search

Finding files from Command Palette got easier. When you search from the home page, matching **files from the Windows index** now show up right in the results, along with **Windows Settings** and **PowerToys commands**, grouped into sections by where they come from. WinGet search also carries your query over when you open its results page.

<img width="680" height="554" alt="FileSearch" src="https://github.com/user-attachments/assets/f63f83f4-b7f3-44ea-9b55-8e65676b808e" />

PRs: [#51861](https://github.com/microsoft/PowerToys/pull/51861), [#52092](https://github.com/microsoft/PowerToys/pull/52092), [#52094](https://github.com/microsoft/PowerToys/pull/52094), [#52095](https://github.com/microsoft/PowerToys/pull/52095), [#52096](https://github.com/microsoft/PowerToys/pull/52096), [#52097](https://github.com/microsoft/PowerToys/pull/52097), and [#52554](https://github.com/microsoft/PowerToys/pull/52554)

### Tray menu

Clicking the Command Palette tray icon now opens a **tray menu**: a small flyout of quick-action buttons, a bit like Quick Settings in Windows. Pin commands and pages to it with **Pin to** > **Tray menu**, and your most-used actions are one click away without opening the main window. Pinned pages open in their own flyout right from the tray. Prefer the old behavior? Set **Tray icon click action** to **Open command palette** in Settings. Right-clicking the icon still shows the classic menu.

<img width="430" height="363" alt="TrayMenu" src="https://github.com/user-attachments/assets/d9032f7d-b040-45ee-ab7a-b6a19ab05f90" />

PRs: [#51689](https://github.com/microsoft/PowerToys/pull/51689) and [#51690](https://github.com/microsoft/PowerToys/pull/51690)

### Performance Monitor

**Performance Monitor** got a full redesign. CPU, memory, GPU, disk, network, and battery each have a richer card with live history charts and more detail. A new **Overview** card shows everything at once, with a sparkline of the last minute for each metric, and you can add it to the dock as a single button.

<img width="570" height="639" alt="PerformanceMonitor" src="https://github.com/user-attachments/assets/d55bd977-a5c7-4412-bf87-b7d7729263f4" />

PRs: [#51211](https://github.com/microsoft/PowerToys/pull/51211), [#51212](https://github.com/microsoft/PowerToys/pull/51212), [#51214](https://github.com/microsoft/PowerToys/pull/51214), [#51215](https://github.com/microsoft/PowerToys/pull/51215), [#51218](https://github.com/microsoft/PowerToys/pull/51218), [#51220](https://github.com/microsoft/PowerToys/pull/51220), and [#51221](https://github.com/microsoft/PowerToys/pull/51221)

### Dock and search box

Dock pages now open in their own flyouts, so you can use them without opening the main window, and the dock can use a **Mica** or **Mica Alt** background. Long queries also wrap onto multiple lines now. If you prefer a single line, turn off **Multi-line search input** in Settings.

PRs: [#51092](https://github.com/microsoft/PowerToys/pull/51092), [#51470](https://github.com/microsoft/PowerToys/pull/51470), and [#52128](https://github.com/microsoft/PowerToys/pull/52128) (Thanks, [@iamDeenko](https://github.com/iamDeenko)!)

## 📋 Paste as JPG in Advanced Paste

Copied a big photo and need to paste it somewhere with a file-size limit? Advanced Paste now has **Paste as .jpg file**, which pastes the clipboard image as a JPEG file instead of a PNG. Set the **JPEG quality level** in the Advanced Paste settings to balance quality and size, and use it from the command line too. In the contributor's own test, a 4000 × 3000 photo went from 13 MB as a PNG to under 1 MB as a JPG.

PR: [#50081](https://github.com/microsoft/PowerToys/pull/50081) (Thanks, [@OrionFOTL](https://github.com/OrionFOTL)!)

## 🪟 Workspaces gets WinUI 3 and a command line

We redesigned the Workspaces experience and built it on **WinUI 3**, so the editor and the launch-progress window now have a modern look and feel that fits right in with Windows.

<img width="680" height="452" alt="Workspaces" src="https://github.com/user-attachments/assets/e83ee4b1-af48-451e-91bb-a519701ca38b" />

Workspaces also gets a **command line**, `PowerToys.Workspaces.CLI.exe`, so you can find and launch your saved workspaces from a terminal or a script:

```powershell
# List your saved workspaces, with their names and IDs
PowerToys.Workspaces.CLI.exe list

# See the apps and settings saved in one workspace
PowerToys.Workspaces.CLI.exe list --name "Morning setup" --details

# Launch a workspace by name or by ID
PowerToys.Workspaces.CLI.exe launch --name "Morning setup"
PowerToys.Workspaces.CLI.exe launch --id "{workspace-guid}"
```

Add `--json` to `list` or `launch` when you want output that's easy to use in your own scripts. You still create and edit workspaces in the editor. See the [Workspaces command-line docs](https://learn.microsoft.com/windows/powertoys/workspaces#command-line-interface-preview) for all the options.

PRs: [#48700](https://github.com/microsoft/PowerToys/pull/48700), [#49077](https://github.com/microsoft/PowerToys/pull/49077), and [#51114](https://github.com/microsoft/PowerToys/pull/51114)

## 🧩 Other notable changes

- **Awake:** You can now keep the display on while Windows is locked. Letting the display turn off stays the default.
- **Color Picker:** In the editor, press Delete to remove the selected colors or I to pick another color.
- **Cursor Wrap:** A new setting pauses wrapping during full-screen Direct3D games, so it doesn't get in the way of game input.
- **Keyboard Manager:** Open App shortcuts now honor the Minimized and Maximized window settings, and the new editor follows the language you picked in PowerToys.
- **Mouse Jump:** Monitor previews have a fresh look with rounded bezels, use parallel screen capture, and show blurred placeholders while they load. You can also cancel while previews are loading.
- **Peek:** Peek now waits for the first frame before showing its window, which cuts down the black flash when a preview opens.
- **Power Display:** Pick a refresh rate for each supported monitor right from the flyout.
- **PowerRename:** Renames such as replacing ß with ss now apply instead of being skipped.
- **PowerToys Run:** Plugin score adjustments now go from -20,000 to 20,000, so your preferred results can outrank built-in ones.
- **Quick Accent:** Uppercase suggestions are now ranked by their own usage.
- **Registry Preview:** The editor now uses a full-page layout with slimmer dividers.
- **ZoomIt:** Recordings skip fewer frames, especially while you zoom and draw.

## ✨ Big thanks to the community

A big thank-you to everyone who reported issues, tested builds, and sent pull requests. This release wouldn't be possible without you. Thanks [@OrionFOTL](https://github.com/OrionFOTL), [@trevoedwards](https://github.com/trevoedwards), [@gugulogs](https://github.com/gugulogs), [@lorinc-ambrozy-work](https://github.com/lorinc-ambrozy-work), [@Meister1977](https://github.com/Meister1977), [@Bluejanis](https://github.com/Bluejanis), [@Dubey404aasutosh](https://github.com/Dubey404aasutosh), [@JohnMcPMS](https://github.com/JohnMcPMS), [@iamDeenko](https://github.com/iamDeenko), [@jiripolasek](https://github.com/jiripolasek), [@mikehall-ms](https://github.com/mikehall-ms), [@pedrolamas](https://github.com/pedrolamas), [@Agodoy31](https://github.com/Agodoy31), [@linghengqian](https://github.com/linghengqian), [@Alb11747](https://github.com/Alb11747), [@KevinWiblin](https://github.com/KevinWiblin), [@mikeclayton](https://github.com/mikeclayton), [@L-Needham](https://github.com/L-Needham), [@MrBisquit](https://github.com/MrBisquit), [@nathancarvalhocota](https://github.com/nathancarvalhocota), [@Dan-k391](https://github.com/Dan-k391), [@saddexed](https://github.com/saddexed), [@dark13b](https://github.com/dark13b), [@muhammadmahadazher](https://github.com/muhammadmahadazher), [@sanskarIN](https://github.com/sanskarIN), [@k1m0206](https://github.com/k1m0206), [@mvanhorn](https://github.com/mvanhorn), [@daverayment](https://github.com/daverayment), [@matthudson](https://github.com/matthudson), [@T03N](https://github.com/T03N), [@314systems](https://github.com/314systems), [@Gijsreyn](https://github.com/Gijsreyn), [@mangokingTW](https://github.com/mangokingTW), [@noraa-junker](https://github.com/noraa-junker), [@MarioHewardt](https://github.com/MarioHewardt), [@markrussinovich](https://github.com/markrussinovich), [@snickler](https://github.com/snickler), and [@dfederm](https://github.com/dfederm) for your pull requests!

We're always happy to get your feedback and contributions, whether it's a bug report, a feature idea, or a pull request. Head over to the [PowerToys repo](https://github.com/microsoft/PowerToys) to jump in.

### 🔗 Useful links

- [PowerToys overview](https://learn.microsoft.com/windows/powertoys/)
- [PowerToys GitHub repository](https://github.com/microsoft/PowerToys)
- [PowerToys installation instructions](https://learn.microsoft.com/windows/powertoys/install)

---

## Full release notes

### Advanced Paste

- Added Paste as JPG with adjustable quality, so you can paste clipboard images as JPEG files from the app or command line in [#50081](https://github.com/microsoft/PowerToys/pull/50081) by [@OrionFOTL](https://github.com/OrionFOTL).
- Removed duplicate action lists and workflow examples from command-line help in [#52692](https://github.com/microsoft/PowerToys/pull/52692).

### Always On Top

- Restored a window's original transparency when you unpin it or add its app to the exclusion list in [#51853](https://github.com/microsoft/PowerToys/pull/51853) by [@trevoedwards](https://github.com/trevoedwards).
- Corrected hexadecimal color parsing in Always On Top and FancyZones in [#52169](https://github.com/microsoft/PowerToys/pull/52169) by [@gugulogs](https://github.com/gugulogs).

### Awake

- Added an option to keep your display on while Windows is locked; the existing display-off behavior remains the default in [#51880](https://github.com/microsoft/PowerToys/pull/51880) by [@lorinc-ambrozy-work](https://github.com/lorinc-ambrozy-work) and [@Meister1977](https://github.com/Meister1977).
- Made the expiration time in the tray tooltip follow your regional date and time formats in [#50905](https://github.com/microsoft/PowerToys/pull/50905) by [@Bluejanis](https://github.com/Bluejanis).

### Color Picker

- Added Delete to remove selected colors and I to start another color pick without leaving the editor in [#51965](https://github.com/microsoft/PowerToys/pull/51965) by [@Dubey404aasutosh](https://github.com/Dubey404aasutosh).
- Fixed cleared activation shortcuts being replaced with their defaults in Color Picker and Text Extractor in [#52605](https://github.com/microsoft/PowerToys/pull/52605).
- Prevented deletion of the last remaining color format after restarting Settings, avoiding a crash in [#52709](https://github.com/microsoft/PowerToys/pull/52709).

### Command Not Found

- Updated the required WinGet client module version and made setup better recognize missing or incomplete updates in [#52214](https://github.com/microsoft/PowerToys/pull/52214) by [@JohnMcPMS](https://github.com/JohnMcPMS).
- Made policy-managed setup and removal apply to the current standard user, even when PowerToys is running as administrator in [#52631](https://github.com/microsoft/PowerToys/pull/52631).

### Command Palette

- Added a customizable tray menu for pinned commands and pages, so frequently used actions are available without opening the main window. The previous tray-click behavior remains available in Settings in [#51689](https://github.com/microsoft/PowerToys/pull/51689) and [#51690](https://github.com/microsoft/PowerToys/pull/51690).
- Redesigned Performance Monitor with live histories and more detail for CPU, memory, GPU, disk, network, and battery. Added an Overview card to see the metrics together, with an optional dock shortcut in [#51206](https://github.com/microsoft/PowerToys/pull/51206), [#51211](https://github.com/microsoft/PowerToys/pull/51211), [#51212](https://github.com/microsoft/PowerToys/pull/51212), [#51214](https://github.com/microsoft/PowerToys/pull/51214), [#51215](https://github.com/microsoft/PowerToys/pull/51215), [#51218](https://github.com/microsoft/PowerToys/pull/51218), [#51220](https://github.com/microsoft/PowerToys/pull/51220), and [#51221](https://github.com/microsoft/PowerToys/pull/51221).
- Brought matching indexed files, Windows Settings, and PowerToys commands directly into home-page searches, grouped by provider. Updated WinGet search to carry the current query into its results page in [#51861](https://github.com/microsoft/PowerToys/pull/51861), [#52092](https://github.com/microsoft/PowerToys/pull/52092), [#52094](https://github.com/microsoft/PowerToys/pull/52094), [#52095](https://github.com/microsoft/PowerToys/pull/52095), [#52096](https://github.com/microsoft/PowerToys/pull/52096), [#52097](https://github.com/microsoft/PowerToys/pull/52097), and [#52554](https://github.com/microsoft/PowerToys/pull/52554).
- Added Fluent-styled charts, gauges, progress bars, badges, and icons for extension cards, with live samples for extension authors in [#51205](https://github.com/microsoft/PowerToys/pull/51205), [#51208](https://github.com/microsoft/PowerToys/pull/51208), [#51209](https://github.com/microsoft/PowerToys/pull/51209), [#51210](https://github.com/microsoft/PowerToys/pull/51210), [#51219](https://github.com/microsoft/PowerToys/pull/51219), and [#51222](https://github.com/microsoft/PowerToys/pull/51222).
- Added dedicated flyouts for dock pages and Mica appearance options, so you can use dock commands without opening the main window and customize how the dock looks in [#51092](https://github.com/microsoft/PowerToys/pull/51092) and [#51470](https://github.com/microsoft/PowerToys/pull/51470) by [@iamDeenko](https://github.com/iamDeenko).
- Made long search queries wrap onto multiple lines so you can see more of what you type, with an option to keep single-line input in [#52128](https://github.com/microsoft/PowerToys/pull/52128).
- Kept your search text when navigating back to the home page in [#52090](https://github.com/microsoft/PowerToys/pull/52090).
- Fixed searches stalling, crashing, or dropping results when you type quickly or extensions update results in the background in [#51599](https://github.com/microsoft/PowerToys/pull/51599), [#51944](https://github.com/microsoft/PowerToys/pull/51944), [#51945](https://github.com/microsoft/PowerToys/pull/51945), and [#52445](https://github.com/microsoft/PowerToys/pull/52445) by [@jiripolasek](https://github.com/jiripolasek).
- Improved search ranking and prevented fallback commands from different providers from interfering with one another in [#51588](https://github.com/microsoft/PowerToys/pull/51588) and [#51625](https://github.com/microsoft/PowerToys/pull/51625).
- Restored missing page actions and status messages, and kept empty nested pages compact when compact mode is enabled in [#51998](https://github.com/microsoft/PowerToys/pull/51998), [#52250](https://github.com/microsoft/PowerToys/pull/52250), [#52457](https://github.com/microsoft/PowerToys/pull/52457), and [#52482](https://github.com/microsoft/PowerToys/pull/52482) by [@jiripolasek](https://github.com/jiripolasek).
- Fixed dock auto-hide bouncing and unexpected reveals, including when the dock is on a secondary display in [#51556](https://github.com/microsoft/PowerToys/pull/51556) and [#52481](https://github.com/microsoft/PowerToys/pull/52481) by [@jiripolasek](https://github.com/jiripolasek).
- Fixed clipped grid icons and off-center settings search results in wide windows in [#51525](https://github.com/microsoft/PowerToys/pull/51525) and [#52013](https://github.com/microsoft/PowerToys/pull/52013) by [@jiripolasek](https://github.com/jiripolasek).
- Added an image-fit option to show whole gallery images instead of cropping them in [#51964](https://github.com/microsoft/PowerToys/pull/51964) by [@jiripolasek](https://github.com/jiripolasek).
- Restored missing context-menu icons and reduced unnecessary icon redraws, including flickering in Windows Palettes results in [#51925](https://github.com/microsoft/PowerToys/pull/51925), [#51926](https://github.com/microsoft/PowerToys/pull/51926), and [#52517](https://github.com/microsoft/PowerToys/pull/52517) by [@jiripolasek](https://github.com/jiripolasek).
- Fixed crashes caused by late background-image loading callbacks and stopped reloading unchanged images in [#52037](https://github.com/microsoft/PowerToys/pull/52037) by [@jiripolasek](https://github.com/jiripolasek).
- Kept one failed invocation from blocking later commands after an extension has stopped in [#51443](https://github.com/microsoft/PowerToys/pull/51443).
- Fixed cached online content failing to refresh because an already-completed request was reused in [#52201](https://github.com/microsoft/PowerToys/pull/52201).
- Made Awake commands close Command Palette after running, so you can return to your work in [#52310](https://github.com/microsoft/PowerToys/pull/52310).
- Replaced the live log page with an Open logs folder command for accessing diagnostic files in [#51575](https://github.com/microsoft/PowerToys/pull/51575) by [@jiripolasek](https://github.com/jiripolasek).
- Added experimental Windows Palettes browsing and search on Windows builds with the [new Windows Search](https://blogs.windows.com/windows-insider/2026/10/07/from-searching-to-doing-building-a-faster-more-streamlined-windows-search/) [#52306](https://github.com/microsoft/PowerToys/pull/52306).
- Fitted image previews to the details pane and matched preview resolution to the displayed size, while keeping originals for zooming and copying. Moved Clipboard History previews from temporary PNG files to image streams and added cleanup of older cached previews in [#52616](https://github.com/microsoft/PowerToys/pull/52616), [#52617](https://github.com/microsoft/PowerToys/pull/52617), and [#52618](https://github.com/microsoft/PowerToys/pull/52618) by [@jiripolasek](https://github.com/jiripolasek).
- Restored missing translations in Command Palette and its built-in extensions in [#52851](https://github.com/microsoft/PowerToys/pull/52851) by [@jiripolasek](https://github.com/jiripolasek).
- Restricted local Markdown image loading to local drive paths and app resources in [#52927](https://github.com/microsoft/PowerToys/pull/52927).

### Cursor Wrap

- Added an option to pause Cursor Wrap during full-screen Direct3D games, so wrapping does not interfere with game input in [#50029](https://github.com/microsoft/PowerToys/pull/50029) by [@mikehall-ms](https://github.com/mikehall-ms).

### FancyZones

- Fixed the 11-zone Priority Grid falling back to a plain grid in [#51844](https://github.com/microsoft/PowerToys/pull/51844) by [@trevoedwards](https://github.com/trevoedwards).
- Made command-line layout listing work before you have opened the editor or saved any layout files in [#52187](https://github.com/microsoft/PowerToys/pull/52187).
- Made the FancyZones and Image Resizer command-line tools report invalid numeric options instead of crashing in [#51322](https://github.com/microsoft/PowerToys/pull/51322).
- Made command-line hotkey queries and removals work before a layout-hotkey file exists, without creating an empty settings file. Removed empty Options headings from help in [#52694](https://github.com/microsoft/PowerToys/pull/52694).

### File Explorer Add-ons

- Fixed SVG thumbnails that exceeded the requested size or used an unexpected transparency format in [#51987](https://github.com/microsoft/PowerToys/pull/51987) by [@pedrolamas](https://github.com/pedrolamas).
- Handled WebView2 startup failures in Markdown and source-code previews without an unhandled initialization error in [#52381](https://github.com/microsoft/PowerToys/pull/52381).

### File Locksmith

- Improved error handling and helper startup when opening File Locksmith from File Explorer in [#51857](https://github.com/microsoft/PowerToys/pull/51857) and [#51860](https://github.com/microsoft/PowerToys/pull/51860) by [@Agodoy31](https://github.com/Agodoy31).
- Added --version, help aliases, and a -- separator for filenames beginning with a dash. Made unknown flags report an error instead of being treated as file paths in [#52693](https://github.com/microsoft/PowerToys/pull/52693).

### General

- Made Quick Access follow the display language selected in PowerToys Settings instead of always using the Windows language in [#52837](https://github.com/microsoft/PowerToys/pull/52837).
- Deferred loading disabled utilities until they are needed, reducing the work PowerToys performs at startup in [#52057](https://github.com/microsoft/PowerToys/pull/52057).
- When diagnostic data is enabled, PowerToys now records which utilities are configured to be on at startup, including policy overrides ([#52700](https://github.com/microsoft/PowerToys/pull/52700)).
- Fixed PowerToys hanging after you choose Quit in [#51433](https://github.com/microsoft/PowerToys/pull/51433).
- Reduced unnecessary work when Explorer loads PowerToys context menus, including avoiding modern-menu activation for disabled or extended-menu-only utilities and limiting Image Resizer registration to image files in [#52581](https://github.com/microsoft/PowerToys/pull/52581), [#52582](https://github.com/microsoft/PowerToys/pull/52582), [#52583](https://github.com/microsoft/PowerToys/pull/52583), [#52584](https://github.com/microsoft/PowerToys/pull/52584), and [#52586](https://github.com/microsoft/PowerToys/pull/52586).
- Stopped incorrectly warning that Win+Shift+C is reserved by Windows on Windows 11 in [#51236](https://github.com/microsoft/PowerToys/pull/51236) by [@linghengqian](https://github.com/linghengqian).
- Updated the PowerToys icon assets used by Settings and the runner in [#52543](https://github.com/microsoft/PowerToys/pull/52543).

### Hosts File Editor

- Made Quit on the startup warning close the app through its normal shutdown path in [#52367](https://github.com/microsoft/PowerToys/pull/52367).

### Image Resizer

- Fixed the command-line filename template being ignored when running Image Resizer for the first time in [#51320](https://github.com/microsoft/PowerToys/pull/51320).
- Honored explicit false values in command-line options, so --replace=false overrides a saved Replace originals setting and writes resized copies instead of overwriting source images in [#52711](https://github.com/microsoft/PowerToys/pull/52711).

### Installation

- Allowed existing installations to be maintained or uninstalled when both per-user and machine-wide PowerToys installations are present in [#49825](https://github.com/microsoft/PowerToys/pull/49825).
- Removed obsolete MSIX startup checks and retired Video Conference Mute cleanup, with successful legacy cleanup recorded so it is not repeated on every elevated start in [#51097](https://github.com/microsoft/PowerToys/pull/51097).

### Keyboard Manager

- Allowed the same shortcut in global and app-specific mappings, fixed classic-editor crashes when configuring program launches, and included editor preferences in backups in [#50948](https://github.com/microsoft/PowerToys/pull/50948) by [@Alb11747](https://github.com/Alb11747).
- Made the new editor follow the language selected in PowerToys in [#51147](https://github.com/microsoft/PowerToys/pull/51147).
- Labeled the numpad key Clear (Numpad), so it can be distinguished from the separate Clear key in [#52520](https://github.com/microsoft/PowerToys/pull/52520) by [@KevinWiblin](https://github.com/KevinWiblin).
- Added confirmation before running an elevated shortcut and remembered approval for unchanged mappings during the current administrator session in [#52632](https://github.com/microsoft/PowerToys/pull/52632).
- Prevented duplicate WinUI editor windows and disabled remapping edits and saves while Keyboard Manager is stopped in [#52666](https://github.com/microsoft/PowerToys/pull/52666).
- Made Open App shortcuts honor Minimized and Maximized window settings instead of launching hidden windows in [#52712](https://github.com/microsoft/PowerToys/pull/52712).
- Fixed a crash when opening a remapping or delete confirmation dialog while another dialog was already open in [#52819](https://github.com/microsoft/PowerToys/pull/52819).

### Light Switch

- Fixed location-dialog crashes and delayed the Windows location prompt until automatic detection is requested, allowing manual coordinate entry without an initial prompt in [#52665](https://github.com/microsoft/PowerToys/pull/52665).
- Fixed a crash when closing Settings while the Light Switch location dialog is open in [#52960](https://github.com/microsoft/PowerToys/pull/52960).

### Mouse Jump

- Refreshed monitor previews with rounded bezels, parallel screen capture, and blurred placeholders while captures load. Added cancellation during loading and updated settings reload so preview changes can apply without restarting the utility in [#50539](https://github.com/microsoft/PowerToys/pull/50539), [#51713](https://github.com/microsoft/PowerToys/pull/51713), and [#52324](https://github.com/microsoft/PowerToys/pull/52324) by [@mikeclayton](https://github.com/mikeclayton).
- Restored Escape, number-key, and arrow-key navigation, and kept Mouse Jump running when Windows refuses to give the preview foreground focus in [#51807](https://github.com/microsoft/PowerToys/pull/51807) by [@L-Needham](https://github.com/L-Needham).

### Mouse Without Borders

- Switched to a fresh encrypted stream for each connection in [#52944](https://github.com/microsoft/PowerToys/pull/52944). Both PCs must run the same version of PowerToys.
- Prevented an older queued settings save from overwriting a newer change in [#51041](https://github.com/microsoft/PowerToys/pull/51041).
- Kept clipboard-helper connections with the active session intact across network reconnects in [#51511](https://github.com/microsoft/PowerToys/pull/51511).
- Clarified the Quick Access reconnect action and corrected the Control all computers at once setting label in [#50909](https://github.com/microsoft/PowerToys/pull/50909) and [#52009](https://github.com/microsoft/PowerToys/pull/52009) by [@MrBisquit](https://github.com/MrBisquit) and [@nathancarvalhocota](https://github.com/nathancarvalhocota).

### Peek

- Reduced the black flash when opening a preview by waiting for the first rendered frame before showing the window in [#52105](https://github.com/microsoft/PowerToys/pull/52105) by [@Dan-k391](https://github.com/Dan-k391).
- Replaced browser-preview context menus with native WinUI menus in [#52484](https://github.com/microsoft/PowerToys/pull/52484).

### Power Display

- Added refresh-rate selection for supported monitors directly in the Power Display flyout in [#51072](https://github.com/microsoft/PowerToys/pull/51072) by [@saddexed](https://github.com/saddexed).
- Extended the startup connection timeout to avoid giving up before Power Display is ready on slower starts in [#51784](https://github.com/microsoft/PowerToys/pull/51784).
- Disabled Add profile when no monitors are detected, restored Escape-to-close in the flyout, and named icon-only buttons for screen readers in [#52664](https://github.com/microsoft/PowerToys/pull/52664).

### PowerRename

- Fixed valid renames such as replacing ß with ss being skipped in [#51297](https://github.com/microsoft/PowerToys/pull/51297) by [@dark13b](https://github.com/dark13b).
- Fixed high-DPI window sizing and made rename options scrollable in smaller windows. Corrected disabled Apply styling and added Escape-to-close without disrupting open dropdowns or flyouts in [#52663](https://github.com/microsoft/PowerToys/pull/52663).
- Kept the Apply split button's visual appearance in sync when it changes between enabled and disabled states in [#52959](https://github.com/microsoft/PowerToys/pull/52959).

### PowerToys Run

- Expanded plugin score adjustments to -20,000 through 20,000, so your preferred results can outrank built-in priority tiers in [#51195](https://github.com/microsoft/PowerToys/pull/51195) by [@muhammadmahadazher](https://github.com/muhammadmahadazher).
- Fixed square-mile conversions entered with the sqmi abbreviation in [#50637](https://github.com/microsoft/PowerToys/pull/50637) by [@sanskarIN](https://github.com/sanskarIN).
- Stopped Calculator from reporting a copy failure after it had already copied the result successfully in [#51197](https://github.com/microsoft/PowerToys/pull/51197) by [@muhammadmahadazher](https://github.com/muhammadmahadazher).
- Added Ask AI to the documented third-party plugin list for opening AI queries in a browser; it is not bundled with PowerToys in [#52456](https://github.com/microsoft/PowerToys/pull/52456) by [@k1m0206](https://github.com/k1m0206).

### Quick Accent

- Prevented repeated activation of Quick Accent's character-set selector from crashing Settings in [#52818](https://github.com/microsoft/PowerToys/pull/52818).
- Fixed a crash when closing Settings while the character-set dialog is open in [#52958](https://github.com/microsoft/PowerToys/pull/52958).
- Made uppercase suggestions follow their own usage history instead of the usage of their lowercase equivalents in [#52415](https://github.com/microsoft/PowerToys/pull/52415) by [@mvanhorn](https://github.com/mvanhorn).
- Fixed a crash when disabling Quick Accent in Settings in [#52549](https://github.com/microsoft/PowerToys/pull/52549).
- Centered Unicode descriptions vertically in the character selector in [#52152](https://github.com/microsoft/PowerToys/pull/52152) by [@daverayment](https://github.com/daverayment).

### Registry Preview

- Gave the editor a full-page layout with slimmer dividers and scrollbars that appear only when needed in [#50757](https://github.com/microsoft/PowerToys/pull/50757) by [@matthudson](https://github.com/matthudson).

### Screen Ruler

- Reduced measurement-label flicker and corrected shadow rendering and text scaling on high-DPI displays in [#52662](https://github.com/microsoft/PowerToys/pull/52662).

### Settings

- Prevented Settings from hanging while trying to bring its window to the foreground in [#51213](https://github.com/microsoft/PowerToys/pull/51213).
- Fixed search errors for input that becomes empty after normalization, such as a combining accent by itself in [#50531](https://github.com/microsoft/PowerToys/pull/50531).
- Removed ghost checkmarks from unchecked boxes after a settings group is re-enabled in [#50626](https://github.com/microsoft/PowerToys/pull/50626) by [@T03N](https://github.com/T03N).
- Kept Color Picker format selection when reordering formats and saved Mouse Without Borders device-order changes in [#50740](https://github.com/microsoft/PowerToys/pull/50740) by [@matthudson](https://github.com/matthudson).
- Retried temporary network failures when loading What's New and displayed release dates using the selected language and regional formats in [#51480](https://github.com/microsoft/PowerToys/pull/51480) and [#52088](https://github.com/microsoft/PowerToys/pull/52088) by [@314systems](https://github.com/314systems).
- Made Check for updates run a fresh check instead of showing the previous result in [#51605](https://github.com/microsoft/PowerToys/pull/51605).
- Added missing control names and headings to make Settings easier to navigate with a screen reader in [#51705](https://github.com/microsoft/PowerToys/pull/51705).
- Corrected the administrator status shown by Settings and made restore operations use the backup directory supplied to them in [#52458](https://github.com/microsoft/PowerToys/pull/52458).
- Fixed DSC installation detection for PowerToys versions containing four numeric components in [#51537](https://github.com/microsoft/PowerToys/pull/51537) by [@Gijsreyn](https://github.com/Gijsreyn).
- Fixed a Settings crash when closing a window with a dialog open in [#52661](https://github.com/microsoft/PowerToys/pull/52661).
- Made shortcut Reset restore the module default while Clear removes the shortcut, and fixed reset-related crashes in [#52710](https://github.com/microsoft/PowerToys/pull/52710).

### Shortcut Guide

- Restored Tab navigation, visible keyboard focus, and screen-reader names for shortcut items in [#50479](https://github.com/microsoft/PowerToys/pull/50479) by [@mangokingTW](https://github.com/mangokingTW) and [@noraa-junker](https://github.com/noraa-junker).
- Fixed shortcut indicators covering taskbar icons when the taskbar is set to hide automatically in [#50669](https://github.com/microsoft/PowerToys/pull/50669) by [@daverayment](https://github.com/daverayment).

### Text Extractor

- Kept your preferred language selected when you reopen Settings in [#52374](https://github.com/microsoft/PowerToys/pull/52374).

### Workspaces

- Updated the workspace editor and launch-progress window to WinUI 3, with keyboard-accessible controls and support for the current Windows theme in [#48700](https://github.com/microsoft/PowerToys/pull/48700) and [#49077](https://github.com/microsoft/PowerToys/pull/49077).
- Added command-line support for listing saved workspaces and launching one by name or ID, with text or JSON output in [#51114](https://github.com/microsoft/PowerToys/pull/51114).
- Improved draft saving, capture cancellation, and window-position restoration. Kept launch-progress dialogs on-screen and corrected long-text and right-to-left layouts in [#52110](https://github.com/microsoft/PowerToys/pull/52110) and [#52113](https://github.com/microsoft/PowerToys/pull/52113).
- Removed the three-dot menu from workspace cards and restored one-click **Remove** and **Add back** buttons that keep app rows the same width in [#52892](https://github.com/microsoft/PowerToys/pull/52892) and [#52917](https://github.com/microsoft/PowerToys/pull/52917).
- Kept app icons visible in previews when a saved monitor is disconnected and improved how the editor and launch window adapt to screen size and theme changes in [#52907](https://github.com/microsoft/PowerToys/pull/52907).
- Restored live filtering as you type, improved keyboard navigation, and added confirmation before deleting a workspace in [#52911](https://github.com/microsoft/PowerToys/pull/52911).
- Made the signature warning for apps that request administrator privileges easier to read with a standard dialog layout in [#52901](https://github.com/microsoft/PowerToys/pull/52901).

### ZoomIt

- Reduced skipped frames in recordings, particularly while zooming and annotating in [#51729](https://github.com/microsoft/PowerToys/pull/51729) by [@MarioHewardt](https://github.com/MarioHewardt) and [@markrussinovich](https://github.com/markrussinovich).
- Restored Settings and Exit in the tray menu: Settings opens the ZoomIt page, and Exit stops ZoomIt without quitting PowerToys in [#51466](https://github.com/microsoft/PowerToys/pull/51466) and [#51726](https://github.com/microsoft/PowerToys/pull/51726) by [@MarioHewardt](https://github.com/MarioHewardt).
- Fixed startup crashes on x64 processors without AVX support in [#52335](https://github.com/microsoft/PowerToys/pull/52335) by [@MarioHewardt](https://github.com/MarioHewardt).
- Improved DemoType clipboard-text loading and added Clear buttons for input files, with cleared paths remembered in [#51512](https://github.com/microsoft/PowerToys/pull/51512) and [#52389](https://github.com/microsoft/PowerToys/pull/52389) by [@MarioHewardt](https://github.com/MarioHewardt).

### Development

<details>
<summary>Build, testing, extension SDK, and repository changes</summary>

- Moved the managed product toolchain to .NET 11 and updated SDK selection and MSIX packaging, while keeping fuzz targets on .NET 10 for OneFuzz compatibility in [#51781](https://github.com/microsoft/PowerToys/pull/51781), [#52054](https://github.com/microsoft/PowerToys/pull/52054), [#52072](https://github.com/microsoft/PowerToys/pull/52072), [#52326](https://github.com/microsoft/PowerToys/pull/52326), and [#52536](https://github.com/microsoft/PowerToys/pull/52536) by [@snickler](https://github.com/snickler).
- Expanded the Command Palette SDK with asynchronous and incremental fallback results, and restored generated COM wrappers for extensions running without dynamic code in [#51786](https://github.com/microsoft/PowerToys/pull/51786) and [#52610](https://github.com/microsoft/PowerToys/pull/52610) by [@jiripolasek](https://github.com/jiripolasek).
- Expanded automated coverage for Shortcut Guide, Command Palette, Window Hopper, Grab and Move, Awake, onboarding, Power Display, Text Extractor, and Environment Variables in [#49953](https://github.com/microsoft/PowerToys/pull/49953), [#50947](https://github.com/microsoft/PowerToys/pull/50947), [#51552](https://github.com/microsoft/PowerToys/pull/51552), [#51634](https://github.com/microsoft/PowerToys/pull/51634), [#51814](https://github.com/microsoft/PowerToys/pull/51814), [#51815](https://github.com/microsoft/PowerToys/pull/51815), [#51855](https://github.com/microsoft/PowerToys/pull/51855), [#51933](https://github.com/microsoft/PowerToys/pull/51933), and [#52365](https://github.com/microsoft/PowerToys/pull/52365) by [@jiripolasek](https://github.com/jiripolasek) and [@noraa-junker](https://github.com/noraa-junker).
- Consolidated UI tests on the winappcli framework, removed the retired WinAppDriver suites and .Next names, added structural-similarity image comparisons, and enforced warnings-as-errors in [#51283](https://github.com/microsoft/PowerToys/pull/51283), [#51653](https://github.com/microsoft/PowerToys/pull/51653), [#51928](https://github.com/microsoft/PowerToys/pull/51928), and [#52339](https://github.com/microsoft/PowerToys/pull/52339).
- Made UI-test waits follow actual window and pipe readiness, improved thumbnail-failure diagnostics, and preserved Settings window placement between tests in [#51373](https://github.com/microsoft/PowerToys/pull/51373), [#51782](https://github.com/microsoft/PowerToys/pull/51782), [#51899](https://github.com/microsoft/PowerToys/pull/51899), [#52071](https://github.com/microsoft/PowerToys/pull/52071), and [#52519](https://github.com/microsoft/PowerToys/pull/52519).
- Updated Mouse Without Borders test provisioning with separate startup and preparation deadlines, clearer diagnostics, and warning-clean helper code in [#50011](https://github.com/microsoft/PowerToys/pull/50011), [#51646](https://github.com/microsoft/PowerToys/pull/51646), [#51647](https://github.com/microsoft/PowerToys/pull/51647), [#51648](https://github.com/microsoft/PowerToys/pull/51648), [#51649](https://github.com/microsoft/PowerToys/pull/51649), and [#51778](https://github.com/microsoft/PowerToys/pull/51778).
- Refined affected-suite selection and artifact downloads, restored Mouse Without Borders automatic test selection after a temporary pause, and updated CI waiting and public-pipeline defaults in [#51370](https://github.com/microsoft/PowerToys/pull/51370), [#52084](https://github.com/microsoft/PowerToys/pull/52084), [#52337](https://github.com/microsoft/PowerToys/pull/52337), [#52346](https://github.com/microsoft/PowerToys/pull/52346), and [#52441](https://github.com/microsoft/PowerToys/pull/52441).
- Streamlined dependency restores, build caches, report-tool builds, and packaging; avoided rerunning managed tests already executed by MSBuild and enabled parallel ZoomIt compilation in [#51593](https://github.com/microsoft/PowerToys/pull/51593), [#51631](https://github.com/microsoft/PowerToys/pull/51631), [#51655](https://github.com/microsoft/PowerToys/pull/51655), [#51656](https://github.com/microsoft/PowerToys/pull/51656), [#51657](https://github.com/microsoft/PowerToys/pull/51657), [#51674](https://github.com/microsoft/PowerToys/pull/51674), and [#52371](https://github.com/microsoft/PowerToys/pull/52371).
- Separated C++ analysis and scheduled CodeQL runs from the main product build so analysis can run independently in [#51604](https://github.com/microsoft/PowerToys/pull/51604) and [#51695](https://github.com/microsoft/PowerToys/pull/51695).
- Corrected single-project build paths and project identity, and updated signing, resource, and localization packaging for the current application layout in [#51295](https://github.com/microsoft/PowerToys/pull/51295), [#51321](https://github.com/microsoft/PowerToys/pull/51321), [#51402](https://github.com/microsoft/PowerToys/pull/51402), [#51476](https://github.com/microsoft/PowerToys/pull/51476), and [#52317](https://github.com/microsoft/PowerToys/pull/52317) by [@jiripolasek](https://github.com/jiripolasek).
- Centralized native package references and refreshed shared dependencies, including Windows App SDK 2.6.5, CsWinRT 2.3.1, MessagePack 3.1.9, and System.CommandLine 2.0.12 in [#50222](https://github.com/microsoft/PowerToys/pull/50222), [#51323](https://github.com/microsoft/PowerToys/pull/51323), [#51324](https://github.com/microsoft/PowerToys/pull/51324), [#51624](https://github.com/microsoft/PowerToys/pull/51624), [#51644](https://github.com/microsoft/PowerToys/pull/51644), [#51645](https://github.com/microsoft/PowerToys/pull/51645), [#51654](https://github.com/microsoft/PowerToys/pull/51654), and [#52060](https://github.com/microsoft/PowerToys/pull/52060) by [@dfederm](https://github.com/dfederm).
- Updated the shared Monaco editor to 0.57.0 and replaced checked-in editor assets with a pinned npm build in [#52220](https://github.com/microsoft/PowerToys/pull/52220).
- Prepared shared WinUI components for reuse and future ahead-of-time builds, corrected compiled bindings, and removed unused WPF, Windows Forms, and library dependencies in [#52058](https://github.com/microsoft/PowerToys/pull/52058), [#52059](https://github.com/microsoft/PowerToys/pull/52059), [#52147](https://github.com/microsoft/PowerToys/pull/52147), [#52148](https://github.com/microsoft/PowerToys/pull/52148), [#52323](https://github.com/microsoft/PowerToys/pull/52323), [#52370](https://github.com/microsoft/PowerToys/pull/52370), [#52394](https://github.com/microsoft/PowerToys/pull/52394), [#52483](https://github.com/microsoft/PowerToys/pull/52483), and [#52485](https://github.com/microsoft/PowerToys/pull/52485).
- Refactored settings collections and native resource ownership while retaining existing JSON contracts, and resolved shared analyzer warnings in [#50736](https://github.com/microsoft/PowerToys/pull/50736), [#50738](https://github.com/microsoft/PowerToys/pull/50738), [#50739](https://github.com/microsoft/PowerToys/pull/50739), [#51325](https://github.com/microsoft/PowerToys/pull/51325), [#51619](https://github.com/microsoft/PowerToys/pull/51619), and [#51621](https://github.com/microsoft/PowerToys/pull/51621) by [@matthudson](https://github.com/matthudson).
- Clarified Command Palette's internal extension-object ownership and separated fallback navigation handling in [#51505](https://github.com/microsoft/PowerToys/pull/51505), [#51513](https://github.com/microsoft/PowerToys/pull/51513), and [#51527](https://github.com/microsoft/PowerToys/pull/51527) by [@jiripolasek](https://github.com/jiripolasek).
- Expanded Command Palette diagnostics for exits, restarts, and memory use over time in [#51363](https://github.com/microsoft/PowerToys/pull/51363) and [#52129](https://github.com/microsoft/PowerToys/pull/52129).
- Added experimental support for opening Command Palette with the Windows key alone, disabled by default, in [#51598](https://github.com/microsoft/PowerToys/pull/51598).
- Moved Advanced Paste command-line clipboard handling to native Windows APIs for text, HTML, files, and images in [#52352](https://github.com/microsoft/PowerToys/pull/52352).
- Corrected release-draft PR comparisons, contributor attribution, version generation, tag formats, and preview titles, including removal of duplicate titles from release-note bodies in [#50132](https://github.com/microsoft/PowerToys/pull/50132), [#51582](https://github.com/microsoft/PowerToys/pull/51582), [#51665](https://github.com/microsoft/PowerToys/pull/51665), [#51941](https://github.com/microsoft/PowerToys/pull/51941), [#52401](https://github.com/microsoft/PowerToys/pull/52401), and [#52516](https://github.com/microsoft/PowerToys/pull/52516).
- Added explicit credit budgets and typed publication outputs to automated issue triage in [#51756](https://github.com/microsoft/PowerToys/pull/51756).
- Refreshed GitHub Actions dependencies for issue triage, Store submissions, dependency review, and documentation publishing in [#49862](https://github.com/microsoft/PowerToys/pull/49862), [#50513](https://github.com/microsoft/PowerToys/pull/50513), [#50954](https://github.com/microsoft/PowerToys/pull/50954), [#50955](https://github.com/microsoft/PowerToys/pull/50955), [#51746](https://github.com/microsoft/PowerToys/pull/51746), [#51747](https://github.com/microsoft/PowerToys/pull/51747), [#51748](https://github.com/microsoft/PowerToys/pull/51748), [#51749](https://github.com/microsoft/PowerToys/pull/51749), [#51957](https://github.com/microsoft/PowerToys/pull/51957), [#52107](https://github.com/microsoft/PowerToys/pull/52107), [#52108](https://github.com/microsoft/PowerToys/pull/52108), [#52241](https://github.com/microsoft/PowerToys/pull/52241), [#52397](https://github.com/microsoft/PowerToys/pull/52397), and [#52491](https://github.com/microsoft/PowerToys/pull/52491).
- Updated contributor documentation, review routing, issue forms, and development-version metadata, and made Runner the default Visual Studio startup project in [#51396](https://github.com/microsoft/PowerToys/pull/51396), [#51457](https://github.com/microsoft/PowerToys/pull/51457), [#51469](https://github.com/microsoft/PowerToys/pull/51469), [#51539](https://github.com/microsoft/PowerToys/pull/51539), [#51603](https://github.com/microsoft/PowerToys/pull/51603), [#52156](https://github.com/microsoft/PowerToys/pull/52156), [#52330](https://github.com/microsoft/PowerToys/pull/52330), [#52442](https://github.com/microsoft/PowerToys/pull/52442), and [#52463](https://github.com/microsoft/PowerToys/pull/52463) by [@noraa-junker](https://github.com/noraa-junker).
- Removed obsolete Advanced Paste standalone-package versioning and restored native DLL version metadata, aligning official build outputs with the PowerToys version in [#52691](https://github.com/microsoft/PowerToys/pull/52691).
- Updated the README banner for 0.103 in [#52910](https://github.com/microsoft/PowerToys/pull/52910), then restored the previous banner in [#52920](https://github.com/microsoft/PowerToys/pull/52920).
- Updated CI toolset detection to match the installed MSVC major/minor version and handle two-part directory names in [#53003](https://github.com/microsoft/PowerToys/pull/53003).

</details>
````
