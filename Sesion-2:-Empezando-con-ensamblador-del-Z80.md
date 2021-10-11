# Contenidos

* [Introducción a la parte II](#introducci%C3%B3n-a-la-parte-ii)  
* [Sesión 2.1](#sesi%C3%B3n-21)  
  * [Enlaces](#enlaces)  
  * [Creación de un proyecto ensamblador en CPCTelera](#creaci%C3%B3n-de-un-proyecto-ensamblador-en-cpctelera)  
  * [Abriendo el proyecto en VSCODE](#abriendo-el-proyecto-en-vscode)  
  * [Dibujando un solid box con CPCtelera](#dibujando-un-solid-box-con-cpctelera)  
  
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

```asm
.globl _main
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

En el directorio del proyecto aparecen los ficheros `practica.cdt` y `practica.dsk`, que son los **contenedores** que simulan una **cinta** y un **disco de Amstrad**. Contienen el binario del proyecto

![](https://github.com/Obijuan/DEZ80/raw/main/Wiki/RA2017-sesion-02/cpctelera-04.png)

En el directorio **obj** están todos los **objetos de compilación** generados:

![](https://github.com/Obijuan/DEZ80/raw/main/Wiki/RA2017-sesion-02/cpctelera-05.png)

Algunos ficheros interesantes son:

* **practica.map**: Contiene el mapa de todos los **símbolos definidos** en el programa. Por ejemplo, ahí podemos ver la dirección asignada a la etiqueta `_main`, donde está nuestro programa:

```
  Value  Global                              Global Defined In Module
  -----  --------------------------------   ------------------------
  00004000  _main                              
```

Saber la dirección en donde están las diferentes funciones nos permitirá poner **Breakpoints** en WinApe

* **practica.bin**: Es el binario final con el código máquina

![](https://github.com/Obijuan/DEZ80/raw/main/Wiki/RA2017-sesion-02/cpctelera-06.png)

Para **ejecutar el programa** tecleamos el comando: `cpct_winape -a`. Se arranca **Winape**, se carga automáticamente el **fichero .dsk** y **ejecuta el programa**. Nos aparecerá esta pantalla:

![](https://github.com/Obijuan/DEZ80/raw/main/Wiki/RA2017-sesion-02/cpctelera-07.png)

Si abrimos el depurardor podemos ver en la dirección 0x4000 el código máquina de nuestro programa: `3E FF 32 00 C0 18 FE`

![](https://github.com/Obijuan/DEZ80/raw/main/Wiki/RA2017-sesion-02/cpctelera-08.png)

## Abriendo el proyecto en VSCODE

Para trabajar en nuestro proyecto desde VSCODE basta con **abrir la carpeta practica**

![](https://github.com/Obijuan/DEZ80/raw/main/Wiki/RA2017-sesion-02/vscode-01.png)

Desde un terminal podemos ejecutar los comandos para **ensamblar** y **ejecutar** Winape. O bien podemos utilizar las tareas ya creadas, accesibles desde el menú **Terminal/Run Task...**

He instalado los plugins **Z80 assembly** para el resaltado de sintáxis en ensamblador y **Hex editor** para ver los ficheros binarios en código máquina

## Dibujando un solid box con CPCtelera

Ya tenemos el **entorno listo** para empezar a trabajar. Vamos a crear un **cuadrado cyan de 8x8 píxeles**, que utilizaremos de base como nuestro personaje, y que poco a poco iremos refinando y añadiendo cosas. Para ello utilizamos la función [cpct_drawSolidBox](https://lronaldo.github.io/cpctelera/files/sprites/cpct_drawSolidBox-asm.html) de cpctelera

Para que el ensamblador tenga acceso al símbolo `cpct_drawSolidBox_asm` y que pueda llamar a la función, es necesario **declarar** esa **etiqueta** como **global** usando:

```asm
;;-- CPCtelera symbols
.globl cpct_drawSolidBox_asm
```

Al realizar el *linkado* la herramienta toma la dirección de esa función de la bibliotca de cpctelera. El programa para dibujar el cuadrado de 8x8 en la posición 0xC320 de la memoria de vídeo es el siguiente:

```asm
.area _DATA

;;-- CPCtelera symbols
.globl cpct_drawSolidBox_asm

.area _CODE

;;===============================
;;  Main program entry
;;===============================
_main::

  ;; Draw a Box
  ld    de, #0xC320    ;; Location
  ld     a, #0x0F      ;; Cyan
  ld    bc, #0x0802    ;; Height, Width: 8x8 pixels
  call  cpct_drawSolidBox_asm

  jr .
```

Ahora lo ensamblamos y ejecutamos con winape. Para hacer el proceso más sencillo, utilizamos este **alias**:

```bash
alias do="make && cpct_winape -a"
```

Lo que se hace es llamar a `make` y en caso de que se haya ensamblado correctamente, se ejecuta el comando `cpct_winape -a`

Nos aparecerá esto:

![](https://github.com/Obijuan/DEZ80/raw/main/Wiki/RA2017-sesion-02/cpctelera-09.png)

En la documentación de la función vemos los parámetros que le tenemos que pasar:
* **DE**: Dirección de video a partir de la que dibujar el recuadro
* **A**: Patrón de color a usar. En nuestro caso 4 píxeles azules
* **BC**: La altura y la anchura. ¡OJO! La altura es en píxeles y la anchura en bytes!!!


TODO
(Mirar el main.map)
(Mirar main.lst). Las direcciones están a 0  
Es el linker el que asigna las direcciones. En el fichero main.rst el linker ya ha añadido las direccioes (las ha resuelto)  


min: 17:30

TODO
  - Cómo llamar a funciones de CPCtelera: uso de .globl
  - Detalles de funcionamiento de ensamblador y linker
  - Uso básico de CPCtelera para dibujar Solid Boxes
  - Creación de rutinas/funciones básicas en ensamblador
  - Reserva de memoria para variables y datos en ensamblador
  - Uso de cpct_getScreenPtr para calcular posiciones de memoria.
  - Análisis de binarios generados y ubicación de áreas de memoria relocatables
  - Formas básicas de direccionamiento de memoria en Z80
  - Tabla de opcodes e instrucciones válidas en Ensamblador Z80

