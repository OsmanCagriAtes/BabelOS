# YakamozOS update repository

This branch is the signed package repository that installed YakamozOS systems download their updates from
(`https://osmancagriates.github.io/BabelOS/apt/`). Its files are generated; please do not edit them by hand.
To download YakamozOS, go to [Releases](https://github.com/OsmanCagriAtes/YakamozOS/releases).

## YakamozOS 0.2.0

Released 1 January 2027: the new YakamozOS name and logo, and changes to how windows open.

- **New name and logo** across the desktop, the Store, the boot menu and the boot screen.
- **Maximized windows cover the whole screen**, including the top bar.
- **New windows open in the middle** of the screen.

### Getting the update

- **On 0.1.1** you do not have to do anything: the update installs by itself within about a day. To get it at once, open **Mağaza → Güncellemeler**, or run `babelos-update` in a terminal.
- **On 0.1.0**, update once by hand: open **Mağaza → Güncellemeler**, press **Güncellemeleri denetle** and enter your password, then press **Tümünü güncelle**.

Sign out and in again (or restart) afterwards. A live USB session is not updated.

The installer image is still 0.1.0: a new installation starts with the earlier name until you update it once by hand as above. The new blue installer screens are not in that image.

### Signature

Updates are signed, and YakamozOS accepts only packages signed with this key:

```
BACF 1CA1 5434 5E9B 3C7F  ADF8 621D 061E 1040 5F2A
```

