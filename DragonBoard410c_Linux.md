[<<<Back to DragonBoard 410c Home]()
# Dragonboard 410c Linux Installation Guide

This Users Guide provides a general overview for getting started with Linux installations on the [DragonBoard 410c](https://www.96boards.org/products/ce/dragonboard410c/). 

There are two primary ways to install software onto the DragonBoard 410c:
- SD Card
- Fastboot

## SD Card Method
The SD card method allows you to place a microSD card into the board to automatically boot and install the Linux Desktop onto the board.  See the [Installing Image using an SD Card Image]() section to use this method.   

## Fastboot Method
Fastboot is supported by the board and can be used for installs.  This is for advanced users who are most likely modifying/customizing source code and will need to download such updates to the board for test/execution. See [Install Debian Using Fastboot]() to use this method.  When installing Debian using Fastboot, you will have the option to install either the Developer(console-only) image, or the LXDE(Desktop) image.  

Note: When installing Debian using the SD Card method, LXDE(Desktop) install is currently the only option, Fastboot is the only way to attain a Console-only Debian install.
This document also contains additional supporting sections such as [Setting Up the UART console](#setting-up-the-uart-console) and [creating and installing a rescue image](#create--install-a-rescue-image) in the case that the board experiences an irrecoverable error and no longer functions. 