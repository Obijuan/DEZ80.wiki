# Contenidos

* [Introducción a la parte II](#introducci%C3%B3n-a-la-parte-ii)  
* [Sesión 2.1](#sesi%C3%B3n-21)  
  * [Enlaces](#enlaces)  
  * [Creación de un projecto ensamblador en CPCTelera](#creaci%C3%B3n-de-un-proyecto-ensamblador-en-cpctelera)

# Introducción a la Parte II

* [Playlist](https://www.youtube.com/playlist?list=PLmxqg54iaXrjA0wzZmc_HDeZxs-vDwDFS)  con todos los vídeos del curso RA2017

El **punto de partida** es justo el **final del nivel 3** del curso **DEZ80**. Ahora estamos un poquito por **encima del bajo nivel**, utilizando una serie de **herramientas automatizadas**: Ensamblador y CPCTelera. Nos automatizan el trabajo y nos lo simplifican

# Sesión 2.1

* [Vídeo 1. Sesion 2-1: Empezando con Ensamblador del Z80](https://www.youtube.com/watch?v=13JGNTWcNLA&list=PLmxqg54iaXrjA0wzZmc_HDeZxs-vDwDFS&index=1)

[![Click to see the youtube video](http://img.youtube.com/vi/13JGNTWcNLA/0.jpg)](https://www.youtube.com/watch?v=13JGNTWcNLA&list=PLmxqg54iaXrjA0wzZmc_HDeZxs-vDwDFS&index=1)

## Enlaces

* [Instrucciones del Z80](http://clrhome.org/table)
* [Manual CPCtelera](http://lronaldo.github.io/cpctelera/files/readme-txt.html)
* [CPCtelera](http://lronaldo.github.io/cpctelera/)  
  * [Instrucciones de instalación](http://lronaldo.github.io/cpctelera/files/readme-txt.html#Installing_CPCtelera)
 
## Creación de un proyecto ensamblador en #CPCtelera

Primero tenemos que tener instalado [CPCTelera](http://lronaldo.github.io/cpctelera/). En mi caso ya la instalé en el [Nivel 1](https://github.com/Obijuan/DEZ80/wiki/DEZ80:-Nivel-1#instalaci%C3%B3n-de-cpctelera)

* Creamos un proyecto nuevo, que llamaremos practica: `cpct_mkproject practica`

![](https://github.com/Obijuan/DEZ80/raw/main/Wiki/RA2017-sesion-02/cpctelera-01.png)

Esta es la **estructura de directorios** creada para el proyecto:

![](https://github.com/Obijuan/DEZ80/raw/main/Wiki/RA2017-sesion-02/cpctelera-02.png)

El fichero `main.c` lo eliminamos, porque no trabajaremos en C, sino en ensamblador. Creamos el fichero `main.s`,  donde se deben definir las áreas `_DATA` y `_CODE` necesarias para que el ensamblador del SDCC coloque el código y los datos en memoria

```asm
.area _DATA

.area _CODE
```

A continuación definimos la etiqueta global `_main::`. El sufijo `::` sirve para indicar que **la etiqueta es global**. Es equivalente a utilizar la directiva `.global`

```
.global _main
_main:
```

Para comprobar que todo funciona vamos a hacer el programa "Hola mundo" que muestre 4 píxeles rojos en la dirección `0xC000` de la memoria de vídeo

```asm
.area _DATA

.area _CODE

;;===============================
;;  Main program entry
;;===============================
_main::
  ld a, #0xFF
  ld (0xC000),a

  jr .
``` 

Para ensamblarlo ejecutamos el comando `make`

![](https://github.com/Obijuan/DEZ80/raw/main/Wiki/RA2017-sesion-02/cpctelera-03.png)

TODO
  - Introducción: Ejemplo básico de pintar 4 píxeles rojos en pantalla.
  - Análisis inicial de ficheros de compilación (mapa de símbolos, binarios y registros de ensamblado)
  - Cómo llamar a funciones de CPCtelera: uso de .globl
  - Detalles de funcionamiento de ensamblador y linker
  - Uso básico de CPCtelera para dibujar Solid Boxes
  - Creación de rutinas/funciones básicas en ensamblador
  - Reserva de memoria para variables y datos en ensamblador
  - Uso de cpct_getScreenPtr para calcular posiciones de memoria.
  - Análisis de binarios generados y ubicación de áreas de memoria relocatables
  - Formas básicas de direccionamiento de memoria en Z80
  - Tabla de opcodes e instrucciones válidas en Ensamblador Z80

