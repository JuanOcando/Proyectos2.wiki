### EC3882 - Laboratorio de Proyectos II
### Juan Ocando 13-10991
### Juan Pereira 11-10750
### Servidor de Seguridad parar Museos 

El arte representa uno de los patrimonios culturales con más valor en la humanidad. Por lo tanto, se presenta este proyecto que se desea utilizar para proteger el gran patrimonio que es el arte.  El sistema de seguridad que se propone en el presente anteproyecto también se ha planteado para funcionar acorde a los requerimientos del laboratorio de proyectos II.

A lo largo de este anteproyecto, se describirán los objetivos, una breve descripción y una lista de materiales que serán utilizados para llevar a cabo este proyecto. Adicionalmente, se incluye un diagrama de actividades que se deberán cumplir para la elaboración de este proyecto. 

##  Justificación 

Es indudable que el arte tiene un valor que no puede cuantificarse de forma económica, sin embargo, aun así, han existido obras de artes que se han llegado a valorar sobre más de los 70 millones de dólares. Por lo tanto, es de bastante importancia para los museos del mundo establecer de un sistema de seguridad que pueda proteger sus obras tanto del hurto como del deterioro. 
 	Una de las fuentes de deterioro de los cuadros es la intensa de los flases de las cámaras fotográficas, por lo tanto, se implementará una fotorresistencia para detectar cuando existan picos sobre la iluminación de la obra. Para proteger a la obra sobre el hurto, se plantea detectar la cercanía que se tiene con personas usando un sensor de ultrasonido y un acelerómetro para medir si existen movimientos en el cuadro. 

## Objetivos
### Objetivo General

•	Diseñar un sistema de seguridad para obras de museos.

### Objetivos Específicos
•	Configurar el microcontrolador HCS08QE128 para el envió de las señales mediante el puerto serial.
•	Implementar el canal de adquisición de los sensores analógicos y digitales.  
•	Diseñar algoritmos para el procesamiento de señales tanto analógicas como digitales.
•	Desarrollar la interfaz gráfica de usuario para el sistema de seguridad. 

## Descripción del proyecto
Se plantea un sistema de seguridad que cubre 3 tipos de incidencias: la cercanía, el movimiento de la obra de arte, y el uso indebido de un flash. Este sistema recibe dichas perturbaciones por medio  de los sensores mencionados anteriormente. Estas señales son captadas y transmitidas a través del micro controlador, utilizando un protocolo de comunicaciones común a todos los demás proyectos de la materia y trimestre en curso,  lo cual permite la interacción simultánea de dichos proyectos.

Posteriormente esta información es procesada y mostrada en una interfaz gráfica elaborada en Processing, en la cual podremos observar la ocurrencia de un evento en tiempo real. Finalmente la data es almacenada en una base datos, reflejándose en esta la fecha y hora y la característica del evento. En la interfaz gráfica se muestran los últimos 10 sucesos ocurridos. 



##  Lista de materiales

### Para el canal de adquision analogico
* 2 diodos zener 2.7 V
* 1 amplificador LM324
* 2 resistencias de 100 Ohm
* 1 condensador 10uF para el By-Pass

### Para el canal de adquision digital
* 1 diodo Zener 2.7 V
* 1 negador HD74LS041P
* 1 resistencia de 22k Ohm
* 1 resistencia de 15k Ohm
* 1 resistencia de 100 Ohm
* 1 condensador de 10uF para el By-Pass

### Para los reguladores de voltaje
* 1 regulador LM940CT
* 1 regulador LM317T
* 2 resistencias de 330 Ohm
* 1 resistencia de 270 Ohm
* 3 condensador 10uF
* 1 condensador 100 uF
* 1 diodo 



