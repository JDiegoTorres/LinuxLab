# Laboratorio 001 - Instalación de CachyOS

## Objetivo

Instalar CachyOS en un equipo físico comprendiendo las decisiones técnicas tomadas durante el proceso de instalación y los conceptos fundamentales involucrados, con el fin de construir una base sólida para los futuros laboratorios del Proyecto Maestro.

## Hardware

- Procesador: Intel Core i5-7400 (con gráficos integrados)
- Memoria RAM: 8 GB DDR3
- Almacenamiento: SSD 120 GB / HDD 1 TB
- Tarjeta gráfica: Intel HD Graphics 630 (integrada)

### Sistema Operativo instalado

- Distribución: CachyOS
- Entorno de escritorio: KDE Plasma 6.7.4
- Arquitectura: x86_64
- Firmware: UEFI

## Decisiones Técnicas

- Idioma elegido: Inglés
- Bootloader: GRUB
- Particionado: Manual
- Sistema de archivos:
    - Partición EFI: FAT32
    - Partición raíz (/): ext4
    - Partición /home: ext4
- Entorno de escritorio: KDE Plasma 6.7.4
- Partición EFI: Contiene el bootloader usado por UEFI para iniciar el sistema operativo
- Tipo de instalación: Limpia

## Conceptos Aprendidos

### UEFI

Firmware moderno encargado de iniciar el hardware y localizar el bootloader en la partición EFI para iniciar el sistema operativo.

### Bootloader

Programa que carga el kernel y transfiere el control para iniciar el sistema operativo.

### Kernel

Núcleo del sistema operativo encargado de gestionar el hardware y servir de intermediario entre el mismo y el software.

### Entorno de Escritorio (DE)

Paquete de software que proporciona al usuario una interfaz gráfica para interactuar con el sistema operativo.

### Particionado

División de un disco en diferentes secciones independientes, lo que permite separar y organizar los archivos e instalar múltiples sistemas operativos.

## Problemas encontrados

No se presentaron problemas técnicos significativos durante la instalación de CachyOS.

Las principales dificultades estuvieron relacionadas con la comprensión de algunos conceptos y opciones del instalador, especialmente el particionado, la partición EFI, el bootloader y los puntos de montaje. Estas situaciones fueron resueltas durante el proceso mediante la comprensión de la función de cada componente antes de continuar.

## Reflexión personal

### ¿Qué fue lo más importante que aprendí?

    Aprendí y profundicé en nuevos conceptos que desconocía o sobre los que no tenía una definición clara, como las particiones y los sistemas de archivos. También aprendí a tomar decisiones más conscientes y a entender los pros y contras que conlleva cada elección durante la instalación de Linux.

### ¿Qué me resultó más difícil?

    Justamente entender los nuevos conceptos que no tenía muy claros respecto a todo lo que conlleva el inicio o arranque de un sistema operativo. Gracias a esta instalación de Linux pude comprender mejor todo lo que ocurre detrás del arranque de un sistema, algo que probablemente no habría conocido de la misma manera si me hubiera quedado utilizando Windows.
