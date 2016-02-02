[<<<Back to DragonBoard 410c Home](https://github.com/sdrobertw/test-wiki-/wiki)
# Dragonboard 410c Linux Installation Guide

This Users Guide provides a general overview for getting started with Linux installations on the [DragonBoard 410c](https://www.96boards.org/products/ce/dragonboard410c/). 

There are two primary ways to install software onto the DragonBoard 410c:
- SD Card
- Fastboot

## SD Card Method
The SD card method allows you to place a microSD card into the board to automatically boot and install the Linux Desktop onto the board.  

See the [Install Debian Using SD Card]() section to use this method.   

## Fastboot Method
Fastboot is supported by the board and can be used for installs.  This is for advanced users who are most likely modifying/customizing source code and will need to download such updates to the board for test/execution. When installing Debian using Fastboot, you will have the option to install either the Developer(console-only) image, or the LXDE(Desktop) image.  

> **Note:** When installing Debian using the SD Card method, LXDE(Desktop) install is currently the only option, > Fastboot is the only way to attain a Console-only Debian install.

See [Install Debian Using Fastboot]() to use this method.

***

**Table of Contents**

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [**Install Debian using SD Card**]()
  - [Overview]()
  - [Linux]()
    - [Getting Started]()
    - [Installing Image using an SD Card Image]()
    - [Flashing the SD Card Image to the DB410c]()
  - [Mac OSX]()
    - [Getting Started]()
    - [Installing Image using an SD Card Image]()
    - [Flashing the SD Card Image to the DB410c]()
  - [Windows]()
    - [Getting Started]()
    - [Installing Image using an SD Card Image]()
    - [Flashing the SD Card Image to the DB410c]()
- [**Install Debian Using Fastboot**]()
  - [Overview]()
  - [Linux]()
    - [Getting Started]()
    - [Flash the bootloader into on-board eMMC]()
    - [Flash the Linaro/Debian release]()
  - [Mac OSX]()
    - [Getting Started]()
    - [Flash the bootloader into on-board eMMC]()
    - [Flash the Linaro/Debian release]()
  - [Windows]()
    - [Getting Started]()
    - [Flash the bootloader into on-board eMMC]()
    - [Flash the Linaro/Debian release]()

<!-- END doctoc generated TOC please keep comment here to allow auto update -->
***