# Proyecto no oficial y copia legítima del juego

[English](en/DISCLAIMER.md)

## Proyecto no oficial

AVPEE By Zeus es un proyecto independiente y gratuito para PS Vita, hecho por un aficionado. No es un producto oficial.

No está relacionado con 20th Century Studios, The Walt Disney Company, Angry Mob Games, Unity Technologies, Google ni Sony Interactive Entertainment. Ninguna de esas empresas lo patrocina ni lo ha aprobado.

## Necesitas tu copia del juego

- El port **no distribuye el juego**: ni el APK, ni sus datos, bibliotecas, gráficos o sonidos. Sin los archivos de tu propia copia legítima de *AVP: Evolution* para Android, no funciona.
- Aquí no se indica dónde descargar esos archivos.
- El port lee tus archivos y no los modifica. Las correcciones se montan en la memoria de la consola al arrancar.
- Los avisos que pidan o enlacen archivos del juego se cerrarán.

## Qué datos del original incluye el programa

Para reconocer la versión exacta y conectarse a ella, el programa compilado contiene información obtenida al estudiar el juego:

- Tres secuencias literales de 32 bytes y otra de 24 de `libunity.so`. Sirven como firmas para comprobar la versión.
- Direcciones, posiciones y nombres internos que necesita para enlazarse con el juego.
- Unas 400 instrucciones sueltas de 4 bytes de `libunity.so`, cada una con su posición. Sirven para comprobar los puntos de conexión y de medición.
- Algunas secuencias cortas, de 16 a 26 bytes, que coinciden con las bibliotecas del juego y son habituales en código compilado.
- Instrucciones para montar siete versiones corregidas de seis métodos. El código original de esos métodos lo aporta tu copia.

También incluye funciones propias que reproducen el resultado de algunas funciones de Unity. Se escribieron estudiando su código compilado, y varias siguen de cerca el orden de sus operaciones para dar el mismo resultado.

## Derechos del juego

Según los créditos del propio juego:

| Parte | Titular que figura |
|---|---|
| Programa del juego | © 2013 Angry Mob Games |
| Elementos de *Alien* y *Predator* | © 2013 Twentieth Century Fox Film Corporation, hoy 20th Century Studios |
| Publicación original | Fox Digital Entertainment |

## Marcas

*Aliens*, *Alien*, *Predator*, *Aliens vs. Predator* y *AVP: Evolution* pertenecen a sus titulares. PlayStation y PS Vita son marcas de Sony Interactive Entertainment. Unity es una marca de Unity Technologies y Android, de Google LLC.

Se citan solo para decir con qué juego y con qué consola es compatible el port.

## Contacto para titulares

Si eres titular de algún derecho y ves un problema, abre un aviso en este repositorio. Se atenderá con prioridad.
