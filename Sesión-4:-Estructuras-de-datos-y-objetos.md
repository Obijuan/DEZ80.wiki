# Contenidos

* [Sesión 4.1: Registro IX (I)](#sesi%C3%B3n-41-registro-ix-i)  
  * [Concepturalizar](#conceptualizar)  

# Sesión 4.1: Registro IX (I)

* [Vídeo 14. Registro IX](https://www.youtube.com/watch?v=5dBm6mE9Ang&list=PLmxqg54iaXrjA0wzZmc_HDeZxs-vDwDFS&index=14)

[![Click to see the youtube video](http://img.youtube.com/vi/5dBm6mE9Ang/0.jpg)](https://www.youtube.com/watch?v=5dBm6mE9Ang&list=PLmxqg54iaXrjA0wzZmc_HDeZxs-vDwDFS&index=14)

## Conceptualizar

Es importante mantener la **integridad conceptual** de nuestros programas. En cada lugar se tiene que hacer lo que se tiene que hacer, y no cosas diferentes. En nuestro `main` debe estar el bucle principal, y nada más. Por eso, la **inicialización** nos la llevamos a la función `initialize_game`

```asm
;;============================================
;; GAME INITIALIZATION
;;============================================
initialize_game:
  ;;-- Disable Amstrad firmware. Needed for changing
  ;;-- the video mode
  call cpct_disableFirmware_asm

  ;;-- Change the video modeo to 0 (160x200 16 colors)
  ld c,#0
  call cpct_setVideoMode_asm

  ;;-- Change the color palette
  ld hl, #_sprite_palette
  ld de, #16
  call cpct_setPalette_asm

  ;;-- Draw the map
  ;;-- Configure the tileset
  ld hl,#_g_tileset
  call cpct_etm_setTileset2x4_asm

  ;;-- Draw the level0
  ld hl, #_level0
  push hl
  ld hl,#0xC000
  push hl
  ld bc,#0x0000   ;;-- Tile 0,0
  ld de,#0x2028   ;;-- Height/Width in tiles (of the map)
  ld a,#0x28      ;;-- Number of tiles in the row
  call cpct_etm_drawTileBox2x4_asm  ;; Draw the map!!
  ret
```

El programa principal queda así:

```asm
;;===============================
;;  Main program entry
;;===============================
_main::
  call initialize_game

  main_loop:

    call hero_erase     ;; Erase the hero
    call obstacle_erase ;; Erase the bullet

    call hero_update     ;; Update the Hero
    call obstacle_update ;; Update the bullet

    ;;-- Check colision
    call hero_getPtrHL
    call obstacle_checkCollision
    ld (0xC000),a        ;;-- Draw collision
    ld (0xC001),a 
    ld (0xC002),a
    ld (0xC003),a

    call hero_draw      ;;-- Draw the hero
    call obstacle_draw  ;;-- Draw the bullet
  
    ;;-- Wait for the raster to finish
    call cpct_waitVSYNC_asm
    
    jr main_loop
```
## Generalizar

También es importante **generalizar**. Hay que tender a **reutilizar** el código. La desventaja de generalizar es que el código es menos eficiente. Se crea para cosas generales, por lo que no se pueden aprovechar los detalles para optimizar. Un código general no puede ser eficiente. La eficiencia se consigue siendo **específico**. Siempre tendremos ese compromiso entre Generalizar vs eficiencia

En nuestro código main, si quitamos el objeto en movimiento que colisiona con nuestro personaje, tenemos esto:

```asm
  ...
  call hero_erase     ;; Erase the hero
  call hero_update     ;; Update the Hero
  call hero_draw      ;;-- Draw the hero
  ...
```
Este código sólo vale borrar, actualizar y dibujar nuestro personaje... pero ¿Y si queremos mover más objetos?



## TODO

Analizamos la necesidad de almacenar y procesar estructuras de datos en memoria en ensamblador del Z80:
   - Conceptualización y generalización de código 
   - Balance entre generalización y optimización según la utilidad
   - Generalización de entidades a nivel de datos en el contexto de un videojuego
   - Análisis de la función de dibujado de un personaje
   - Necesidad de generalización de la función de dibujado a entidades
   - Los registros índice en Z80: IX e IY
   - Instrucciones específicas para IX y su utilidad en el manejo de tablas y estructuras de datos
   - Diferencias entre distintos dialectos de ensamblador
   - Generación de código usando .dw y .db: diferencias, similitudes y usos
   - Ejercicio: generalizar función de dibujado utilizando IX

