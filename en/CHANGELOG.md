# Changelog

[Español](../CHANGELOG.md)

## 1.0

First version.

**Name**
- The port is called AVPEE. The `TITLE_ID`, data folder, saves and settings do not change.

**Game**
- Alien and Predator campaigns, in-game store, upgrades and checkpoints.
- Fixed the known cases of falling through walls and floors, and a lift that blocked progress in the Predator campaign.
- Saves and settings in `ux0:data/avpe_evolution/`.

**Performance and stability**
- 30 / 60 FPS selector with a saved setting.
- Graphics cache for shorter loads.
- Visibility, drawing, animation and memory optimisations.
- Memory protections for long sessions.
- 444 / 222 / 222 / 166 MHz at start-up, respecting an external plugin.

**Licence changes since the private versions**
- Zeus GLSL Preprocessor replaces a GPL component.
- vitaShaRK is built without SceShaccCgExt.
- The fixes to the game's code are built on the console from the user's copy. The program does not include those methods. It does include short data used to recognise the version: see [DISCLAIMER.md](DISCLAIMER.md).
- New images for the icon and the LiveArea, without the game's characters or logos.
- The VPK includes the notices and licence texts in the `licencias` folder.
- A serial number and the folders of the build PC have been removed from the VPK.
