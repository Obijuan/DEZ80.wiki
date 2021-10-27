# Contenidos

* [Sesión V1-5.1: Revisión de dudas y Consejos en ensamblador Z80](#sesi%C3%B3n-v1-51-revisi%C3%B3n-de-dudas-y-consejos-en-ensamblador-z80)  
* [Sesión V1-5.2: Efecto de scroll por software en ensamblador Z80](#sesi%C3%B3n-v1-52-efecto-de-scroll-por-software-en-ensamblador-z80)  
  * [Llevando el mapa a map.s](#llevando-el-mapa-a-maps)  
  * [Poniendo el mapa del oeste](#poniendo-el-mapa-del-oeste)  
  * [Haciendo Scroll del mapa](#haciendo-scroll-del-mapa)  
* [Sesión V1-5.3: Scroll por software + doble buffer en ensamblador z80](#sesi%C3%B3n-v1-53-scroll-por-software--double-buffer-en-ensamblador-z80)  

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

Como estamos usando el teclado, hay que incluir en map2.s el fichero de las constantes el teclado. Sin embargo, como también se usa en hero.s, hay un buffer que se redefine y da error. Para solucionarlo hay que copiar el fichero keyboard.s de cpctelera a nuestra carpeta de proyectos con el nombre `keyboard.s.h`, y eliminar esta línea:

```asm
_cpct_keyboardStatusBuffer:: .ds 10
```

¡Nuestro programa ya hace scroll!

![](https://github.com/Obijuan/DEZ80/raw/main/Wiki/RA2017-sesion-V1-5/scroll-01.gif)

El problema que hay ahora es que va **3 veces más lento!!!***. Este scroll pesa mucho

# Sesión V1-5.3: Scroll por software + double buffer en ensamblador Z80

* [Vídeo 22. Scroll por software + double buffer en ensamblador Z80](https://www.youtube.com/watch?v=xMKCECUQs04&list=PLmxqg54iaXrjA0wzZmc_HDeZxs-vDwDFS&index=22)

[![Click to see the youtube video](http://img.youtube.com/vi/xMKCECUQs04/0.jpg)](https://www.youtube.com/watch?v=xMKCECUQs04&list=PLmxqg54iaXrjA0wzZmc_HDeZxs-vDwDFS&index=22)

## TODO
