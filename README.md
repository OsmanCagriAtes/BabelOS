# YakamozOS update repository (formerly BabelOS)

This branch is the signed package repository that installed systems download their updates from
(`https://osmancagriates.github.io/BabelOS/apt/`). Its files are generated; please do not edit them by hand.
BabelOS is now YakamozOS: to download it, go to [YakamozOS Releases](https://github.com/OsmanCagriAtes/YakamozOS/releases).

## BabelOS 0.1.1 (24 December 2026)

Automatic updates and 19 more apps in the Store.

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
