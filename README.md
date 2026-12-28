# AVPEE para PS Vita

![AVPEE — Port By Zeus](assets/livearea/pic0.png)

> **Estado: preparación privada de la v1.0.** La candidata con las nuevas imágenes ha superado una prueba funcional ampliada en PS Vita: 52.935 fotogramas, unos 29 minutos, ambas campañas representadas, selector 30/60, 27 escrituras de partida correctas y cierre limpio. El kit de reenlazado también ha superado sus pruebas funcionales. La VPK AVPEE renombrada también ha superado una prueba funcional de 7.228 fotogramas, con dos cambios de FPS y cierre ordenado. Los adjuntos y documentos definitivos aún están pendientes de sincronización. No hay descarga pública autorizada; quedan cuestiones jurídicas pendientes y la autorización final.

**Versión 1.0 · Port de Zeus** · [English](en/README.md)

AVPEE permite jugar en PS Vita a la versión para Android de *AVP: Evolution*. Carga los archivos de tu propia copia del juego y los adapta a la consola.

> **Proyecto no oficial.** Independiente, gratuito y hecho por un aficionado. No está relacionado con los titulares del juego ni con Sony, y tampoco cuenta con su patrocinio o aprobación. Ver [DISCLAIMER.md](DISCLAIMER.md).
>
> **Necesitas tu propia copia legítima del juego.** Aquí no se distribuye ningún archivo suyo y no se responderán peticiones para conseguirlo.

## Qué ofrece

- Las dos campañas, Alien y Predator, con sus mejoras y su tienda interna.
- Controles físicos de la consola.
- Selector de 30 o 60 FPS sin salir del juego.
- Opciones de calidad gráfica y sangre del juego original.
- Partidas y ajustes en una carpeta propia, que se conservan al actualizar.
- Correcciones de estabilidad y de colisiones en varios niveles.

Las compras con dinero real no están disponibles.

## Requisitos

| Qué | Dónde |
|---|---|
| PS Vita con HENkaku o Ensō y homebrew no seguro activado | — |
| `kubridge.skprx`, complemento de kernel externo | [Repositorio de bythos14](https://github.com/bythos14/kubridge) |
| `libshacccg.suprx` en `ur0:data/` | Se obtiene de tu propia consola |
| Tu copia de *AVP: Evolution* para Android, versión **1.5.2** | Ver [INSTALLATION.md](INSTALLATION.md) |
| Alrededor de 1,1 GB libres | — |

Ninguno de estos elementos se distribuye aquí.

## Empezar

1. Prepara los archivos de tu juego como explica [INSTALLATION.md](INSTALLATION.md).
2. Instala `AVPEE_By_Zeus_v1.0.vpk` con VitaShell.
3. Abre el juego. El primer arranque es el más lento, porque se crean los gráficos que después quedan guardados.

## Selector de 30 / 60 FPS

Mantén **SELECT** y pulsa **L** y **R** a la vez. Elige con arriba y abajo, aplica con **X** y cierra con **O**. La elección se guarda.

- **30 FPS:** ritmo más regular en los combates cargados.
- **60 FPS:** más fluido en zonas tranquilas; puede bajar cuando hay muchos enemigos.

El selector fija un máximo. No garantiza que se alcance siempre.

## Configuración recomendada

Calidad **media** con la **sangre** activada. El port arranca a 444 MHz de CPU y 222 MHz de GPU. Si un complemento externo ya ha puesto 500 MHz, se respeta.

## Documentación

| Documento | Contenido |
|---|---|
| [INSTALLATION.md](INSTALLATION.md) | Instalar, actualizar y hacer copias |
| [FAQ.md](FAQ.md) | Preguntas frecuentes y limitaciones conocidas |
| [REPORTING_BUGS.md](REPORTING_BUGS.md) | Cómo avisar de un fallo |
| [CHANGELOG.md](CHANGELOG.md) | Cambios |
| [DISCLAIMER.md](DISCLAIMER.md) | Proyecto no oficial y copia legítima |
| [CREDITS.md](CREDITS.md) | Créditos |
| [LICENSE.md](LICENSE.md) | Licencia de uso personal |
| [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) | Software de terceros |
| [RELINK.md](RELINK.md) | Cambiar las bibliotecas LGPL |

## Agradecimientos

Gracias a todos los desarrolladores cuyas herramientas y bibliotecas hacen posible este port, en especial a la comunidad de PS Vita. Están en [CREDITS.md](CREDITS.md).

## Dedicatoria

> Dedico este proyecto a mis dos hijos, a mi comunidad de Telegram y al grupo de Facebook PS Vita Gamers Latinoamérica. Con cariño, Zeus.

---

«Aliens vs. Predator», «Alien» y «Predator» son marcas de sus titulares. PlayStation y PS Vita son marcas de Sony Interactive Entertainment. Se citan solo para indicar con qué es compatible el port.
