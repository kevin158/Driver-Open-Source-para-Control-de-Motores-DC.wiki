# Descripción

El control del hardware se da por medio de un Arduino Uno. El hardware consiste de un circuito con un LED de verificación y dos servo motores acoplados de manera que puedan realizar movimiento en dos dimensiones.

# Circuito

Esquemático del circuito:

![](https://github.com/kevin158/Driver-Open-Source-para-Control-de-Motores-DC/blob/main/wiki_images/Circuit.png)

A continuación, la descripción de a dónde se conectan en el circuito los pines utilizados del Arduino.

* Pin 0: TX del CH341
* Pin 1: RX del CH341
* Pin 2: Positivo del LED
* Pin 9: Entrada de señal del servo horizontal.
* Pin 11: Entrada de señal del servo vertical.