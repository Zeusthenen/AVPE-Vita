# Installation

[Español](../INSTALLATION.md)

## 1. Prepare the console

1. Have HENkaku or Ensō active. In HENkaku Settings, enable unsafe homebrew.
2. Install `kubridge.skprx` from [its repository](https://github.com/bythos14/kubridge). Copy it to `ur0:tai/` and add this line under `*KERNEL` in `ur0:tai/config.txt`:

   ```
   ur0:tai/kubridge.skprx
   ```

3. Check that `ur0:data/libshacccg.suprx` exists. It is extracted from your own console.
4. Restart.

## 2. Check your copy of the game

The port works with one specific Android version of the game:

| Item | Value |
|---|---|
| Game | *AVP: Evolution* for Android |
| Version | **1.5.2** (Android internal code: 773) |
| Package | `com.fde.avpevolution` |
| Libraries | 32-bit ARM, `armeabi-v7a` |
| APK size | 290,536,799 bytes |
| SHA-256 | `496a86b1c49f82b2c55f368670831039e0f401d947f91c3ec8fd9fb3718c432b` |

On Windows you can see the hash with `Get-FileHash avpe.apk`. The version number is not enough: the hash must match. With a different APK the port does not apply its fixes and may not start.

## 3. Copy the files

An APK is a ZIP file: open it on your PC with any archive tool. Create the folder `ux0:data/avpe_evolution/` on the console and place this inside:

| From your copy of the game | Name in `ux0:data/avpe_evolution/` |
|---|---|
| The whole APK | `avpe.apk` |
| Folder `assets/bin/Data/`, with everything in it | `Data/` |
| `lib/armeabi-v7a/libmain.so` | `libmain.so` |
| `lib/armeabi-v7a/libmono.so` | `libmono.so` |
| `lib/armeabi-v7a/libunity.so` | `libunity.so` |
| `assets/libs/armeabi-v7a/libmono.so` | `libmono_real.so` |
| `assets/libs/armeabi-v7a/libunity.so` | `libunity_real.so` |

There are two `libmono.so` and two `libunity.so`. The ones in `assets/` are the large ones (3.9 and 9.6 MB) and **must be renamed**.

## 4. Install and open

Install `AVPE_Evolution_By_Zeus_v1.0.vpk` with VitaShell and accept the extended permissions. The first start is the slowest.

## Updating from an earlier version

1. Back up `ux0:data/avpe_evolution/saves/` and `config/` on your PC.
2. Install the new VPK on top, without deleting the bubble. **If you delete it, check that the data folder is still there.**

## What the port stores

| Path | Contents |
|---|---|
| `ux0:data/avpe_evolution/saves/avpe_save.dat` | Save data |
| `ux0:data/avpe_evolution/config/avpe_settings.cfg` | 30 / 60 FPS setting |
| `ux0:data/avpe_evolution/logs/loader_log.txt` | Log of the last start |
| `ux0:data/avpe_evolution/shcache/` | Prepared graphics data. It can be deleted: it is built again |

## Uninstalling

Delete the bubble. If you do not want to keep your progress, also delete `ux0:data/avpe_evolution/`.
