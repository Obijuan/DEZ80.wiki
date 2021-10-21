# Contenidos

* [Sesion V1-4.1: Motivación, esfuerzo y tiempo para crear Videojuegos en ensamblador (I)](#sesi%C3%B3n-v1-41-motivaci%C3%B3n-esfuerzo-y-tiempo-para-crear-videojuegos-en-ensamblador-i)  
* [Sesión V1-4.2: Reproduciendo música en ensamblador Z80 con CPCtelera](#sesi%C3%B3n-v1-42-motivaci%C3%B3n-esfuerzo-y-tiempo-para-crear-videojuegos-en-ensamblador-i)
  * [Sintetizador de onda cuadrada AY-8912](#sintetizador-de-onda-cuadrada-ay-8912)  
  * [El programa Arkos tracker 2](#el-programa-arkos-tracker-2)  
  * [Conversion de musica](#conversion-de-musica)  
  * [Tamaño del binario y dirección de comienzo](#tama%C3%B1o-del-binario-y-direcci%C3%B3n-de-comienzo)  
  * [Reproduciendo la música](#reproduciendo-la-m%C3%BAsica)  

# Sesión V1-4.1: Motivación, esfuerzo y tiempo para crear Videojuegos en ensamblador (I)

* [Vídeo 17. Motivación, esfuerzo y tiempo para crear Videojuegos en ensamblador (I)](https://www.youtube.com/watch?v=9eGztIZqIZY&list=PLmxqg54iaXrjA0wzZmc_HDeZxs-vDwDFS&index=17)

[![Click to see the youtube video](http://img.youtube.com/vi/9eGztIZqIZY/0.jpg)](https://www.youtube.com/watch?v=9eGztIZqIZY&list=PLmxqg54iaXrjA0wzZmc_HDeZxs-vDwDFS&index=17)

# Sesión V1-4.2: Reproduciendo música en ensamblador Z80 con CPCtelera

* [Vídeo 17. Reproduciendo música en ensamblador Z80 con CPCtelera](https://www.youtube.com/watch?v=cWPQ6YgMcTQ&list=PLmxqg54iaXrjA0wzZmc_HDeZxs-vDwDFS&index=18)

[![Click to see the youtube video](http://img.youtube.com/vi/cWPQ6YgMcTQ/0.jpg)](https://www.youtube.com/watch?v=cWPQ6YgMcTQ&list=PLmxqg54iaXrjA0wzZmc_HDeZxs-vDwDFS&index=18)

## Sintetizador de onda cuadrada: AY-8912

La música en el amstrad se hace mediante el chip [AY-8912](https://www.cpcwiki.eu/index.php/AY): es un **sintetizador de onda cuadrada**. La hoja de datos está disponible aquí: https://www.cpcwiki.eu/index.php/Datasheet_AY-8913

Será necesario llamar a la función de reproducción de sonido desde el bucle principal, que se ejecuta a 50Hz. Esto depende de cómo se haya generado la música. Otras requiren de 25Hz. En ese caso habrá que modificar el bucle principal para llamar a la función a estos 25Hz

## El programa Arkos Tracker 2

Para generar las canciones utilizamos el programa [Arkos Tracker 2](http://www.julien-nevo.com/arkostracker/), que está disponible para Linux

He hecho esta mini-melodía (parte inicial del himno de la alegría) de sólo 1 canal. Lo he exportado al fichero [Alegria.wav](https://github.com/Obijuan/DEZ80/raw/main/Wiki/RA2017-sesion-V1-4/Alegria.wav)

![](https://github.com/Obijuan/DEZ80/raw/main/Wiki/RA2017-sesion-V1-4/arkos-01.png)
 
## Conversion de musica

Igual que hemos hecho con los sprites, usamos una **macro de conversión** de música del formato Arkos (.aks) a C y ensamblador para incluir en nuestros programas. Es la que se encuentra en `cfg/music_conversion.mk`

```asm
## Convert music/song.aks to src/music/song.s and src/music/song.h
##		This file contains a music created with Arkos Tracker. This macro 
## will convert the music into a data array called g_mysong that will be
## placed at the 0x42A0 memory address in an absolue way.
##
$(eval $(call AKS2C,assets/alegria.aks,song_alegria,src/music/,0x0040))
```
El último parámetro es la dirección donde queremos que se almacene la canción. Se utilizan posiciones de memoria absolutas por un tema de optimizaciones.  Lo ponemos en la dirección más baja posible (y que sea segura): la dirección `0x0040`

Al probarlo con la canción mía, da un error de conversión:

![](https://github.com/Obijuan/DEZ80/raw/main/Wiki/RA2017-sesion-V1-4/music-01.png)

Tengo que averiguar por qué... 

Voy a probar con la música que usa en el vídeo: [princess7.aks](https://github.com/lronaldo/kungfuguns/raw/master/assets/princess7.aks). OK! la compilación es correcta:

![](https://github.com/Obijuan/DEZ80/raw/main/Wiki/RA2017-sesion-V1-4/music-02.png)

Se han generado correctamente los fichero `src/music/princess7.h` y `src/music/princess7.s` con la información de la canción. 

Ahora voy a abrir el fichero `princess7.aks` con el Arkos 2 y a grabarlo con otro nombre, a ver si el formato es el mismo. Comprueba que son diferentes:

```
obijuan@Hoth:~/Develop/DEZ80/RA2017/practica/assets$ ls -l princess*.aks
-rw-r--r-- 1 obijuan obijuan  6328 oct 21 15:43 princess7_2.aks
-rw-rw-r-- 1 obijuan obijuan 51272 oct 20 21:53 princess7.aks
obijuan@Hoth:~/Develop/DEZ80/RA2017/practica/assets$
```

El que he generado nuevo, con el Arkos2 parece que está comprimido. Al compilar sale este error:

```
[practica] Converting music in assets/princess7_2.aks into data arrays...
cpct_aks2c -m "0x0040" -od src/music/ -id song_princess7 assets/princess7_2.aks

Converting 'assets/princess7_2.aks' to binary...

#########################
## UNRECOVERABLE ERROR ##
#########################
##> There was an error exporting song 'assets/princess7_2.aks'. Please check that 'assets/princess7_2.aks' is a valid AKS song file and run this script again.
```

El archivo original está en xml. Esta es la parte inicial:

```xml
<?xml version="1.0"?>
<Song xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <Version>Arkos Tracker 1.0</Version>
  <FileName>G:\arkosTracker-1.0\princess7.aks</FileName>
  <Name>CodePrincess</Name>
  <Author>Joe McAlby</Author>
  <Comments>Qué sueño!</Comments>
  <DOSName />
  <Length>4</Length>
  <LoopStart>0</LoopStart>
  <LoopEnd>3</LoopEnd>
  <Frequency>freq25hz</Frequency>
  <MasterFrequency>1000000</MasterFrequency>
  <SamplesChannel>1</SamplesChannel>
  <BeginningSpeed>3</BeginningSpeed>
  <Highlight>8</Highlight>
...
```

Al descomprimirlo se obtiene el archivo xml, pero el formato lo han cambiado (han añadido esquemas) y el script de conversión de cpctelera no lo reconoce:

Esta es la nueva cabecera del xml (princess7_2.aks)

```xml
<?xml version="1.0" encoding="UTF-8"?>

<aks:song xmlns:aks="http://www.julien-nevo.com/ArkosTrackerSong" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://www.julien-nevo.com/ArkosTrackerSong.xsd">
  <aks:formatVersion>1.0</aks:formatVersion>
  <aks:title>CodePrincess</aks:title>
  <aks:author>Joe McAlby</aks:author>
  <aks:composer>Joe McAlby</aks:composer>
  <aks:comment>Qu&#233; sue&#241;o!</aks:comment>
  <aks:creationDate>2021-10-21</aks:creationDate>
  <aks:modificationDate>2021-10-21</aks:modificationDate>
  <aks:fmInstruments>
    <aks:fmInstrument version="1.0">
      <aks:number>1</aks:number>
      <aks:title>Pluck bass</aks:title>
      <aks:speed>0</aks:speed>
      <aks:isLooping>false</aks:isLooping>
      <aks:loopStartIndex>0</aks:loopStartIndex>
      <aks:endIndex>14</aks:endIndex>
      <aks:isRetrig>false</aks:isRetrig>
      <aks:colorArgb>4292927712</aks:colorArgb>
      <aks:fmInstrumentCell>
...
```

He encontrado más información. En este fork de cpctelera han añadido macros para convertir desde arkos 2: https://github.com/cmp102/cpctelera/tree/arkostracker2

De momento, para las pruebas voy a usar la música generada con Arkos 1...

## Tamaño del binario y dirección de comienzo

El fichero binario que se genera `obj/practica.bin` ocupa 19K!!!

```
$ ls -lh obj/practica.bin
-rw-rw-r-- 1 obijuan obijuan 19K oct 21 16:12 obj/practica.bin
```

Pero la canción no ocupa tanto, ni el juego tampoco. La información de la canción la vemos en el fichero `src/music/princess7.h`:

```c
/// Song 'song_princess7' metadata macros
#define song_princess7_address  0x0040
#define song_princess7_size     1854
#define song_princess7_end      0x77E

/// Song 'song_princess7' array declaration
extern void song_princess7[song_princess7_size];
```

Ocupa **1854 bytes**

El tamaño tan grande del fichero `practica.bin` es debido a que es una **imagen exacta** de lo que hay en memoria. Al principio están los datos de la canción. Y luego, desde la dirección 0x77E hasta que empieza el programa en la 0x4000, se meten todos 0's en el binario

Como la canción termina en la dirección 0x77E, podemos hacer que nuestro programa comience en la 0x77F (justo a continuación). Esto lo hacemos editando el fichero `cfg/build_config.cfg`

```
[...]
# Name of the project (without spaces, as it will be used as filename)
#   and Z80 memory location where code will start in the generated binary
PROJNAME   := practica
Z80CODELOC := 0x4000
[...]
```

En `Z80CODELOC` ponemos la dirección `0x077F`

Ahora al compilar vemos que el programa comienza en la dirección 0x0040 y termina en la 0x12A6 

```
[...]
Binary file start = 00000040
Records start     = 00000040
Highest address   = 000012A6
[...]
```

El nuevo binario ocupa `4.7K`

```
$ ls -lh obj/practica.bin
-rw-rw-r-- 1 obijuan obijuan 4,7K oct 21 16:38 obj/practica.bin
```

## Reproduciendo la música

Para **reproducir la música** tenemos usamos las siguientes **funciones de cpctelera**

* [cpct_akp_musicInit](https://lronaldo.github.io/cpctelera/files/audio/arkostracker-s.html#cpct_akp_musicInit)  
* [cpct_akp_musicPlay](#cpct_akp_musicPlay) 

Lo ponemos en el `main.s`.  Primero **inicializamos** la música:

```asm
[...]
;;-- Change the color palette
  ld hl, #_sprite_palette
  ld de, #16
  call cpct_setPalette_asm

  ;;-- Initialize 
  ld DE, #_song_princess7
  call cpct_akp_musicInit_asm

  ;;-- Draw the map
  ;;-- Configure the tileset
  ld hl,#_g_tileset
  call cpct_etm_setTileset2x4_asm
[...]
```

Y ahora en el **bucle principal** añadimos la llamada para el **refresco de la música**:

```asm
 [...]
 ;;-- Wait for the raster to finish
 call cpct_waitVSYNC_asm

 ;;-- Update the music!
 call cpct_akp_musicPlay_asm
    
 jr main_loop
```

El ponerlo en el bucle principal nos garantiza que se llama a la función de música a la **frecuencia de 50Hz** (justo después de que el raster haya terminado de dibujar)

si lo probamos veremos que funciona... se escucha la música... pero va ¡MUY RÁPIDO!



## TODO

Voy a probar primero con la música que usa en el vídeo...


Explicamos cómo reproducir música en ensamblador Z80 en Amstrad CPC, utilizando CPCtelera y las funciones de reproducción de Arkos Tracker:
   - Uso de las funciones cpct_akp_musicInit_asm y cpct_akp_musicPlay_asm
   - Uso de las herramientas automatizadas de conversión (music_conversion.mk) para convertir músicas al compilar
   - Ubicando la música en una posición concreta de la memoria 
   - Estudiando la ubicación exacta de cosas en memoria y sus efectos en el fichero binario resultante
   - Padding: rellenado con ceros para la ubicación de datos en memoria
   - Funcionamiento y carga de los binarios en memoria
   - Modificación de la posición de inicio del código generado y ubicación tras los datos (la música)
   - Reproducción de música a 50Hz y ajustes sencillos para reproducirla a 25Hz
   - Uso de la operación XOR para cambiar de 0 a 1 y de 1 a 0
   - Ahorro de comprobaciones usando CP tras operaciones aritméticas
   - Uso de Call Z para llamada condicional a una función

