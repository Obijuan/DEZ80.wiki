# Índice

* [Introducción](#introducci%C3%B3n) 
* [Nivel 2: Práctica](#nivel-2-pr%C3%A1ctica)  
  * [Video 2.P01: Introducción al nivel 2](#v%C3%ADdeo-2p01-introducci%C3%B3n-al-nivel-2)  
  * [Video 2.P02: Anima tus pixeles](#v%C3%ADdeo-2p02-anima-tus-p%C3%ADxeles)  
  * [Video 2.P03: EJEMPLO. Reto 1.1: Animación de un pixel](#v%C3%ADdeo-2p03-ejemplo-reto-11-animaci%C3%B3n-de-un-pixel)  
    * [Reto 1.1: Animar un pixel](#reto-11-animar-un-pixel)  
    * [Reto 1.2: Barra de progreso](#reto-12-barra-de-progreso)  

# Introducción

* [Contenido del nivel 2](http://dez80.byterealms.com/nivel_2.html)  

# Nivel 2: Práctica

* [Playlist con todos los vídeos de Prácticas del Nivel 2](https://www.youtube.com/watch?v=WMSseHbs178&list=PLmxqg54iaXrif0Fno6OmbKqfawUeytUFv)

## Vídeo 2.P01: Introducción al nivel 2

* [Vídeo 2.P01: Introducción al nivel 2](https://www.youtube.com/watch?v=WMSseHbs178&list=PLmxqg54iaXrif0Fno6OmbKqfawUeytUFv&index=1)

[![Click to see the youtube video](http://img.youtube.com/vi/WMSseHbs178/0.jpg)](https://www.youtube.com/watch?v=WMSseHbs178&list=PLmxqg54iaXrif0Fno6OmbKqfawUeytUFv&index=1)

Introducción a todo lo que se va a ver en este segundo nivel

## Vídeo 2.P02: Anima tus píxeles

* [Vídeo 2.P02: Anima tus pixeles](https://www.youtube.com/watch?v=GNL2kGEu794&list=PLmxqg54iaXrif0Fno6OmbKqfawUeytUFv&index=2)

[![Click to see the youtube video](http://img.youtube.com/vi/GNL2kGEu794/0.jpg)](https://www.youtube.com/watch?v=GNL2kGEu794&list=PLmxqg54iaXrif0Fno6OmbKqfawUeytUFv&index=2)

Este vídeo consta de **3 actividades** (Retos)

Sólo se pueden usar estas instrucciones:

| Instrucción | Código máquina | Tamaño | Descripción |
|-------------|----------------|--------|-------------|
| LD A, ##    |  3E ##         | 2 bytes| Cargar un valor en el registro A |
| LD (##%%),A |  32 %% ##      | 3 bytes| Almacenar A en la posición de memoria indicada |
| LD HL, ##%% |  21 %% ##      | 3 bytes| Cargar un valor en el registro HL |
| LD (##%%),HL|  22 %% ##      | 3 bytes| Almacenar HL en las posiciones #### y #### + 1 |
| JR ##       |  18 FE         | 2 bytes| Bucle infinito |
| HALT        |  76            | 1 byte | Parar el procesador hasta que llegue interrupción |
| JP ##%%     |  C3 %% ##      | 3 bytes| Saltar a la dirección ## %% |

* **Reto 1.1**: Animar un pixel
* **Reto 1.2**: Barra de progreso
* **Reto 1.3**: Animar un sprite

Los retos se resuelven en el siguiente apartado, después de que Fran resuelva el Reto 1.1

## Vídeo 2.P03: EJEMPLO: Reto 1.1: Animación de un pixel

* [Vídeo 2.P03: EJEMPLO: Reto 1.1: Animación de un pixel](https://www.youtube.com/watch?v=b2U3RkWksvs&list=PLmxqg54iaXrif0Fno6OmbKqfawUeytUFv&index=3)

[![Click to see the youtube video](http://img.youtube.com/vi/b2U3RkWksvs/0.jpg)](https://www.youtube.com/watch?v=b2U3RkWksvs&list=PLmxqg54iaXrif0Fno6OmbKqfawUeytUFv&index=3)

### Reto 1.1: Animar un pixel

* **Descripción**: Animar un pixel que se mueva por las 4 primeras posiciones. Repetición infinita. Mínimo 0.1 segundos por fotograma
* Este reto se resuelve en el **Vídeo 2.P03**

Para hacer la animación del pixel tenemos que guardar en la dirección **C000** los bytes **0x88**, **0x44**, **0x22** y **0x11** que se corresponden con el pixel rojo en su recorrido hacia la derecha

La frecuencia de refresco del monitor es de 50Hz. Es decir, que se pinta un **fotograma nuevo** cada **20ms**. Esto significa que para que se vea bien el movimiento hay que pintar el pixel y esperar al menos 20ms para que se pinte. Luego se guarda el nuevo valor de la animación y se espera otros 20ms...

El **algoritmo** sería algo como esto:

* Pintar pixel (88)
* wait 20ms (tiempo que tarda en pintarse el fotograma)
* Pintar pixel (44)
* wait 20ms
* Pintar pixel (22)
* wait 20ms
* Pintar pixel (11)

Como **restricción** del reto me dicen que cada fotograma tiene que estar al menos 0.1 segundos = 100ms = 100.000µs

Es decir, que el algoritmo a implementar debe ser este:

* Pixel 1
* wait 100ms
* Pixel 2
* wait 100ms
* Pixel 3
* wait 100ms
* Pixel 4
* wait 100ms
* Salta al principio

La instrucción halt espera a que llegue una interrupción. Tarda aproximadamente 3ms (más o menos). Por ello para lograr un retraso de 100ms hay que ejecutar al menos **30 instrucciones halt**

* **Código máquina**:  `3E 88 32 00 C0 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 3E 44 32 00 C0 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 3E 22 32 00 C0 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 3E 11 32 00 C0 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 76 C3 00 40`

* **Programa desensamblado**:

```asm
ld a,#88
ld (#c000),A
halt
...
halt

ld a,#44
ld (#c000),A
halt
...
halt

ld a,#22
ld (#c000),A
halt
...
halt

ld a,#11
ld (#c000),A
halt
...
halt

JP #4000
```

* **Resultado**:

![](https://github.com/Obijuan/DEZ80/raw/main/Wiki/Nivel-02/Video-2.P03/Reto-1.1-1.gif)

### Reto 1.2: Barra de progreso

* **Descripción**: Animación de una barra de probreso de 4 pixeles (4x1). Se mueve de izquierda a derecha y tiene que sacar todos los colores
* **Bonus**: Adicto al pixel: Si la barra de progreso mide más de 4 pixeles

TODO


