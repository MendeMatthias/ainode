**AInode 0.9.4 for Mac (Apple Silicon), Windows and Linux.** One fix, for the Linux `.deb`. Nothing new to learn.

SHA-256 of each download:
```
956be28b44aa6696e753b56da54ff5b7bf8145b1c56bb3c6bde2c649f66e402d  AInode-0.9.4.dmg
48941ecdec5c3c5009f41cd69435c971b7396544626439a611acfe46414a7521  AInode_0.9.4_aarch64.app.tar.gz
8a775d5c428c1ceafb0ad85eb9a88a156e20735d671288d93e8e0deb30033e85  AInode_0.9.4_x64-setup.exe
3e531daf1f2f734ca8a1212e0c8f940e174d05bfd0bc5cd81fa3dd95a67c5b6d  AInode_0.9.4_amd64.deb
320a8c9213200f91bbd3a632776debe2b1c735d993257710512486a6e1e018e7  AInode_0.9.4_amd64.AppImage
```

**Updating:** AInode 0.8.2 and newer install 0.9.4 by themselves at the first quiet moment: nothing downloading, no chat and no panel open. Your models and settings stay. The Linux `.deb` asks for your password, as any package does.

## Fixed
- **Linux `.deb`: an update could stop halfway when nobody was reading AInode's output.** The system's package tool inherits AInode's output. Where that output was a pipe whose reader had gone, the tool was ended at its first line, and the package was left half installed. AInode then said "The update could not be installed". This happens when AInode was started under WSL with `wslg.exe ... -- setsid ainode`, or from a terminal that was closed afterwards. Before an install, AInode now points an output nobody reads at `/dev/null`. A start from a normal desktop was not affected, nor were the AppImage, Windows or the Mac.
- **The message after a failed `.deb` install said "AInode is unchanged".** That is not sure when the package tool stopped halfway. It now says that the package may be left half installed, and to install the `.deb` again if AInode does not start next time.

## Good to know
- **This one update is still installed by the older version.** On a `.deb` install whose output nobody reads (see above), the update from 0.9.3 to 0.9.4 can fail the same way. In our test the Restart click then did nothing: AInode stayed open on 0.9.3 and the bar kept offering the update. If that happens: download `AInode_0.9.4_amd64.deb` here and install it by hand (`sudo dpkg -i AInode_0.9.4_amd64.deb`). From 0.9.4 on it does not happen.
- Nothing changes in what leaves your computer.
- Everything under "Good to know" in the 0.9.3, 0.9.2 and 0.9.1 notes still holds. The engine is the same: upstream BTX `btx-modeld` v0.34.16, on the Mac built by AInode from upstream's source, on Windows and Linux upstream's own file.
- AInode only downloads. It never serves, pays or earns, and has no wallet.

Feedback: Send feedback in the app, open an issue here, or write in the BTX chat (reach it from @btx_ecosystem).
