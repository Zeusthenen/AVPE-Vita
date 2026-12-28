# Unofficial project and legitimate copy of the game

[Español](../DISCLAIMER.md)

## Unofficial project

AVPEE By Zeus is an independent, free project for PS Vita, made by a fan. It is not an official product.

It is not affiliated with 20th Century Studios, The Walt Disney Company, Angry Mob Games, Unity Technologies, Google or Sony Interactive Entertainment. None of those companies sponsors it or has approved it.

## You need your own copy of the game

- The port **does not distribute the game**: not its APK, data, libraries, artwork or sound. It does not work without the files of your own legitimate copy of *AVP: Evolution* for Android.
- There are no directions here for downloading those files.
- The port reads your files and does not modify them. The fixes are built in the console's memory at start-up.
- Issues that ask for or link to game files will be closed.

## What data from the original the program includes

To recognise the exact version and connect to it, the compiled program contains information obtained by studying the game:

- Three literal 32-byte sequences and one of 24 bytes from `libunity.so`. They are signatures used to check the version.
- Addresses, offsets and internal names that it needs to link to the game.
- About 400 single 4-byte instructions from `libunity.so`, each with its position. They are used to check the connection and measurement points.
- Some short sequences, 16 to 26 bytes long, that match the game's libraries and are common in compiled code.
- Instructions for building seven corrected versions of six methods. The original code of those methods comes from your copy.

It also includes its own functions that reproduce the result of some Unity functions. They were written by studying the compiled code, and several follow the order of its operations closely in order to give the same result.

## Rights in the game

According to the game's own credits:

| Part | Owner named |
|---|---|
| Game software | © 2013 Angry Mob Games |
| *Alien* and *Predator* elements | © 2013 Twentieth Century Fox Film Corporation, now 20th Century Studios |
| Original publisher | Fox Digital Entertainment |

## Trademarks

*Aliens*, *Alien*, *Predator*, *Aliens vs. Predator* and *AVP: Evolution* belong to their owners. PlayStation and PS Vita are trademarks of Sony Interactive Entertainment. Unity is a trademark of Unity Technologies, and Android of Google LLC.

They are named only to state which game and which console the port is compatible with.

## Contact for rights holders

If you own any rights and see a problem, open an issue in this repository. It will be handled as a priority.
