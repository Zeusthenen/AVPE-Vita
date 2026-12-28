# Cambiar las bibliotecas LGPL y volver a enlazar

[English](en/RELINK.md)

La LGPL te da derecho a usar el port con tus propias versiones de vitaGL, vitaShaRK, pthread-embedded, libsndfile, LAME y mpg123. Para eso se publican dos carpetas en `AVPE_Evolution_v1.0_LGPL_kit.zip`:

| Carpeta | Contenido |
|---|---|
| `fuentes_lgpl/` | Fuentes exactas de las seis bibliotecas y sus cambios |
| `kit_reenlazado/` | El programa compilado en objetos, las bibliotecas y el guion |

## Qué necesitas

- Linux, WSL o MSYS2, con `bash`, `make`, `cmake`, `tar`, `bzip2`, `xz` y `patch` o `git`.
- [VitaSDK](https://vitasdk.org) con GCC 15.2.0. La versión usada es la del 25-04-2026. Otra más reciente puede dar un resultado distinto y no se ha probado.
- Los paquetes de VitaSDK `kubridge` y `taihen`: `vdpm kubridge` y `vdpm taihen`. Las demás bibliotecas van en el kit.
- Solo para recompilar libsndfile: `vdpm flac lame libogg libvorbis mpg123 opus`. Sin ellos se quedaría sin esos formatos, y el guion se detiene.
- La variable `VITASDK` con la ruta de tu instalación. Si no existe, se usa `/usr/local/vitasdk`.

## Pasos

1. Descomprime el kit en una ruta sin espacios y conserva juntas las dos carpetas.
2. Haz tus cambios en `fuentes_lgpl/`, o sustituye el `.a` correspondiente en `kit_reenlazado/lib/`.
3. Ejecuta:

   ```
   bash kit_reenlazado/reenlazar.sh
   ```

   Compila vitaGL y vitaShaRK, enlaza y deja `eboot.bin` en `kit_reenlazado/salida/`.

4. Sustituye `eboot.bin` dentro de una copia de la VPK, que es un archivo ZIP, e instálala.

Para usar otra carpeta de vitaGL o de vitaShaRK, pásalas como primer y segundo argumento del guion.

Las otras cuatro se compilan con otro guion, que deja el `.a` en `kit_reenlazado/lib/`. Ejecútalo antes de `reenlazar.sh`:

```
bash kit_reenlazado/compilar_bibliotecas.sh pthread
```

Cambia `pthread` por `mpg123`, `sndfile` o `lame`. Como segundo argumento acepta la ruta completa de tu carpeta de fuentes modificadas. En el caso de mpg123, parte de una copia que ya tenga aplicado `fuentes_lgpl/mpg123_vitasdk.patch`.

## Qué puede cambiar

El ejecutable resultante puede tener otra huella aunque no cambies nada, porque el enlazador ordena algunos saltos según el nombre de los ficheros. Un ejecutable modificado no tiene soporte.

Las bibliotecas de `kit_reenlazado/lib/` son las del programa publicado. VitaSDK compiló mpg123, libsndfile y LAME con GCC 10.3.0. Si las recompilas con GCC 15.2.0, el código generado cambia de tamaño aunque la fuente sea la misma.
