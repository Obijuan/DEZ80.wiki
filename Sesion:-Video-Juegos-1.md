# Contenidos

* [Sesión CPCRetroDev: Planificación](#sesi%C3%B3n-cpcretrodev-planificaci%C3%B3n)  
* [Sesión Revisión del proceso de ensamblado y ficheros](#sesi%C3%B3n-revisi%C3%B3n-del-proceso-de-ensamblado-y-ficheros)   
* [Sesión Convertir y dibujar sprites en ensamblador con cpctelera](#sesi%C3%B3n-convertir-y-dibujar-sprites-en-ensamblador-con-cpctelera)  
  * [Cambio del modo de video](#cambio-del-modo-de-video)  

# Sesión CPCRetroDev: Planificación

* [Vídeo 9. CPCRetroDev: Planificación](https://www.youtube.com/watch?v=vY1FhKEXnPo&list=PLmxqg54iaXrjA0wzZmc_HDeZxs-vDwDFS&index=9)

[![Click to see the youtube video](http://img.youtube.com/vi/vY1FhKEXnPo/0.jpg)](https://www.youtube.com/watch?v=vY1FhKEXnPo&list=PLmxqg54iaXrjA0wzZmc_HDeZxs-vDwDFS&index=9)

# Sesión: Revisión del proceso de ensamblado y ficheros

* [Vídeo 10. Revisión del proceso de ensamblado y ficheros](https://www.youtube.com/watch?v=bctV4cBBgI4&list=PLmxqg54iaXrjA0wzZmc_HDeZxs-vDwDFS&index=10)

[![Click to see the youtube video](http://img.youtube.com/vi/bctV4cBBgI4/0.jpg)](https://www.youtube.com/watch?v=bctV4cBBgI4&list=PLmxqg54iaXrjA0wzZmc_HDeZxs-vDwDFS&index=10)

# Sesión: Convertir y dibujar sprites en ensamblador con CPCtelera

* [Vídeo 11. Convertir y dibujar sprites en ensamblador con CPCtelera](https://www.youtube.com/watch?v=e7kuB6SRfS0&list=PLmxqg54iaXrjA0wzZmc_HDeZxs-vDwDFS&index=11)

[![Click to see the youtube video](http://img.youtube.com/vi/e7kuB6SRfS0/0.jpg)](https://www.youtube.com/watch?v=e7kuB6SRfS0&list=PLmxqg54iaXrjA0wzZmc_HDeZxs-vDwDFS&index=11)

## Cambio del modo de video



## TODO

Introducción al funcionamiento de las herramientas de conversión automatizada de CPCtelera, el cambio de modo de video y el dibujado de sprites:
   - Interrupciones y el firmware
   - Cambio de modo de vídeo
   - Distintos colores y formato de píxeles en Modos 0 y 1
   - Funcionamiento básico de la paleta en Amstrad CPC
   - Colores en Amstrad y sus identificadores firmware
   - Automatización de la conversión de sprites con la macro IMG2SPRITES en el fichero image_conversion.mk
   - Ejemplo de conversión de un sprite
   - Etiquetas de C traducidas en ensamblador por el compilador
   - Uso de cpct_drawSprite_asm
   - Tamaño de los sprites y relación entre bytes y píxeles
   - Errores peligrosos: 
      - Tamaño erróneo de los sprites
      - Eliminar/Introducir un Push/Pop sin su pareja
   - Cambiar la paleta con cpct_setPalette_asm
   - Funcionamiento básico de los efectos de paleta en Amstrad