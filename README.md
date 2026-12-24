<div align="center">

<img src="docs/images/babelos-icon.svg" width="112" alt="BabelOS logo">

# BabelOS

**A lightweight, clean and secure Linux desktop**

A Linux distribution built on Debian 13 (trixie) and Xfce. The interface is currently in Turkish.

![Version](https://img.shields.io/badge/version-0.1.1-2f66f0?style=flat-square)
![Base](https://img.shields.io/badge/base-Debian%2013%20trixie-a81d33?style=flat-square)
![Desktop](https://img.shields.io/badge/desktop-Xfce-2284f2?style=flat-square)
![Architecture](https://img.shields.io/badge/arch-x86__64-555555?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-3da639?style=flat-square)

[What's new in 0.1.1](#whats-new-in-011) · [Features](#features) · [Screenshots](#screenshots) · [Requirements](#system-requirements) · [Installation](#installation) · [Roadmap](#roadmap)

<br>

<img src="docs/images/masaustu.jpg" width="900" alt="BabelOS desktop">

</div>

---

## What is BabelOS?

BabelOS is a desktop operating system for everyday work on modest hardware, with a clean and consistent interface. It is based on the stable release of Debian and adds its own desktop layout, an app store and a graphical installer. You can try it from a USB stick without installing it.

## What's new in 0.1.1

Released 24 December 2026: automatic updates and 19 more apps in the Store.

### Getting the update

**On a system installed from the 0.1.0 image, update once by hand:**

1. Open **BabelOS Mağaza** (the Store) and choose **Güncellemeler** (Updates).
2. Press **Güncellemeleri denetle** (Check for updates) and enter your password.
3. Press **Tümünü güncelle** (Update all). This installs BabelOS 0.1.1 together with any pending Debian updates.
4. Close the Store and open it again to see the new apps. Signing out and in once is recommended.

The same from a terminal:

```sh
sudo apt update && sudo apt upgrade
```

A live USB session is not updated: install BabelOS first.

### Automatic updates (new)

From 0.1.1 on, you do not have to do anything.

| How | What happens |
|---|---|
| In the background | New BabelOS releases are installed within about a day |
| Open **Mağaza → Güncellemeler** | The newest BabelOS release is installed at once, without a password |
| Run `babelos-update` in a terminal | The same, from the command line |
| Flathub apps | Updated once a day, and by **Tümünü güncelle** |

Other application updates are installed with **Tümünü güncelle**; Debian security updates are installed automatically.

Because no password is asked, anyone sitting at the computer can start a BabelOS update. Installing and removing apps still asks for the password.

### 19 new apps (49 in total)

**Sosyal ve Eğlence** (Social and entertainment) is a new Store category. These apps come from [Flathub](https://flathub.org):

| App | What it is |
|---|---|
| Spotify | Music and podcasts |
| Discord | Voice and text communities |
| Telegram | Messaging and groups |
| ZapZap | Unofficial desktop client for WhatsApp |
| Signal | End-to-end encrypted messaging |
| Zoom | Video meetings |

From the Debian archive:

| Store category | Apps |
|---|---|
| **İnternet** | Dino (XMPP chat), Pidgin (several chat accounts) |
| **Ofis** | Xournal++ (handwritten notes, writing on PDFs), PDF Arranger (merge, split and reorder pages) |
| **Grafik** | Drawing (simple painting) |
| **Ses ve Video** | HandBrake (video converter), Shotcut (video editor) |
| **Geliştirme** | Thonny (Python editor for beginners), Meld (compare files and folders), DB Browser for SQLite |
| **Araçlar** | Flameshot (screenshots with annotations), Catfish (file search), Disk Kullanımı (disk usage) |

### Good to know about the Flathub apps

- **Disk space:** they are much larger than Debian packages because they bring their own libraries. In our test Spotify, installed first, took about 1.8 GB, and all six together about 6.8 GB. They do not all fit on an 8 GB disk.
- The first install takes longer. It needs an internet connection.
- **Signal** shows a warning at first start: its keys are stored unencrypted on disk. The warning comes from the Flathub package; choose **Evet** (Yes) to continue or **Hayır** (No) to quit.
- **Discord** opens the web browser to sign in, and **ZapZap** opens its welcome page there.
- Some Flathub packages are maintained by the community rather than by the company behind the app.

### How it was tested

In VirtualBox virtual machines, not yet on real hardware:

- A 0.1.0 live system upgraded to 0.1.1 using the signed files that were published.
- All 19 new apps were installed and started. Signing in to the online services was not tried.

### Signature

Updates are signed, and BabelOS accepts only packages signed with this key:

```
BACF 1CA1 5434 5E9B 3C7F  ADF8 621D 061E 1040 5F2A
```

## Features

| Feature | Details |
|---|---|
| **Modern desktop** | A pill-shaped top bar, a dock that appears when the pointer reaches the bottom edge, and a control center that opens from the clock |
| **Two layouts** | *BabelOS Desktop* (with the dock) or *Classic Desktop* with a familiar taskbar; choose in Settings |
| **Quick access** | Launchpad (`Super`+`A`) and Spotlight search (`Super`+`Space`) |
| **BabelOS Store** | 49 apps for internet, social media, office, graphics, media, development and tools; install and remove with one click |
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

The update channel is live. New releases install automatically from 0.1.1 on; see [What's new in 0.1.1](#whats-new-in-011) for the one manual step on 0.1.0.

The image on the Releases page is still 0.1.0: after installing it, update once as described above. The error that `sudo apt update` and **Güncellemeleri denetle** showed on 0.1.0 is gone.

## Roadmap

- [x] Live ISO with BIOS and UEFI boot
- [x] Graphical setup wizard
- [x] BabelOS Store and desktop components
- [x] BabelOS update channel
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
