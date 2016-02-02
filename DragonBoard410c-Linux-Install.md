[<<<Back to DragonBoard™ 410c Home](https://github.com/sdrobertw/test-wiki-/wiki)
# Dragonboard™ 410c Linux Installation Guide

This Users Guide provides a general overview for getting started with Linux installations on the [DragonBoard™ 410c](https://www.96boards.org/products/ce/dragonboard410c/). 

There are two primary ways to install software onto the DragonBoard™ 410c:
- SD Card
- Fastboot

Making your way through this document is easy!

1. Read about both installation methods
2. Choose your method
3. Choose your host machine (This is the machine you will be using throughout the process)
4. Follow your custom set of steps

***

#### Step 1: Read about both installation methods

## SD Card Method
The SD card method allows you to place a microSD card into the board to automatically boot and install the Linux Desktop onto the board.  

See the [Install Debian Using SD Card]() section to use this method.   

## Fastboot Method
Fastboot is supported by the board and can be used for installs.  This is for advanced users who are most likely modifying/customizing source code and will need to download such updates to the board for test/execution. When installing Debian using Fastboot, you will have the option to install either the Developer(console-only) image, or the LXDE(Desktop) image.  

> **Note:** When installing Debian using the SD Card method, LXDE(Desktop) install is currently the only option,  Fastboot is the only way to attain a Console-only Debian install.

See [Install Debian Using Fastboot]() to use this method.

***

#### Step 2: Choose your Method

**Choose your Installation Method:**
<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [**Install Debian using SD Card**](https://github.com/sdrobertw/test-wiki-/wiki/DragonBoard410c-Linux-Install#install-debian-using-sd-card)
- [**Install Debian Using Fastboot**](https://github.com/sdrobertw/test-wiki-/wiki/DragonBoard410c-Linux-Install#install-debian-using-fastboot)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->
***

# Install Debian using SD Card
[Back to Table of Contents](https://github.com/sdrobertw/test-wiki-/wiki/DragonBoard410c-Linux-Install#table-of-contents)


- [Overview](https://github.com/sdrobertw/test-wiki-/wiki/DragonBoard410c_Linux#overview)
- [Linux Host](https://github.com/sdrobertw/test-wiki-/wiki/DragonBoard410c_Linux#linux-host)
- [Mac OSX Host]()
- [Windows Host]()

## Overview
[Back to Table of Contents](https://github.com/sdrobertw/test-wiki-/wiki/DragonBoard410c-Linux-Install#table-of-contents)

This section provides information for users who intend on using the _pre-built Debian SD card image_ for OS installation on the DragonBoard™ 410c. 

**The SD card installation method targets users/developers who would like to:**

- Gain familiarity with the DragonBoard™ 410c.
- Extend Debian installation by adding new packages or applications. 
- Use the DragonBoard™ 410c as an end product such as a lightweight desktop.

This SD card image includes a flashing program (also referred to as "Flashing Tool”) that will be executed from the DragonBoard™ 410c (also referred to as “the DB410c”). 

**The following materials are required to execute this method:**

- <a href="https://en.wikipedia.org/wiki/Secure_Digital" target="_blank">**MicroSD card**</a> with SD card adaptor, 4GB storage or greater.
- **Host PC** (Linux, Mac OSX, or Windows). **Host PC must have SD card slot or adaptor**.

The Flashing Tool will execute from the DragonBoard™ 410c and provide a very simple way to install target software once the SD Card has been created as shown in the next section. It can be configured to install Debian into the target eMMC memory, subsequently allowing the target to directly boot into the OS installed, and no longer requiring the SD Card.

Once the SD card image is written to a microSD card on your host PC, you simply need to insert the microSD card in the microSD Card slot on the DragonBoard ™ 410c, setup the board to boot from SD (instead of eMMC), and boot it by turning on the power. The following three sections walk a developer through this process.

***

## Linux Host
[Back to Table of Contents](https://github.com/sdrobertw/test-wiki-/wiki/DragonBoard410c-Linux-Install#table-of-contents)

- [Getting Started]()
- [Installing Image using an SD Card]()
- [Flashing SD Card Image to the DragonBoard™ 410c]()

This section is intended for users who would like to use the SD Card Method for Linux installation with their Linux host machine.

### Getting Started

This section builds the SD Card image for the DragonBoard ™ 410c. The steps in this section are executed entirely from the host PC. It is assumed that the developer is using a Linux development host.

**Step 1**: Prepare MicroSD card

- Insert microSD card into host machine. 
- Erase all data from microSD card.

**Step 2**: Download Debian Image

[Debian SD Card Install Image](http://builds.96boards.org/releases/dragonboard410c/linaro/debian/latest/dragonboard410c_sdcard_install_debian*.zip) 

## Mac OSX Host
[Back to Table of Contents](https://github.com/sdrobertw/test-wiki-/wiki/DragonBoard410c-Linux-Install#table-of-contents)

- [Getting Started]()
- [Installing Image using an SD Card]()
- [Flashing SD Card Image to the DragonBoard™ 410c]()

## Windows Host
[Back to Table of Contents](https://github.com/sdrobertw/test-wiki-/wiki/DragonBoard410c-Linux-Install#table-of-contents)

- [Getting Started]()
- [Installing Image using an SD Card]()
- [Flashing SD Card Image to the DragonBoard™ 410c]()


# Install Debian Using Fastboot
[Back to Table of Contents](https://github.com/sdrobertw/test-wiki-/wiki/DragonBoard410c-Linux-Install#table-of-contents)

- [Overview]()
- [Linux Host]()
- [Mac OSX Host]()
- [Windows Host]()

## Overview
[Back to Table of Contents](https://github.com/sdrobertw/test-wiki-/wiki/DragonBoard410c-Linux-Install#table-of-contents)

##Linux Host
[Back to Table of Contents](https://github.com/sdrobertw/test-wiki-/wiki/DragonBoard410c-Linux-Install#table-of-contents)

- [Getting Started]()
- [Installing Image using an SD Card]()
- [Flashing SD Card Image to the DragonBoard™ 410c]()

### Getting Started

### Flash Bootloader into on-board eMMC

### Flash Linaro/Debian Release

## Mac OSX Host
[Back to Table of Contents](https://github.com/sdrobertw/test-wiki-/wiki/DragonBoard410c-Linux-Install#table-of-contents)

- [Getting Started]()
- [Installing Image using an SD Card]()
- [Flashing SD Card Image to the DragonBoard™ 410c]()

### Getting Started

### Flash Bootloader into on-board eMMC

### Flash Linaro/Debian Release

## Windows Host
[Back to Table of Contents](https://github.com/sdrobertw/test-wiki-/wiki/DragonBoard410c-Linux-Install#table-of-contents)

- [Getting Started]()
- [Installing Image using an SD Card]()
- [Flashing SD Card Image to the DragonBoard™ 410c]()

### Getting Started

### Flash Bootloader into on-board eMMC

### Flash Linaro/Debian Release