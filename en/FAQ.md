# Frequently asked questions

[Español](../FAQ.md)

**Does it include the game?**
No. You must provide the files of a legitimate copy. Do not ask for or share links in bug reports.

**Does any Android version work?**
No. Only version 1.5.2, as described in [INSTALLATION.md](INSTALLATION.md), is supported. The port recognises it by its hash; with another one it does not apply its fixes and may not start.

**Does it modify my game files?**
No. The fixes are built in memory at start-up.

**It closes when I open it. What should I check?**
1. `kubridge.skprx` is under `*KERNEL` and you have restarted.
2. `ur0:data/libshacccg.suprx` exists.
3. The two large files are named `libmono_real.so` and `libunity_real.so`.
4. Unsafe homebrew is enabled.

**Why is the first time so slow?**
The console prepares the graphics and stores them in `shcache/`. Later loads reuse that work.

**Graphics look wrong after an update.**
Close the game, rename `ux0:data/avpe_evolution/shcache` and open it again. The folder is created again.

**Do I need to raise the CPU to 500 MHz?**
No. The port is tuned for 444 MHz. If you use an external plugin, its frequency is left alone.

**Can I buy things with real money?**
No. The store uses the points you earn by playing.

**Why does "AVPE" appear in a menu and in the data folder?**
It is the port's earlier technical name. It is kept in the program and in `ux0:data/avpe_evolution/` so that saves and settings are not affected.

**Does it work on PS TV?**
It has not been tested.

## Known limitations

- Reaching the menu can take more than a minute.
- FPS drop in fights with many enemies, also with the selector at 60.
- There can be a short stutter when a new encounter starts.
- Achievements are shown inside the game. There is no connection to online services.
- The original high quality mode was meant for other devices and is not offered.
- The reference configuration is medium quality with blood.
