# Replacing the LGPL libraries and relinking

[Español](../RELINK.md)

The LGPL gives you the right to use the port with your own versions of vitaGL, vitaShaRK, pthread-embedded, libsndfile, LAME and mpg123. For that purpose, `AVPE_Evolution_v1.0_LGPL_kit.zip` contains two folders:

| Folder | Contents |
|---|---|
| `fuentes_lgpl/` | Exact sources of the six libraries and their changes |
| `kit_reenlazado/` | The program as compiled objects, the libraries and the script |

## What you need

- Linux, WSL or MSYS2, with `bash`, `make`, `cmake`, `tar`, `bzip2`, `xz`, and either `patch` or `git`.
- [VitaSDK](https://vitasdk.org) with GCC 15.2.0. The version used is the one from 2026-04-25. A newer one may give a different result and has not been tested.
- The VitaSDK packages `kubridge` and `taihen`: `vdpm kubridge` and `vdpm taihen`. The remaining libraries are in the kit.
- Only to rebuild libsndfile: `vdpm flac lame libogg libvorbis mpg123 opus`. Without them it would lose those formats, so the script stops.
- The `VITASDK` variable set to your installation path. If it is not set, `/usr/local/vitasdk` is used.

## Steps

1. Unpack the kit in a path without spaces and keep both folders together.
2. Make your changes in `fuentes_lgpl/`, or replace the matching `.a` file in `kit_reenlazado/lib/`.
3. Run:

   ```
   bash kit_reenlazado/reenlazar.sh
   ```

   It builds vitaGL and vitaShaRK, links and leaves `eboot.bin` in `kit_reenlazado/salida/`.

4. Replace `eboot.bin` inside a copy of the VPK, which is a ZIP file, and install it.

To use another vitaGL or vitaShaRK folder, pass them as the first and second arguments of the script.

The other four are built with a different script, which puts the `.a` file in `kit_reenlazado/lib/`. Run it before `reenlazar.sh`:

```
bash kit_reenlazado/compilar_bibliotecas.sh pthread
```

Replace `pthread` with `mpg123`, `sndfile` or `lame`. The second argument can be the full path of your folder with modified sources. For mpg123, start from a copy that already has `fuentes_lgpl/mpg123_vitasdk.patch` applied.

## What may differ

The resulting executable may have a different hash even if you change nothing, because the linker orders some jumps by file name. Modified executables are not supported.

The libraries in `kit_reenlazado/lib/` are the ones in the published program. VitaSDK built mpg123, libsndfile and LAME with GCC 10.3.0. If you rebuild them with GCC 15.2.0, the size of the generated code changes even with the same source.
