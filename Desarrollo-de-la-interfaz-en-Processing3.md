## Algoritmo de la interfaz

La interfaz grafica fue desarrollada en JAVA usando Processing 3. Para la interfaz se utilizó un bucle infinito en la funcion draw() la cual incluyen las siguientes funciones que coexisten en una estructura colaborativa a la cual le corresponde el siguiente diagrama de flujo. 

![](https://github.com/JuanOcando/Proyectos2/blob/master/imagenes/Maquina%20de%20estados%20Processing.png)


## Uso de base de datos

Usando el tipo de dato Table se generó una base de datos que se ha guardado en el archivo "data/events.csv", donde se guardan la fecha y la hora de los eventos de seguridad ocurridos. Las claves de esta base de datos son las siguientes:

* y: El año en que se activo el evento
* m: El mes en el que se activo el evento
* d: El dia en el que se activo el evento
* h: La hora en la que se activó el evento.
* min: El minuto en el que se activó el evento.
* sec: El segundo en el que se activó el evento.
* type: El tipo de evento (Angulo, Flash, proximidad)
* o: El valor que activo el evento, puediendo ser intensidad luminosa, angulo o distancia. 

Una propuesta para futuros proyectos es la comprimir las variables y, m, d, h, min y sec dentro de una estructura unica conocida como "fecha" y de este modo poder asignarle esa variable como clave unica para la base de datos.
