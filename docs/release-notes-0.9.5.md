**AInode 0.9.5 for Mac (Apple Silicon), Windows and Linux.** A newer engine. Nothing new to learn.

SHA-256 of each download:
```
(added when the files are final)
```

**Updating:** AInode 0.8.2 and newer install 0.9.5 by themselves at the first quiet moment: nothing downloading, no chat and no panel open. Your models and settings stay, and nothing is downloaded again. The Linux `.deb` asks for your password, as any package does.

## A newer engine
- **AInode now runs upstream BTX's model engine v0.34.19** (before: v0.34.16). Upstream marks v0.34.19 as a pre-release: it is still in review on their side and not on their main branch. They say consensus is unchanged; AInode has no node and no wallet, so that part does not touch it.
- **Why not v0.34.18:** a model host running v0.34.18 made downloads stall, and we reported it (btxchain/btx#1588). v0.34.19 has the fix. We measured it on one busy Mac with a 2.1 GB test file: with v0.34.18 on both sides it was not finished after 5 minutes, with v0.34.19 on both sides it finished in all four runs, in 49 to 130 seconds. No AInode was ever published with v0.34.18.
- **It works with today's model host.** The host runs v0.34.16. AInode 0.9.5's engine fetched a model from it and the file is byte for byte the one in the catalog.

## What leaves your computer
- Nothing new. While AInode is open, the engine still contacts the model host every 5 seconds, as in 0.9.0 to 0.9.4 (`SECURITY.md`). No setting switches that off yet; it is reported upstream (btxchain/btx#946).

## Good to know
- On the Mac the engine is still built by AInode from upstream's source, with the engine's source untouched. Upstream has a Mac file again, but it only starts on macOS 27 and newer. AInode runs on macOS 13 and newer.
- On Windows and Linux the engine is upstream's own file, unmodified. It needs the same systems as before: glibc 2.39 and the C++ library of GCC 14, or newer.
- What the chat models know about BTX is still the v0.34.16 documentation.
- Everything under "Good to know" in the 0.9.4, 0.9.3, 0.9.2 and 0.9.1 notes still holds.
- AInode only downloads. It never serves, pays or earns, and has no wallet.

Feedback: Send feedback in the app, open an issue here, or write in the BTX chat (reach it from @btx_ecosystem).
