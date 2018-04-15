## Interfaz Gráfica

![](https://github.com/JuanOcando/Proyectos2/blob/master/imagenes/interfaz.png)

La interfaz gráfica esta dividida en 3 secciones diferentes. Las cuales son actualizadas por funciones diferentes.

* Grafica de valores analogicos (superior-izquierda): Se muestra en tiempo real los valores que son recibidos a traves del puerto serial en una grafica. Presionar la tecla UP o DOWN mientras el codigo se ejecute puede escalar el eje horizontal. Estos valores son actualizados en la funcion "graphRefresh()". 

* Ultimas entradas de la base de datos (superior-derecha): Se muestran los ultimos 10 eventos que han ocurrido, siendo estas cargadas directamente de la base de datos. Esto se actualiza en la funcion "seeEvents()"

* Distancia de obstaculos a la obra (inferior): se muestra una barra de color verde y rojo indicando el rango de distancias entre las cuales se puede o no activar el evento de proximidad. Se carga la imagen de una persona cuya posicion variara dependiendo del valor capturado en el ultrasonido. Estos valores se actualizan en la funcion "checkUltra()"

## Algoritmo de la interfaz

La interfaz grafica fue desarrollada en JAVA usando Processing 3. Para la interfaz se utilizó un bucle infinito en la funcion draw() la cual incluyen las siguientes funciones que coexisten en una estructura colaborativa a la cual le corresponde el siguiente diagrama de flujo. 

![](https://github.com/JuanOcando/Proyectos2/blob/master/imagenes/Maquina%20de%20estados%20Processing.png)

* **setup()** : En esta funcion se inicializan las variables, se configura el puerto serial, se cargan las imagenes y se carga (o se crea) la base de datos que se deseara utilizar. Esta función solo se ejecuta una vez por ejecucion.

* **fate()** : Dentro de esta funcion se realiza el parseo de las señales recibidas mediante el [Protocolo del puerto serial ](https://github.com/JuanOcando/Proyectos2/wiki/Configuracion-del-DEMOQE128) y se almacenan los valores recibidos en sus correspondientes variables.

* **graphRefresh()** : Se actualiza la grafica observada en la parte superior izquierda de la interfaz y se actualiza la informacion en pantalla sobre si algunos flags o no han sido activados. 

* **checkFlash()**  : Se compara el ultimo valor obtenido de la fotorresistencia a traves del puerto serial con el promedio de las ultimas 50 muestras obtenidas para la fotorresistencia, en caso de que se obtenga un valor que sea 20% menor, es decir, que la luz sea 20% más intensa, se crea un evento que se agregará a la base de datos.

* **checkUltra()** : Se obtiene el ultimo valor obtenido para el ultrasonido por el puerto serial y se actualizan parte inferior de la interfaz grafica, imprimiendo la ultima distancia actual en la pantalla. En caso de que la distancia recibida sea menor a 150 cm, entonces, se agrega un evento a la base de datos y se enciende el flag de "close", este flag no sera apagado hasta que la distancia recibida en proximas ejecuciones de fate() sea mayor a 150cm.

* **checkAcce()**  : Se actualiza el valor del aceleremetro y se despeja de ahi el angulo correspondiente al acelerometro. Si el angulo supera lo 20º se encendera un flag el cual no será apagado hasta que que el angulo sea menor a este valor. Adicionalmente, cuando se enciende el flag se genera un evento y es almacenado en la base de datos.

* **seeEvents()** : Se actualiza la base de datos representando las ultimas 10 entradas en ella. 
       
## Eventos

Para este programa se definieron 3 eventos especiales los cuales son los supervisados por el programa durante su ejecucion. 

Estos eventos son:

* **Close** : Se activa cuando se detecta una distancia menor a 150cm de un objeto al sensor de ultrasonido.

* **Angleb** : Se activa cuando el angulo del aceleremtro varia 20º.

Estos dos eventos no se pueden activar de nuevo hasta que sean resueltos y pueden activar la alarma para el sistema de seguridad. Adicionalmente, existe otro tipo de pseudo evento que no activa alarma pero que si es almacenado en la base de datos.

* **Flash** : es activado cuando el voltaje de la fotorresistencia se reduce un 20%.
  
## Uso de base de datos para almacenar los eventos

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
