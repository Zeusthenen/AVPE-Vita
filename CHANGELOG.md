# Cambios

[English](en/CHANGELOG.md)

## 1.0

Primera versión.

**Nombre**
- El port se llama AVPEE. El `TITLE_ID`, la carpeta de datos, las partidas y los ajustes no cambian.

**Juego**
- Campañas de Alien y Predator, tienda interna, mejoras y puntos de control.
- Corregidos los atravesamientos de paredes y suelos conocidos y el bloqueo en un ascensor de la campaña de Predator.
- Partidas y ajustes en `ux0:data/avpe_evolution/`.

**Rendimiento y estabilidad**
- Selector de 30 / 60 FPS con ajuste guardado.
- Caché de gráficos para acortar las cargas.
- Optimizaciones de visibilidad, dibujo, animación y memoria.
- Protecciones de memoria para sesiones largas.
- Frecuencias de 444 / 222 / 222 / 166 MHz al arrancar, respetando un complemento externo.

**Cambios de licencias respecto a las versiones privadas**
- Zeus GLSL Preprocessor sustituye a un componente GPL.
- vitaShaRK se compila sin SceShaccCgExt.
- Las correcciones del código del juego se montan en la consola con la copia del usuario. El programa no incluye esos métodos. Sí incluye datos breves para reconocer la versión: ver [DISCLAIMER.md](DISCLAIMER.md).
- Imágenes nuevas para el icono y la LiveArea, sin personajes ni logotipos del juego.
- La VPK incluye los avisos y los textos de licencia en la carpeta `licencias`.
- Se han quitado de la VPK un número de serie y las rutas del PC de compilación.
