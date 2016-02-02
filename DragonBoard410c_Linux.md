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

> **Note:** When installing Debian using the SD Card method, LXDE(Desktop) install is currently the only option,  Fastboot is the only way to attain a Console-only Debian install.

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

## Overview

This section provides information about the installation of pre-built Android or Debian SD card images onto the DragonBoard™ 410c. This installation method targets the following user/developer use-cases:

Just getting familiar with the DragonBoard™ 410c
A user that wants to extend the Debian or Android installation by adding new packages or applications. This user is using the DragonBoard™ 410c as an end product, like a lightweight desktop, etc.
For a user / developer that plans to be extending the functionality through adding his or her own code and will be downloading many iterative experimental versions of self-compiled OS’s, it is recommended to go directly to the Install Android or Debian Using Fastboot section of this document.

This SD card image includes a flashing program (herein referred to as ”FT” for “Flashing Tool”) that will be executed from the DragonBoard™ 410c (herein referred to interchangeably with “the DB410c”), and doesn't require any specific equipment on the developers Linux-based development system (herein referred to as the “host PC”).

The FT will execute from the DB410c and provide a very simple way to install target software once the SD Card has been created as shown in the next section. It can be configured to install Android or Debian into the target eMMC memory, subsequently allowing the target to directly boot into the OS installed, and no longer requiring the SD Card.

Once the SD card image is written to a microSD card on your host PC, you simply need to insert the microSD card in the microSD Card slot on the DragonBoard ™ 410c, setup the board to boot from SD (instead of eMMC), and boot it by turning on the power. The following three sections walk a developer through this process.