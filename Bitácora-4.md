# Bitácora 4

Esta semana (De hecho la pasada. Bendito receso que me deja entregar una semana después) Empezamos a configurar otra parte fundamental que todo duckiebot debe tener. Una visión comprensiva del mundo para poder identificar todo lo que tenga delante suyo y puede aprender a amar todo lo que ve.

![Patovisión](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fexternal-preview.redd.it%2Fcar2USCFJSsqfNI3FgfdIt7cWKaSx91Z3-wfLq5eB1Y.jpg%3Fauto%3Dwebp%26s%3D8a043a8ca6b1bfa8061d51e90e78980aad7567c9&f=1&nofb=1&ipt=3d1e78803ea9eea83f27870f254dee796ad887c15f51840ba09d3d2b9951debb&ipo=images)

Así, pusimos manos a la obra y empezamos a trabajar.

## Todos los equipos tienen ROS instalado ¿Cierto?

Esta fue la pregunta inicial que nuestro equipo de expertos asignados nos hizo. Hasta el momento, era suficiente que el duckiebot tuviera ROS, pero ahora era momento de empezar a usar ROS remotamente. Para poder instalarlo, se requiere Ubuntu 20.04... 

¿¡20.04!? El PC que tenemos con Ubuntu tiene instalado Ubuntu 22.04, pero hay una manera fácil de hacer el downgrade ¿Cierto? ¿¡CIERTO!? La verdad es que no. La única solución que existe es instalar Ubuntu desde 0 con el iso correspondiente a 20.04 . Esta reinstalación se realizará eventualmente. Mientras tanto, para seguir trabajando, se nos dio prestado un computador de la empresa.

## ¿Qué está viendo mi robot?

Para poder seguir mejorando nuestra conexión con duck dim-a-duck, necesitamos ver lo que él ve. Entonces, ante esta necesidad el equipo de expertos nos da nuevas herramientas. Ahora que vemos lo que ve, podemos hacer pruebas con ello.

## Visión computacional

El nuevo script que vamos a cargar dentro de la mente de nuestro robot, le va a permitir identificar patos.

![comvis](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Ftse2.mm.bing.net%2Fth%3Fid%3DOIP.sbP_NehcDyqvo7NES9eY9AHaE8%26pid%3DApi&f=1&ipt=952addbb9696c4178e4d80ccfdb9f0f890fc92cc4b5a1d50b88d32638932b51f&ipo=images)

Primero, necesitamos una máscara que encuentre todo el color amarillo pato. Para encontrar los parámetros adecuados se nos dio una página de collab. En nuestro caso, nos decantamos más por la base alebraica HSV (Hue, Saturation, Value por sus siglas). Ya teniendolo claro, nos pusimos a jugar con parámetros hasta encontrar una combinación que se ajustara lo suficiente.

Con esta combinación, nos pusimos a programar, escribimos código hasta quedar satisfechos, creamos un nuevo tópico al cual bautizamos como "tilin", corrimos el código y...

![computerfail](https://external-content.duckduckgo.com/iu/?u=http%3A%2F%2Fmedia.giphy.com%2Fmedia%2FKA593kO0JvXMs%2Fgiphy.gif&f=1&nofb=1&ipt=f210f6908b0aa65505a43e1910ff95a1cb978e2061929795afb866639ed6687d&ipo=images)

## Fallamos

Finalmente, al conectarnos a la cámara del robot, obtuvimos rectángulos al azar, comportamiento el cual no entendemos, pero se terminó el tiempo de trabajo. En lo que sigue, tendremos que esforzarnos más para poder estar al día con el resto de los equipos de la empresa. A pesar de no terminar todo, sobrevivimos a otra semana en Duckietown.