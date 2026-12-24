<p align="center"><img src="images/icon.png" width="96" alt=""></p>

<h1 align="center">Unreal Project Doctor</h1>

<p align="center"><b>Understand your Unreal Engine 5 project. Find bottlenecks. Optimize with confidence.</b><br>
A free app for Windows, macOS and Linux that scans your project, shows what is wrong and helps you fix it.</p>

<p align="center">English · <a href="README.ru.md">Русский</a></p>

## Download

| System | File |
|---|---|
| **Windows** 10 and 11, 64-bit | ⬇️ **[Download the installer (.exe)](https://github.com/cosong/unreal-project-doctor-releases/releases/latest/download/UnrealProjectDoctor-setup.exe)** · [.msi](https://github.com/cosong/unreal-project-doctor-releases/releases/latest/download/UnrealProjectDoctor.msi) |
| **macOS** 11 or newer, Apple silicon and Intel | ⬇️ **[Download .dmg](https://github.com/cosong/unreal-project-doctor-releases/releases/latest/download/UnrealProjectDoctor.dmg)** |
| **Linux** x86-64 (Ubuntu 22.04, Debian 12, Fedora 38 or newer) | ⬇️ **[Download .AppImage](https://github.com/cosong/unreal-project-doctor-releases/releases/latest/download/UnrealProjectDoctor.AppImage)** · [.deb](https://github.com/cosong/unreal-project-doctor-releases/releases/latest/download/UnrealProjectDoctor.deb) · [.rpm](https://github.com/cosong/unreal-project-doctor-releases/releases/latest/download/UnrealProjectDoctor.rpm) |

The links always give the latest version. Older versions and what changed: [all releases](https://github.com/cosong/unreal-project-doctor-releases/releases)

**Windows.** Run the file. If Windows shows **"Windows protected your PC"**, click **More info**, then **Run anyway**: the installer is not signed with a paid certificate.

**macOS.** Open the `.dmg` and drag the app to **Applications**. The app is not notarized by Apple, so before the first start run this in Terminal:

```bash
xattr -cr "/Applications/Unreal Project Doctor.app"
```

**Linux.** Make the `.AppImage` executable (`chmod +x`) and run it, or install the `.deb` or `.rpm`.

These steps are needed only for the first installation. Then add your `.uproject` file and press **Quick Scan**.

After that the app updates itself: a new version downloads in the background and installs in one click. The `.deb` and `.rpm` packages are the exception: the app tells you about a new version, and you install it yourself.

![Project overview](images/dashboard.png)

## What it does

- **Project health at a glance.** A score, the most important problems and the assets behind them.
- **Quick Scan, without opening Unreal Editor.** Project size, largest files, duplicates, caches, maps and config settings.
- **Deep Scan.** Meshes, textures, materials, Blueprints, levels, lighting and dependencies, read by Unreal Engine itself.
- **Clear explanations.** Every issue says why it matters, how to fix it and how certain the finding is.
- **Guided fixes.** Review the changes and apply them in your open Unreal Editor. Most can be undone there; the app warns you about those that cannot.
- **Performance.** Import CSV Profiler captures, compare runs and spot regressions by map.
- **Reports.** Compare scans and export to HTML, PDF, CSV or JSON.
- **12 interface languages.** English, Українська, Русский, 简体中文, Español, Português, Français, Deutsch, 日本語, 한국어, Polski, Türkçe.

| Issues | Level analysis |
|---|---|
| ![Issues](images/issues.png) | ![Level analysis](images/levels.png) |

![Guided optimization](images/optimize.png)

<sub>Screenshots show demo data.</sub>

## Safe for your project

- **Scans are read-only.** Your project changes only after you confirm it.
- **Your data stays on your computer.** No account, no telemetry, no cloud. The app goes online only to check for and download updates.
- **Free, with no limits and no ads.** If it helps you, you can [support the author on Ko-fi](https://ko-fi.com/tonyholiday).

## Good to know

- Made for Unreal Engine 5 projects.
- Quick Scan works right away. Deep Scan and guided fixes need a small editor plugin: the app builds it for your engine version and installs it when you confirm. Building it requires C++ tools: Visual Studio on Windows, Xcode on macOS, the engine's own toolchain on Linux.
