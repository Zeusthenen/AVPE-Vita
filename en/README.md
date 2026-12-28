# AVPEE for PS Vita

![AVPEE — Port By Zeus](../assets/livearea/pic0.png)

> **Status: private v1.0 release preparation.** The candidate with the new artwork passed an extended functional PS Vita test: 52,935 frames, approximately 29 minutes, levels from both campaigns, the 30/60 FPS selector, 27 successful save writes and a clean exit. The relink kit also passed its functional tests. The renamed AVPEE VPK also passed a functional test of 7,228 frames, with two FPS changes and a clean exit. Final attachments and documentation are awaiting synchronization. No public download has been authorised; legal questions and final authorisation remain pending.

**Version 1.0 · Port by Zeus** · [Español](../README.md)

AVPEE lets you play the Android version of *AVP: Evolution* on PS Vita. It loads the files of your own copy of the game and adapts them to the console.

> **Unofficial project.** Independent, free and made by a fan. It is not affiliated with, sponsored by or endorsed by the owners of the game or Sony. See [DISCLAIMER.md](DISCLAIMER.md).
>
> **You need your own legitimate copy of the game.** None of its files are distributed here, and requests for them will not be answered.

## What it offers

- Both campaigns, Alien and Predator, with their upgrades and in-game store.
- The console's physical controls.
- A 30 or 60 FPS selector that works without leaving the game.
- The original game's graphics quality and blood options.
- Saves and settings in their own folder, kept when you update.
- Stability and collision fixes in several levels.

Real-money purchases are not available.

## Requirements

| What | Where |
|---|---|
| PS Vita with HENkaku or Ensō, and unsafe homebrew enabled | — |
| `kubridge.skprx`, an external kernel plugin | [bythos14's repository](https://github.com/bythos14/kubridge) |
| `libshacccg.suprx` in `ur0:data/` | Obtained from your own console |
| Your copy of *AVP: Evolution* for Android, version **1.5.2** | See [INSTALLATION.md](INSTALLATION.md) |
| About 1.1 GB of free space | — |

None of these items is distributed here.

## Getting started

1. Prepare your game files as described in [INSTALLATION.md](INSTALLATION.md).
2. Install `AVPEE_By_Zeus_v1.0.vpk` with VitaShell.
3. Open the game. The first start is the slowest, because it builds graphics data that is then kept.

## 30 / 60 FPS selector

Hold **SELECT** and press **L** and **R** together. Choose with up and down, apply with **X** and close with **O**. Your choice is saved.

- **30 FPS:** steadier pace in busy fights.
- **60 FPS:** smoother in quiet areas; it can drop when there are many enemies.

The selector sets a maximum. It does not guarantee that the game always reaches it.

## Recommended settings

**Medium** quality with **blood** enabled. The port starts at 444 MHz CPU and 222 MHz GPU. If an external plugin has already set 500 MHz, that is respected.

## Documentation

| Document | Contents |
|---|---|
| [INSTALLATION.md](INSTALLATION.md) | Installing, updating and backing up |
| [FAQ.md](FAQ.md) | Frequent questions and known limitations |
| [REPORTING_BUGS.md](REPORTING_BUGS.md) | How to report a problem |
| [CHANGELOG.md](CHANGELOG.md) | Changes |
| [DISCLAIMER.md](DISCLAIMER.md) | Unofficial project and legitimate copy |
| [CREDITS.md](../CREDITS.md) | Credits |
| [LICENSE.md](LICENSE.md) | Personal use licence |
| [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md) | Third-party software |
| [RELINK.md](RELINK.md) | Replacing the LGPL libraries |

## Thanks

Thank you to all the developers whose tools and libraries make this port possible, and especially to the PS Vita community. They are listed in [CREDITS.md](../CREDITS.md).

## Dedication

> I dedicate this project to my two children, to my Telegram community and to the Facebook group PS Vita Gamers Latinoamérica. With affection, Zeus.

---

"Aliens vs. Predator", "Alien" and "Predator" are trademarks of their owners. PlayStation and PS Vita are trademarks of Sony Interactive Entertainment. They are named only to state what the port is compatible with.
