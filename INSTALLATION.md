# Instalación

[English](en/INSTALLATION.md)

## 1. Prepara la consola

1. Ten HENkaku o Ensō activo. En los ajustes de HENkaku, activa el homebrew no seguro.
2. Instala `kubridge.skprx` desde [su repositorio](https://github.com/bythos14/kubridge). Cópialo en `ur0:tai/` y añade esta línea bajo `*KERNEL` en `ur0:tai/config.txt`:

   ```
   ur0:tai/kubridge.skprx
   ```

3. Comprueba que existe `ur0:data/libshacccg.suprx`. Se extrae de tu propia consola.
4. Reinicia.

## 2. Comprueba tu copia del juego

El port funciona con una versión concreta del juego para Android:

| Dato | Valor |
|---|---|
| Juego | *AVP: Evolution* para Android |
| Versión | **1.5.2** (código interno de Android: 773) |
| Paquete | `com.fde.avpevolution` |
| Bibliotecas | ARM de 32 bits, `armeabi-v7a` |
| Tamaño del APK | 290.536.799 bytes |
| SHA-256 | `496a86b1c49f82b2c55f368670831039e0f401d947f91c3ec8fd9fb3718c432b` |

En Windows puedes ver la huella con `Get-FileHash avpe.apk`. El número de versión no basta: tiene que coincidir la huella. Con otro APK el port no aplica sus correcciones y puede no arrancar.

## 3. Copia los archivos

Un APK es un archivo ZIP: ábrelo en el PC con cualquier descompresor. Crea en la consola la carpeta `ux0:data/avpe_evolution/` y deja dentro esto:

| De tu copia del juego | Nombre en `ux0:data/avpe_evolution/` |
|---|---|
| El APK completo | `avpe.apk` |
| Carpeta `assets/bin/Data/`, con todo su contenido | `Data/` |
| `lib/armeabi-v7a/libmain.so` | `libmain.so` |
| `lib/armeabi-v7a/libmono.so` | `libmono.so` |
| `lib/armeabi-v7a/libunity.so` | `libunity.so` |
| `assets/libs/armeabi-v7a/libmono.so` | `libmono_real.so` |
| `assets/libs/armeabi-v7a/libunity.so` | `libunity_real.so` |

Hay dos `libmono.so` y dos `libunity.so`. Los de `assets/` son los grandes (3,9 y 9,6 MB) y **cambian de nombre**.

## 4. Instala y abre

Instala `AVPE_Evolution_By_Zeus_v1.0.vpk` con VitaShell y acepta los permisos ampliados. El primer arranque es el más lento.

## Actualizar desde una versión anterior

1. Guarda en el PC una copia de `ux0:data/avpe_evolution/saves/` y `config/`.
2. Instala la VPK nueva encima, sin borrar la burbuja. **Si la borras, revisa que la carpeta de datos sigue en su sitio.**

## Qué guarda el port

| Ruta | Contenido |
|---|---|
| `ux0:data/avpe_evolution/saves/avpe_save.dat` | Partida |
| `ux0:data/avpe_evolution/config/avpe_settings.cfg` | Ajuste de 30 / 60 FPS |
| `ux0:data/avpe_evolution/logs/loader_log.txt` | Registro del último arranque |
| `ux0:data/avpe_evolution/shcache/` | Gráficos ya preparados. Se puede borrar: se crea de nuevo |

## Desinstalar

Borra la burbuja. Si no quieres conservar la partida, borra también `ux0:data/avpe_evolution/`.
