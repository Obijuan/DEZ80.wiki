# Contenidos

* [Sesión V1-5.1: Revisión de dudas y Consejos en ensamblador Z80](#sesi%C3%B3n-v1-51-revisi%C3%B3n-de-dudas-y-consejos-en-ensamblador-z80)  
* [Sesión V1-5.2: Efecto de scroll por software en ensamblador Z80](#sesi%C3%B3n-v1-52-efecto-de-scroll-por-software-en-ensamblador-z80)  
  * [Llevando el mapa a map.s](#llevando-el-mapa-a-maps)  
  * [Poniendo el mapa del oeste](#poniendo-el-mapa-del-oeste)  
  * [Haciendo Scroll del mapa](#haciendo-scroll-del-mapa)  

# Sesión V1-5.1: Revisión de dudas y Consejos en ensamblador Z80

* [Vídeo 20. Revisión de dudas y Consejos en ensamblador Z80
](https://www.youtube.com/watch?v=ZbI487ocSF8&list=PLmxqg54iaXrjA0wzZmc_HDeZxs-vDwDFS&index=20)

[![Click to see the youtube video](http://img.youtube.com/vi/ZbI487ocSF8/0.jpg)](https://www.youtube.com/watch?v=ZbI487ocSF8&list=PLmxqg54iaXrjA0wzZmc_HDeZxs-vDwDFS&index=20)

# Sesión V1-5.2: Efecto de scroll por software en ensamblador Z80

* [Vídeo 20. Efecto de scroll por software en ensamblador Z80
](https://www.youtube.com/watch?v=d9uYDXdXb6I&list=PLmxqg54iaXrjA0wzZmc_HDeZxs-vDwDFS&index=21)

[![Click to see the youtube video](http://img.youtube.com/vi/d9uYDXdXb6I/0.jpg)](https://www.youtube.com/watch?v=d9uYDXdXb6I&list=PLmxqg54iaXrjA0wzZmc_HDeZxs-vDwDFS&index=21)

## Llevando el mapa a map.s

Refactorizamos el juego para llevarnos el mapa actual (el laberinto) al fichero map.s, que se llama desde main. Así es como lo tenemos:

```asm
.area _DATA
.area _CODE
;;==============================================
;;==============================================
;; PRIVATE DATA
;;==============================================
;;==============================================

.include "cpctelera.h.s"
.globl _g_tileset
.globl _level0

;;-- Constants
map_width = 40
map_height = 32

;;-- Variables
viewp_ptr:  .dw #_level0  ;;-- Pointer of the viewport

;;=========================================
;; Map initialization
;;=========================================
map_initialize::

  ;;-- Draw the map
  ;;-- Configure the tileset
  ld hl,#_g_tileset
  call cpct_etm_setTileset2x4_asm

  ret

;;=========================================
;; Draw the map
;;=========================================
map_draw::

  ;;-- Draw the level0
  ld hl, (viewp_ptr)
  push hl
  ld hl,#0xC000
  push hl
  ld bc,#0x0000   ;;-- Tile 0,0
  ld de,#0x2028   ;;-- Height/Width in tiles (of the map)
  ld a,#0x28      ;;-- Number of tiles in the row
  call cpct_etm_drawTileBox2x4_asm  ;; Draw the map!!
  ret
```

La **inicialización** del `main.s` queda así:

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

  ;;-- Initialize the music
  ld DE, #_song_princess7
  call cpct_akp_musicInit_asm

  ;;-- Set ISR
  ld hl, #isr
  call cpct_setInterruptHandler_asm

  ;;-- Map initialization
  call map_initialize

  ;;-- Draw the map
  call map_draw

  ret
```

## Poniendo el mapa del oeste

Para implementar el scroll voy a poner el mismo mapa del vídeo. Se encuentra en el repositorio del juego [kungfuguns](https://github.com/lronaldo/kungfuguns)

El mapa que viene tiene una anchura de 320. En el vídeo usan uno de 166, así que voy a usar el mismo. Desde el tiled cambio el tamaño y genero el fichero level0_166.tmx que ya tiene ese tamaño

En el fichero map2.s se definen las constantes y se lee el nuevo mapa:

```asm
.area _DATA
.area _CODE
;;==============================================
;;==============================================
;; PRIVATE DATA
;;==============================================
;;==============================================

.include "cpctelera.h.s"
.globl _g2_tileset
.globl _g2_level0

;;-- Constants
map2_width = 166  ; Map total width
map2_height = 17  ; 

;;-- Variables
viewp_ptr:  .dw #_g2_level0  ;;-- Pointer of the viewport

;;=========================================
;; Map initialization
;;=========================================
map2_initialize::

  ;;-- Draw the map
  ;;-- Configure the tileset
  ld hl,#_g2_tileset
  call cpct_etm_setTileset2x4_asm

  ret

;;=========================================
;; Draw the map
;;=========================================
map2_draw::

  ;;-- Draw the level0
  ld hl, (viewp_ptr)
  push hl
  ld hl,#0xC000
  push hl
  ld bc,#0x0000   ;;-- Tile 0,0
  ld de,#0x1128   ;;-- Height/Width in tiles (of the map)
  ld a,#map2_width   ;;-- Number of tiles in the row
  call cpct_etm_drawTileBox2x4_asm  ;; Draw the map!!
  ret
```

También he comentado la bola que se movía, la colisión y la bala. Sólo he dejado el héroe (comecocos). Esto es lo que sale ahora:

![](https://github.com/Obijuan/DEZ80/raw/main/Wiki/RA2017-sesion-V1-5/mapa-1.png)

Los colores cambian con respecto al vídeo porque estoy usando la paleta anterior. De momento lo dejo así

## Haciendo scroll del mapa

Para hacer scroll del mapa hay que incrementar la variable `viewp_ptr`. Definimos estas dos nuevas funciones en **map2.s**:

```asm
;;=========================================
;; Checks keyboard and scrolls the map
;;=========================================
map2_update::
  ;;-- Check for key 'D' being pressed
  ld hl, #Key_D               ;;-- hl = Key_D Keycode
  call cpct_isKeyPressed_asm
  ret z

    ;;-- D is pressed
    call map2_scrollRight
  
  ret

;;=========================================
;; Scrolls the map to the right
;;=========================================
map2_scrollRight::
  ld hl, (viewp_ptr)
  inc hl
  ld (viewp_ptr), hl
  
  ret
```

Una es para **hacer scroll** y la otra para **actualizar el mapa** cuando se aprieta la tecla

Desde el main llamamos a las funciones del mapa (desde el bucle principal)

```asm
  main_loop:

    call hero_erase     ;; Erase the hero

    call hero_update     ;; Update the Hero
    call map2_update      ;; Update the map
 
    call hero_draw      ;;-- Draw the hero
    call map2_draw
  
    ;;-- Wait for the raster to finish
    call cpct_waitVSYNC_asm

    jp main_loop
```

## TODO

Usaremos un tilemap de 166 maps (de 4x4) de ancho y 17 tiles de alto. En la pantalla pintamos una anchura de 40 tiles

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

