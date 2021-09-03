# Curso: Dominando Ensamblador del Z80

* Autor: Fran Gallego



## Nivel 1

* [Vídeo 1.P01: Introducción](https://www.youtube.com/watch?v=GYwPDZaoAf4&list=PLmxqg54iaXricAK8YNxIbAAErhUaq5m7m&index=1)

[![Click to see the youtube video](http://img.youtube.com/vi/GYwPDZaoAf4/0.jpg)](https://www.youtube.com/watch?v=GYwPDZaoAf4&list=PLmxqg54iaXricAK8YNxIbAAErhUaq5m7m&index=1)

Descripción del contenido del curso:
* Programar en código máquina
* Binario y hexadecimal
* Memoria principal y procesador

### Instalación WinAPE en Ubuntu Linux

* [Vídeo 2.P02](https://www.youtube.com/watch?v=aItoD7OfdkM&list=PLmxqg54iaXricAK8YNxIbAAErhUaq5m7m&index=3)

[![Click to see the youtube video](http://img.youtube.com/vi/aItoD7OfdkM/0.jpg)](https://www.youtube.com/watch?v=aItoD7OfdkM&list=PLmxqg54iaXricAK8YNxIbAAErhUaq5m7m&index=3)

* **Objetivo**: Instalar y poner en funcionamiento el emulador del Amstrad CPC. Se utiliza el [WinApe](http://www.winape.net/). Es una aplicación para Windows, pero se ejecuta perfectamente en Linux a través de Wine
* **Observaciones**: La instalacion de wine en Ubuntu 20.04 es mucho más fácil (El vídeo se hizo en el 2017 para Ubuntu 17.04)

#### Configuración de WinApe

Para configurar WinApe para trabajar en el curso vamos a la opción `Settings/Display`:

![](https://github.com/Obijuan/DEZ80/raw/main/Wiki/Nivel-01/Video-2/conf-01.png)

Así es como deben quedar las opciones:

![](https://github.com/Obijuan/DEZ80/raw/main/Wiki/Nivel-01/Video-2/conf-02.png)

Las opciones señaladas por flechas rojas son las que se han cambiado:

* **Hide mouse pointer**: DESMARCADA. Queremos que se vea el cursor del ratón al pasarlo por la ventana del emulador
* **Directx strech**: DESMARCADA. Para evitar problemas con la visualización en wine
* **PAL emulation**: DESMARCADA. La pantalla del emulador la veremos con más nitidez
* **On Screen Drive LED**: MARCADA
* **Show Drive Cylinders**: MARCADA

#### Instalación de cpctelera

TODO:
* Instalación de cpctelera
* Ejecución de winApe desde cpctelera 

### Reto 1.1
* [Vídeo 1.P03](https://www.youtube.com/watch?v=NxI2kBarAhw&list=PLmxqg54iaXricAK8YNxIbAAErhUaq5m7m&index=5)  
* Código máquina: `3E 88 32 00 C0 18 FE`
* Almacenado en dirección `0x4000`
* Explicación: Almacenar el valor 0x88 en la dirección 0xC000 (Memoria de video). Esto hace que aparezca un pixel rojo en la esquina superior izquierda
* Resultado de la ejecución:

![](https://github.com/Obijuan/DEZ80/raw/main/Wiki/Nivel-01/Reto-1.1/pant-01.png)


* Programa desensamblado:
```asm
LD A,#88
LD (#C000),A
JR #4005
```

![](https://github.com/Obijuan/DEZ80/raw/main/Wiki/Nivel-01/Reto-1.1/pant-02.png)


