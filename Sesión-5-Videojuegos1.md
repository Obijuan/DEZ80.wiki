# Contenidos

* [Sesión V1-5.1: Revisión de dudas y Consejos en ensamblador Z80](#sesi%C3%B3n-v1-51-revisi%C3%B3n-de-dudas-y-consejos-en-ensamblador-z80)

# Sesión V1-5.1: Revisión de dudas y Consejos en ensamblador Z80

* [Vídeo 20. Revisión de dudas y Consejos en ensamblador Z80
](https://www.youtube.com/watch?v=ZbI487ocSF8&list=PLmxqg54iaXrjA0wzZmc_HDeZxs-vDwDFS&index=20)

[![Click to see the youtube video](http://img.youtube.com/vi/ZbI487ocSF8/0.jpg)](https://www.youtube.com/watch?v=ZbI487ocSF8&list=PLmxqg54iaXrjA0wzZmc_HDeZxs-vDwDFS&index=20)

# Sesión V1-5.2: Efecto de scroll por software en ensamblador Z80

* [Vídeo 20. Efecto de scroll por software en ensamblador Z80
](https://www.youtube.com/watch?v=d9uYDXdXb6I&list=PLmxqg54iaXrjA0wzZmc_HDeZxs-vDwDFS&index=21)

[![Click to see the youtube video](http://img.youtube.com/vi/d9uYDXdXb6I/0.jpg)](https://www.youtube.com/watch?v=d9uYDXdXb6I&list=PLmxqg54iaXrjA0wzZmc_HDeZxs-vDwDFS&index=21)

Usaremos un tilemap de 166 maps (de 4x4) de ancho y 17 tiles de alto. En la pantalla pintamos una anchura de 40 tiles

## TODO

Vemos como implementar un simple efecto de scroll por software desplazando un mapa de tiles, utilizando las funciones de dibujado de tilemaps de CPCtelera:
   - Explicación teórica básica de qué es y cómo funciona el efecto de scroll
   - Identificación de los parámetros que necesita easytilemap
   - Cómo desplazarse en el tilemap usando los parámetros para redibujar
   - Problemas de modificación de makefiles sin hacer "clean" antes
   - Conversión de un tilemap más grande y uso en memoria
   - Uso de constantes para evitar modificar números mágicos en el código
   - Concepto de viewport o ventana que se desplaza sobre un mapa
   - Manejo de un puntero como variable en memoria
   - Entendiendo cómo funciona el desplazamiento en memoria del viewport
   - Visualización del viewport y el funcionamiento del puntero en memoria
   - Entendiendo el concepto de puntero como variable en memoria
   - Visualizando el tilemap en memoria en hexadecimal y ASCII
   - Detalle sobre la instrucción "INC (HL)" y diferencias en 8 y 16 bits
   - Problema de multiple definición por inclusión de ficheros con definiciones
   - Problema de lentitud del efecto de scroll por software y raster

