En el proyecto se utilizaron 2 sensores analogicos y un sensor digital. El funcionamiento, la configuracion de ellos y que calculos se realizaron para obtener los valores deseados se muestra a continuacion:

## UltraSonido
[Ver Datasheet](https://github.com/JuanOcando/Proyectos2/blob/master/Datasheet%20sensores/SRF04_Technical_Specifications.pdf)

Para la [configuracion realizada](https://github.com/JuanOcando/Proyectos2/wiki/Configuracion-del-DEMOQE128) en el DEMOQE128 se observa que, para la configuracion y el clock del capture dado, cada bit de diferencia enviado por el canal analogico representa 3.82uS o 0.066 cm siendo este valor la apreciación del instrumento. 

Como se puede observar es necesario captar el tiempo de duración del pulso enviado por el output, sin embargo, este puede llegar a durar microsegundos, por lo tanto, resultó necesario crear una interrupcion usando el componente CAPTURE del processor expert. De esta forma se puedo medir los resultados con mayor precisión y enviar el valor medido mediante el puerto serial, a diferencia de enviar solo el bit logico por el puerto serial.

## Acelerómetro
[Ver Datasheet](https://github.com/JuanOcando/Proyectos2/blob/master/Datasheet%20sensores/AN1925.pdf)

Para este acelerometro se logro determinar que el voltaje de esta varia de acuerdo al angulo.

V(teta) = ( 2.1 V - 0.7cos(teta) ).

Donde teta es el angulo del vector normal al acelerometro con respecto al suelo. 

## Fotorresistencia

Como para este caso no se obtuvo logro conseguir un datasheet especifico para los valores de dicha resistencia se realizaron pruebas experimentales y para distintos niveles de luz se obtuvieron los siguientes valores de resistencia:

* Iluminado con una linterna 600 Ohm
* Luz ambiente: 2k Ohm
* Tapando la fotorresistencia: 8k ohm

Basado en los valores que se obtuvieron experimentalmente se propuso usar un divisor de voltaje con una resistencia de 3k Ohms y se obtuvieron los siguientes valores de salida para este divisor. Este divisor de voltaje es alimentado con 3V

* Iluminado con una linterna 600/3600 * 3 V = 0.5 V
* Luz ambiente: 2000/5000 * 3V = 1.2 V
* Tapando la fotorresistencia: 8000/13000 ohm = 1.84v
