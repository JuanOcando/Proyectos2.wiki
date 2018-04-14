Para la configuracion del DEMOQE128 se utilizó Processor Expert, el cual es un sistema de desarrollo para crear, configurar, optimizar, migrar los codigos fuentes de los componentes que funcionan con los microprocesadores o tarjetas de desarrollo  freeScale. Esta herramienta está disponible en el IDE de CodeWarrior.

## Componentes del Processor Expert

### Configuracion del CPU

El ProccesorExpert permite realizar configuraciones basicas sobre el CPU 

* CPU type: MC9S08QE128CLK
* Clock Settings: Interrupts Enabled
* High speed clock: Internal Clock 32.768 kHz
* Internal bus clock: 16.777216 MHz

### AD1 Convertidor ADC

Los convertidores ADC fueron utilizados en el proyecto para obtener los valores de las señales analogicas en forma binaria, la configuración utlizada fue la siguiente: 

* A/D converter: ADC
* Sharing: Deshabilitado
* Interrupt service/event: Habilitado
* A/D Channels: 2
* * Channel0: PTA0
* * Channel1: PTA1
* A/D resolution: autoselect 
* Conversion time: 11.5 uS


### AS1 Serial Asincrono 
En este componente se configuro las caracteristicas de la comunicacion puerto serial entre el microcontrolador y el computador.

* Channel: SC1
* Interrupt service/event: Habilitado
* Input buffer size: 16
* Output Buffer size: 16
* Parity: none
* Width: 8bits
* Stop bit: 1
* Baud Rate: 115200 baudios


### PWM1: Pulse Wave Modulator

Para activar el ultrasonido es necesario utilizar enviar un breve pulso a modo de trigger. Esto se puede configurar desde el DEMOQE usando el componente PWM.

* PWM or PPG device: TPM32
* Output pin: PTC2
* Interrupt service/event: Habilitado
* Periodo: 1 seg
* Starting pulse width: 1ms 

### Cap1: Capture

Este componente es utilizado para medir el tiempo del output del ultrasonido. Su configuración es la siguiente:

* Capture Device: TPM21
* Capture input pin: PTB4
* Edge: Both Edges
* Interrupt service/event: Habilitado
* maximun time of event: 250 ms

Una vez dentro de la interrupcion, cuando se recibe un flanco de subida se reinicia el contador y cuando se recibe un flanco de bajada se toma el valor recibido en el contador. 

![](https://github.com/JuanOcando/Proyectos2/blob/master/Maquina%20de%20Estados%20cap.png)


### TI1: TimerInt

* Periodic interrupt source: RTCmod
* Interrupt service/event: Habilitado
* Interrupt period: 4ms

Dentro de la interrupción, se cambia el estado de la maquina de ESPERAR a ENVIAR.

## Comunicacion via puerto serial del DEMOQE128

Para la comunicacion en puerto serial es necesario configurar primero, el componente Asynchronous serial del mismo modo en que se hizo como se describe. La logica funciona con una maquina de 3 estados: ESPERAR, donde no hay ejecucion; MEDIR, donde se actualizan los resultados del ADC y del CAPTURE y, finalmente, ENVIAR, para enviar los resultados hallados en MEDIR por puerto el serial.

![](https://github.com/JuanOcando/Proyectos2/blob/master/imagenes/Maquina%20de%20estado%20DEMO.png)

## Protocolo de comunicacion puerto serial

 Se realizó la implementación de 3 canales de adquisición. Se forman 3 canales mixtos cada uno de los cuales esta dividido en 2 mitades de 8 bits cada uno y una etiqueta al inicio de los 3 canales de la siguiente manera:
 
 0xFN 0DDAAAAA 0AAAAAAA

N: Nro. Canales Mixtos

Dx: Sensor Digital

Ax: Sensor Analógico

En nuestro caso, al usarse 3 canales de adquisición nuestro protocolo queda de la siguiente forma: 

11110011 0D10AAAAA 0AAAAAAA 000BBBBB 0BBBBBBB 0CCCCCCC 0CCCCCCC

11110011: Header para 3 canales

D1: Pulsador del DEMOQE

A: Medida del acelerómetro

B: Medida de la fotoresistencia

C: Medida del sensor de ultrasonido

Observamos que en el tercer canal son aprovechados  los dos primeros bits que según el protocolo están destinados para canales digitales por el ultrasonido, para extender su rango a 14 bits, puesto que en nuestro caso al no tener mas sensores digitales, serían bits desperdiciados. 


## Referencia

* http://wikitronica.labc.usb.ve/index.php/Configuraci%C3%B3n_de_pines-DEMOQsE128 
* http://wikitronica.labc.usb.ve/index.php/Tarjeta_de_Desarrollo_-_DEMOQE128