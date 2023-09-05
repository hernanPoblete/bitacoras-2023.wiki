# Bitácora 3

Esta semana, tras haber construido nuestro modelo, nos dedicamos a el óptimo funcionamiento del mismo. Esto es, que se pueda moverse, girar y no chocar en el intento.

## ¿Sistemas de coordenadas?¿Qué está pasando?
El primer desafío que surgió al hacer que nuestro robot pudiera moverse, vino de inmediato cuando nos entregaron el script que envía el mensaje para que el robot se mueva. Nadie del equipo pudo entender a simple vista que significaba v y que significaba omega. Tuvimos que realizar un par de testeos manuales para comprender que significan estos parámetros. Eventualmente llegamos a la conclusión de que estos parámetros representaban una velocidad lineal y una angular en un sistema polar 2D. No obstante el sistema con el que estabamos midiendo los inputs era cartesiano. Tuvimos que recurrir a transformaciones de álgebra lineal para traducir el input a un sistema cartesiano.

## Gira por favor.

Resuelto el problema de entendimiento del concepto, empezamos con nuestra primera prueba con el script. Movimos el joystick en el eje x y... ¡Nada! si bien don Dim a Duck no giraba. No conforme con lo anterior se movía considerablemente más lento al intentar girar. Habíamos hecho que la velocidad radial dependa completamente de y, haciendo que el robot no se moviera como queríamos. Tomó varios intentos, un poco de desesperación y ayuda de los ingenieros senior, pero logramos hacer que el robot se movieviera relativamente bien.

Después de testear un poco en un ambiente (no tan) controlado, teníamos el script listo, solo quedaba la prueba de fuego para validar el trabajo realizado.

## ¡Todo menos esto por favor! ¡No puedo ni con un auto normal!

La prueba de calidad para el script consistía en hacer que el robot recorriera una pista y se detuviera cuando le pidieramos (tan obediente que es nuestro querido. ¿Cómo no amarlo?). Todo bien hasta ahí, pero quedaba una última cosa por hacer.

![Estacionarse en paralelo](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fi.imgflip.com%2F8hyf5.jpg&f=1&nofb=1&ipt=7f7bee024c544aefe1e2649e2a4f2fd39cd9ae15310cadc7445dd4a5cf917429&ipo=images)

Estacionarse en paralelo. Es un desafío que cualquier persona que maneje un vehículo motorizado conoce y (con una clara y justa razón) le teme. Yo no fuí la excepción, pero un compañero de equipo un poco más valiente y hábil, lo logró. Sorprendentemente lo logró. Quedé sorprendido durante el resto del trabajo, pero lo habíamos logrado. Don Dim a Duck podía estacionarse en paralelo y nosotros habíamos logrado un día más no quedar desempleados en Duckietown.

![MFW](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Ftse4.mm.bing.net%2Fth%3Fid%3DOIP.hZ-_h8WOF6-rNen5sJf7eAAAAA%26pid%3DApi&f=1&ipt=f91554a16ab01cb4cc8ec5097438705a3c1ed4a400dc3c8e67aa07f65f1e755c&ipo=images)