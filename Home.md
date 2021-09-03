# Curso: Dominando Ensamblador del Z80

* Autor: Fran Gallego



## Nivel 1

[Vídeo 1.P01: Introducción](https://www.youtube.com/watch?v=GYwPDZaoAf4&list=PLmxqg54iaXricAK8YNxIbAAErhUaq5m7m&index=1)

## Reto 1.1

* Código máquina: `3E 88 32 00 C0 18 FE`
* Almacenado en dirección `0x4000`
* Resultado de la ejecución:

![](https://github.com/Obijuan/DEZ80/raw/main/Wiki/Nivel-01/Reto-1.1/pant-01.png)


* Programa desensamblado:
```asm
LD A,#88
LD (#C000),A
JR #4005
```

![](https://github.com/Obijuan/DEZ80/raw/main/Wiki/Nivel-01/Reto-1.1/pant-02.png)


