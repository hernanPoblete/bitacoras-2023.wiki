# Bitácora 3

Esta semana, es la última que vamos a trabajar con el duckiebot. Finalmente, después de arduas semanas de trabajo, Duck-dim-a-duck está listo para volar (rodar) de manera (cuasi) segura.

## Patito autónomo

La misión de esta semana (y como extensión de la anterior) es implementar un sistema de autonomía paralela de nivel 3. Para ello, utilizaremos datos ya entrenados (cortesía de nuestra maravillosa empresa) para detectar patos desde un duckiebot. 

Lo primero que se requiere es transformar la imagen captada por la cámara a tonos de gris. Esto se logra de manera similar a la que lo hicimos la primera vez que empezamos a detectar patos, solamente cambiando el parámetro de base de colores. Una cambiada la imagen a esta base, se abre el archivo con los pesos entrenados para trabajar y se utilizan como parámetro para la detección de patos (también realizado anteriormente) esta vez mucho más exactos gracias a los pesos. Ubicado el pato, se puede estimar una distancia desde el bot a dicho pato (también realizado anteriormente) y en base a ella publicar información que prohiba avanzar (también realizado anteriormente). Gran parte del trabajo se puede resumir en el siguiente gif:

![El equipo cuando el código se reutiliza por n-esima vez](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fmedia.giphy.com%2Fmedia%2FHufOeXwDOInlK%2Fgiphy.gif&f=1&nofb=1&ipt=53f665f174aa8841e756abd3bfc821a0a182a9052a2ffbcb1ac573a8c8768425&ipo=images)


<br>

## ¿Qué pasa?

Al correr el script terminado, el programa se caía y el error que se leía venía de la lectura vacía de datos. No sabíamos que hacer, así que acudimos a la ayuda del equipo de expertos de la empresa. Durante un tiempo , estuvieron intentando ver que estaba mal. Nadie podía detectar el error, hasta que en un momento de iluminación, alguien se dio cuenta de que la ruta al archivo de entrenamiento estaba mal escrito.

## Un último adios

Tras encontrar el error, llevamos al duckiebot a la pista de pruebas y podía ver todo, moverse y detenerse al detectar un pato. Este es el fin de la ruta de nuestro amigo duck dim a duck con nosotros, pues después de esta sesión, nos separamos como equipo. Sin duda esta fue, una experiencia de crecimiento tanto para el robot, como para nosotros.