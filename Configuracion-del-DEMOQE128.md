Para la configuracion del DEMOQE128 se utilizó Processor Expert, el cual es un sistema de desarrollo para crear, configurar, optimizar, migrar los codigos fuentes de los componentes que funcionan con los microprocesadores o tarjetas de desarrollo  freeScale. Esta herramienta está disponible en el IDE de CodeWarrior.

## 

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


### 

### 


## Referencia

* http://wikitronica.labc.usb.ve/index.php/Configuraci%C3%B3n_de_pines-DEMOQsE128 
* http://wikitronica.labc.usb.ve/index.php/Tarjeta_de_Desarrollo_-_DEMOQE128