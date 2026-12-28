# Software de terceros / Third-party software

**ES.** Estas son las piezas de otros autores que contiene el programa. Los avisos literales están en [licencias/THIRD_PARTY_NOTICES.txt](licencias/THIRD_PARTY_NOTICES.txt) y los textos completos de las licencias, en la carpeta `licencias/`. Todo ello va también dentro de la VPK.

**EN.** These are the parts of the program written by other authors. The literal notices are in [licencias/THIRD_PARTY_NOTICES.txt](licencias/THIRD_PARTY_NOTICES.txt) and the full licence texts are in the `licencias/` folder. All of it is also inside the VPK.

vitaGL, vitaShaRK, pthread-embedded, libsndfile, LAME, mpg123: GNU LGPL. [Cómo cambiarlas](RELINK.md) / [How to replace them](en/RELINK.md).

**¿Modificado?** dice quién cambió el código original: Zeus (Sí), vitaGL o VitaSDK. / ***Modified?*** *says who changed the original code: Zeus (Yes), vitaGL or VitaSDK.*

| Componente / Component | Versión / Version | Autores / Authors | Origen / Source | Licencia / Licence | ¿Modificado? / Modified? |
|---|---|---|---|---|---|
| vitaGL | c5d2ad6 + 8476e0c + cambios de Zeus / changes by Zeus | Rinnegatamante & colaboradores / and contributors | [enlace / link](https://github.com/Rinnegatamante/vitaGL) | LGPL-3.0 | Sí / Yes |
| Zeus GLSL Preprocessor (avpe_glslpp, en / in vitaGL) | 1.0 | Zeus | kit LGPL / LGPL kit | ISC | Sí / Yes |
| cabecera paramquery (en / in vitaGL) | — | SonicMastr | [enlace / link](https://github.com/SonicMastr/Pigs-In-A-Blanket) | LGPL-3.0 | No |
| ATITC (en / in vitaGL) | 2010-2014 | cocos2d-x.org, Chukong | [enlace / link](http://www.cocos2d-x.org) | MIT | vitaGL |
| EAC/ETC2 detex (en / in vitaGL) | 2015 | Harm Hanemaaijer | — | ISC | vitaGL |
| ETC1 (en / in vitaGL) | 2009 | Google Inc. | — | Apache-2.0 | vitaGL |
| stb_dxt 1.09 (en / in vitaGL) | 1.09 | Fabian Giesen, Sean Barrett | [enlace / link](https://github.com/nothings/stb) | MIT / dominio público · public domain | vitaGL |
| xxHash (en / in vitaGL) | 2012-2023 | Yann Collet | [enlace / link](https://github.com/Cyan4973/xxHash) | BSD-2 | vitaGL |
| texture_swizzler (en / in vitaGL) | — | Bythos (vitaGL PR 89) | [enlace / link](https://github.com/Rinnegatamante/vitaGL/pull/89) | LGPL-3.0 (vitaGL) | No |
| vitaShaRK | 5d99fe8 (2023-04-01) | Rinnegatamante | [enlace / link](https://github.com/Rinnegatamante/vitaShaRK) | LGPL-3.0 | No |
| pthread-embedded | 63e1cd9 | J. E. Bossom, Pthreads-win32, J. Schmidlapp, Davee | [enlace / link](https://github.com/vitasdk/pthread-embedded) | LGPL-2.1 (+ MIT parte de Vita / Vita part) | No |
| libsndfile | 1.2.2 | Erik de Castro Lopo & colaboradores / and contributors | [enlace / link](https://github.com/libsndfile/libsndfile) | LGPL-2.1+ | No |
| GSM 06.10 (en / in libsndfile) | — | J. Degener, C. Bormann, TU Berlin | — | TU Berlin (permisiva / permissive) | No |
| G.72x (en / in libsndfile) | — | Sun Microsystems | — | Sun (permisiva / permissive) | No |
| ALAC (en / in libsndfile) | — | Apple Inc. | — | Apache-2.0 | No |
| LAME | 3.100 | The LAME Project | [enlace / link](https://lame.sourceforge.io) | LGPL-2.0+ | No |
| mpg123 | 1.33.4 | Michael Hipp, Thomas Orgis & colaboradores / and contributors | [enlace / link](https://mpg123.de) | LGPL-2.1 | VitaSDK |
| OpenSLES para Vita | b6cf949 (23-04-2026) | AOSP, Khronos; port: frangarcj, Rinnegatamante, Alessio Tosto, Ivan Epifanov | [enlace / link](https://github.com/frangarcj/opensles) | Apache-2.0 (AOSP, port) + Khronos (permisiva / permissive) | No |
| Opus | 1.6.1 | Xiph.Org, Skype, Microsoft & otros / and others | [enlace / link](https://opus-codec.org) | BSD-3 | No |
| Ogg | 1.3.6 | Xiph.Org | [enlace / link](https://xiph.org) | BSD-3 | No |
| Vorbis | 1.3.7 | Xiph.Org | [enlace / link](https://xiph.org) | BSD-3 | No |
| FLAC | 1.3.4 | Josh Coalson, Xiph.Org | [enlace / link](https://xiph.org/flac) | BSD-3 | No |
| zlib | 1.3.2 | Jean-loup Gailly, Mark Adler | [enlace / link](https://zlib.net) | Zlib | No |
| math-neon | 0faab81 (05-07-2020) | Lachlan Tychsen-Smith | [enlace / link](https://github.com/Rinnegatamante/math-neon) | MIT | No |
| newlib (libc & libm) | c1bd5fc | Red Hat, UC Berkeley & otros / and others | [enlace / link](https://github.com/vitasdk/newlib) | Varias permisivas / several permissive (COPYING.NEWLIB) | No |
| libstdc++ & libgcc | GCC 15.2.0 | Free Software Foundation | [enlace / link](https://gcc.gnu.org) | GPL-3.0 + GCC Runtime Library Exception 3.1 | No |
| vita-headers (stubs) | de02de2 | Colaboradores de / contributors to VitaSDK | [enlace / link](https://github.com/vitasdk/vita-headers) | MIT | No |
| taiHEN (stubs) | 0.11 | Yifan Lu | [enlace / link](https://github.com/yifanlu/taiHEN) | MIT | No |
| kubridge (stubs) | interfaz de / interface of bythos14 a4ef20f–417ddde | TheOfficialFloW; fork: bythos14 | [enlace / link](https://github.com/bythos14/kubridge) | Sin licencia publicada; no se incluye / No published licence; not included | No |
| soloader-boilerplate | 80e9b36 (11-08-2025) + cambios de Zeus / changes by Zeus | Andy Nguyen, Rinnegatamante, Volodymyr Atamanenko, GrapheneCt, fgsfds, Ellie J Turner | [enlace / link](https://github.com/v-atamanenko/soloader-boilerplate) | MIT | Sí / Yes |
| so_util | copia del cargador base / copy from the loader base + cambios de Zeus / changes by Zeus | Andy Nguyen | [enlace / link](https://github.com/Rinnegatamante/so_util) | MIT | Sí / Yes |
| FalsoJNI | adb0744 (11-08-2025) + cambios de Zeus / changes by Zeus | Volodymyr Atamanenko | [enlace / link](https://github.com/v-atamanenko/FalsoJNI) | MIT; partes / parts AOSP: Apache-2.0 | Sí / Yes |
| y2038 time64 | 2007-2008 | Michael G Schwern | [enlace / link](https://github.com/evalEmpire/y2038) | MIT | No |
| _errno_bionic.h | 2008 | AOSP | [enlace / link](https://android.googlesource.com/platform/bionic/) | BSD-2 | No |
| sha1 | — | Brad Conte | [enlace / link](https://github.com/B-Con/crypto-algorithms) | Dominio público / public domain | No |
| _ctype.c | — | J.T. Conklin (NetBSD) | — | Dominio público / public domain | No |
| elf.h | 1995-2018 | Free Software Foundation (glibc) | — | LGPL-2.1+ | No |
| Aileron (tipografía / typeface) | Regular | Sora Sagano | [enlace / link](https://dotcolon.net/font/aileron) | CC0 | Sí / Yes |

kubridge no se incluye: lo instala cada usuario desde [su repositorio](https://github.com/bythos14/kubridge). / *kubridge is not included: each user installs it from [its repository](https://github.com/bythos14/kubridge).*
