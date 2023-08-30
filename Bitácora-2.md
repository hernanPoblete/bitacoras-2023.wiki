# Bitácora 2

Ya resuelta la parte de Hardware de nuestro modelo, finalmente llega el momento de implementar nuestras primeras piezas de Software. Para lo cual, se nos solicitó seguir una serie de pasos para que tanto nuestro amado Don Dim-a-Duck (Anteriormente Duck-e) como el equipo se pudiera mantener feliz y seguro.

## ¿Y este pato tan raro?
![Pato polar](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2F1.bp.blogspot.com%2F-CFBmb8T9QnI%2FWZ9sattYtJI%2FAAAAAAAAAJQ%2FwIFMf-KUSngwTKx_CRMweNGTLjC_rY4JgCLcBGAs%2Fs1600%2Fubuntu-penguin.jpg&f=1&nofb=1&ipt=86a9d211e25a1647c657e3c8cf71fb68225476350fbdc9212a1ad907e33ae12f&ipo=images)
Lo primero que necesitabamos era un computador con sistema operativo Linux Ubuntu. De suerte para mí, tengo algo de tiempo realizando labores en un lugar llamado Departamento de Corazones y Caramelos (DCC para los amigos), donde la mayoría ocupa el sistema operativo. 3 horas de descarga a velocidad de caracol, 1 hora de instalación, 3 cafecitos y una crisis nerviosa más tarde, mi computador estaba corriendo Ubuntu. (Inmediatemente cambié el buscador predeterminado de mozilla de google a duckduckgo)

Ya con Ubuntu instalado, llega el día de presentarse a la empresa y reunirse con el resto del equipo. Desde ahí se nos instruyó en prácticas para crear un vínculo seguro y saludable con el robot. <br>
![Pato amor](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fcdn.drawception.com%2Fdrawings%2F319609%2FZaAvWRtpKM.png&f=1&nofb=1&ipt=53b0acafe7f994b9bcc486c64b5724366d83d3fc3dd092a1d4f71015284b6617&ipo=images) <br>
Lo primero es crear una conexión a través de ssh para poder comunicarnos con el robot a través de un cable. Una vez establecido el vínculo, se enciende el hotspot corriendo un ejecutable en el interior del robot. Esto permite que el vínculo que se estableció con el robot trascienda 
lo físico (se establece una conexión inalámbrica).

Esta conexión que tenemos con el robot es lo suficientemente fuerte para que nosotros podamos hablar (a través de mensajes en consola) con él y este responda.

## Queremos que el robot opere sistematicamente

Entonces, necesitamos un sistema operativo para robots. Afortunadamente, la herramienta exacta existe. <br>

![ros](https://tknika.eus/wp-content/uploads/2022/10/ros.png)

En lo que sigue, aprendimos a mandar mensajes específicos al robot, diciendole que se mueva y que gire a una determinada velocidad y velocidad angular. Por último, quedamos con la labor de editar un script en python para que el robot se moviera al recibir señales del mando al que está asociado. El script era un modelo prefabricado, al cual había que agreagarle ciertos parámetros. La inserción de estos puede pensarse como un ejercicio de mecánica en coordenadas cartesianas las cuales se transforman posteriormente a polares, de donde se obtienen componentes separadas de velocidad radial y angular. Además, considerando que el 0 del mando no es perfecto, se añade una cierta tolerancia como variable. Para las velocidades, se toma el máximo entre la señal axial menos la tolerancia y 0. De este modo, para diferencias negativas entre señal axial y tolerancia, simplemente se anula la velocidad.