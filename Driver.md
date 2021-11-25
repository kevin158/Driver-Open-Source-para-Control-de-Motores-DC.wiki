# Descripción

El código del driver se realiza en lenguaje C, utilizando funciones para comunicación serial a través del puerto USB.

# Compilación 

Dentro de la carpeta **Driver**, ejecutar el archivo:

$ sudo ./compile.sh

Esto compilará el código del driver, creará el objeto _customusb.ko_, el cual será copiado a la ubicación de los drivers. Finalmente se instanciará el driver con sus dependencias.

# Comprobación del driver

Se puede corroborar la correcta instaciación del driver ejecutando:

$ lsmod | grep usb

Si el driver está correctamente instanciado, se deberán ver listado los siguientes módulos:

![](https://github.com/kevin158/Driver-Open-Source-para-Control-de-Motores-DC/blob/main/wiki_images/Driver_Check.png)