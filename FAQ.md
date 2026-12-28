# Preguntas frecuentes

[English](en/FAQ.md)

**¿Incluye el juego?**
No. Tienes que aportar los archivos de una copia legítima. No pidas ni compartas enlaces en los avisos de fallos.

**¿Sirve cualquier versión para Android?**
No. Solo está preparada la 1.5.2 que describe [INSTALLATION.md](INSTALLATION.md). El port la reconoce por su huella; con otra no aplica sus correcciones y puede no arrancar.

**¿Modifica mis archivos del juego?**
No. Las correcciones se montan en la memoria al arrancar.

**Se cierra al abrir. ¿Qué miro?**
1. Que `kubridge.skprx` esté en `*KERNEL` y hayas reiniciado.
2. Que exista `ur0:data/libshacccg.suprx`.
3. Que los dos archivos grandes se llamen `libmono_real.so` y `libunity_real.so`.
4. Que el homebrew no seguro esté activado.

**¿Por qué tarda tanto la primera vez?**
La consola prepara los gráficos y los guarda en `shcache/`. Las siguientes cargas aprovechan ese trabajo.

**Los gráficos se ven mal después de actualizar.**
Cierra el juego, renombra `ux0:data/avpe_evolution/shcache` y vuelve a abrirlo. La carpeta se crea de nuevo.

**¿Hace falta subir la CPU a 500 MHz?**
No. El port está ajustado para 444 MHz. Si usas un complemento externo, no toca su frecuencia.

**¿Puedo comprar con dinero real?**
No. La tienda usa los puntos que ganas jugando.

**¿Por qué aparece «AVPE» en algún menú y en la carpeta de datos?**
Es el nombre técnico anterior del port. Se conserva en el programa y en `ux0:data/avpe_evolution/` para no afectar a las partidas ni a los ajustes.

**¿Funciona en PS TV?**
No se ha comprobado.

## Limitaciones conocidas

- Llegar al menú puede llevar más de un minuto.
- En combates con muchos enemigos los FPS bajan, también con el selector en 60.
- Al aparecer un encuentro nuevo puede haber un tirón breve.
- Los logros se muestran dentro del juego. No hay conexión con servicios en línea.
- La calidad alta del original estaba pensada para otros equipos y no se ofrece.
- La configuración de referencia es calidad media con sangre.
