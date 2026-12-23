<div align="center">

<img src="docs/images/babelos-icon.svg" width="112" alt="BabelOS logo">

# BabelOS

**A lightweight, clean and secure Linux desktop**

A Linux distribution built on Debian 13 (trixie) and Xfce. The interface is currently in Turkish.

**English** · [Türkçe](README.tr.md)

![Version](https://img.shields.io/badge/version-0.1.0-2f66f0?style=flat-square)
![Base](https://img.shields.io/badge/base-Debian%2013%20trixie-a81d33?style=flat-square)
![Desktop](https://img.shields.io/badge/desktop-Xfce-2284f2?style=flat-square)
![Architecture](https://img.shields.io/badge/arch-x86__64-555555?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-3da639?style=flat-square)

[Features](#features) · [Screenshots](#screenshots) · [Requirements](#system-requirements) · [Installation](#installation) · [Roadmap](#roadmap)

<br>

<img src="docs/images/masaustu.jpg" width="900" alt="BabelOS desktop">

</div>

---

## What is BabelOS?

BabelOS is a desktop operating system for everyday work on modest hardware, with a clean and consistent interface. It is based on the stable release of Debian and adds its own desktop layout, an app store and a graphical installer. You can try it from a USB stick without installing it.

## Features

| Feature | Details |
|---|---|
| **Modern desktop** | A pill-shaped top bar, a dock that appears when the pointer reaches the bottom edge, and a control center that opens from the clock |
| **Two layouts** | *BabelOS Desktop* (with the dock) or *Classic Desktop* with a familiar taskbar; choose in Settings |
| **Quick access** | Launchpad (`Super`+`A`) and Spotlight search (`Super`+`Space`) |
| **BabelOS Store** | 30 apps for internet, office, graphics, media, development and tools; install and remove with one click |
| **Personalization** | 17 wallpapers in 4 themes, a custom login screen, a boot animation and sound |
| **Security** | Firewall enabled by default, automatic security updates, screen lock |
| **Extras** | Screen recording, night light, clipboard history, music mode |
| **Light on resources** | An installed system uses about 500 MB of memory when idle |

**Preinstalled apps:** Brave (default browser), file manager, text editor, terminal, PDF and image viewers, video and music player (mpv), archive manager, task manager.

## Screenshots

| Control center | Launchpad |
|:---:|:---:|
| <img src="docs/images/kontrol-merkezi.jpg" alt="Control center"> | <img src="docs/images/launchpad.jpg" alt="Launchpad"> |
| **BabelOS Store** | **Setup wizard** |
| <img src="docs/images/magaza.jpg" alt="BabelOS Store"> | <img src="docs/images/kurulum.jpg" alt="Setup wizard"> |
| **Classic Desktop** | **Welcome screen** |
| <img src="docs/images/klasik.jpg" alt="Classic Desktop"> | <img src="docs/images/karsilama.jpg" alt="Welcome screen"> |

## System requirements

| | Minimum | Recommended |
|---|---|---|
| Processor | 64-bit (x86-64) | Dual-core or better |
| Memory | 1 GB | 2 GB or more |
| Disk | 8 GB | 16 GB or more |
| Boot | BIOS or UEFI | UEFI |

## Installation

> [!NOTE]
> **BabelOS 0.1.0** is out. Download the installer image (ISO, 1.2 GB) from the [Releases](../../releases/latest) page.

1. Download the ISO from the [Releases](../../releases) page.
2. Verify the download (Windows PowerShell) and compare the result with the SHA-256 on the release page:
   ```powershell
   Get-FileHash .\babelos-0.1.0-amd64.iso -Algorithm SHA256
   ```
3. Write it to a USB stick of at least 4 GB ([Rufus](https://rufus.ie) or [balenaEtcher](https://etcher.balena.io)).
4. Boot the computer from the USB stick. BabelOS starts as a live system, without installing anything.
5. To install it, follow the **BabelOS'u Kur** (Install BabelOS) wizard.

> [!WARNING]
> Back up your data before installing. **"Diski sil"** (Erase disk) deletes everything on the selected disk.

## Updates

- Debian and application updates are installed with one click from **Mağaza → Güncellemeler** (Store → Updates).
- Security updates are installed automatically in the background.
- BabelOS's own update channel is not live yet. Once it is, new BabelOS releases can be installed from the Store too.
- **Known issue in 0.1.0:** until then, `sudo apt update` and the Store's **Güncellemeleri denetle** (Check for updates) button report an error. Installing apps from the Store is not affected.

## Roadmap

- [x] Live ISO with BIOS and UEFI boot
- [x] Graphical setup wizard
- [x] BabelOS Store and desktop components
- [ ] BabelOS update channel
- [ ] Testing on real hardware (Wi-Fi, sound, Bluetooth, suspend)
- [ ] Verifying installation with Secure Boot
- [ ] Verifying dual-boot installation alongside Windows
- [ ] Printer support

> BabelOS 0.1.0 is the first public release. So far it has only been tested in virtual machines (VirtualBox, BIOS and UEFI).

## Reporting issues

If you run into a problem, please report it on the [Issues](../../issues) page. Including the version number, your hardware and the steps to reproduce it helps get it fixed faster.

## License

Files specific to BabelOS are released under the [MIT License](LICENSE). Debian packages, Brave and other components are distributed under their own licenses. The wallpaper photos are covered by the [Pexels License](https://www.pexels.com/license/) and Wikimedia Commons (CC0 / public domain).

*Debian is a registered trademark of Software in the Public Interest, Inc. BabelOS is not affiliated with or endorsed by Debian or Brave Software.*

<div align="center">

<sub>© 2026 BabelOS</sub>

</div>
