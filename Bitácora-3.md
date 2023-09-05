# Bitácora 3

Esta semana, tras haber construido nuestro modelo, nos dedicamos a el óptimo funcionamiento del mismo. Esto es, que se pueda moverse, girar y no chocar en el intento.

## ¿Sistemas de coordenadas?¿Qué está pasando?
El primer desafío que surgió al hacer que nuestro robot pudiera moverse, vino de inmediato cuando nos entregaron el script que envía el mensaje para que el robot se mueva. Nadie del equipo pudo entender a simple vista que significaba v y que significaba omega. Tuvimos que realizar un par de testeos manuales para comprender que significan estos parámetros. Eventualmente llegamos a la conclusión de que estos parámetros representaban una velocidad lineal y una angular en un sistema polar 2D. No obstante el sistema con el que estabamos midiendo los inputs era cartesiano. Tuvimos que recurrir a transformaciones de álgebra lineal para traducir el input a un sistema cartesiano.

## Gira por favor.

