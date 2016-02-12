[<<< Back to DragonBoard™ 410c Qualcomm® Builds](https://github.com/sdrobertw/test-wiki-/wiki/Dragonboard-410c-Qualcomm-Builds)
# Dragonboard™ 410c Android Installation Guide


This Users Guide provides a general overview for getting started with Android installations on the [DragonBoard™ 410c](https://www.96boards.org/products/ce/dragonboard410c/). 

There are two primary ways to install software onto the DragonBoard™ 410c:
- SD Card
- Fastboot

**Making your way through this document is easy!**

1. Read about both installation methods
2. Choose your method
3. Choose your host machine (This is the machine you will be using throughout the process)
4. Follow your custom set of steps

If you are having trouble with this document please <a href="https://youtu.be/JoL1rQhJKuA" target="_blank">click here</a> for a video walkthrough.



***


#### Step 1: Read about both installation methods

## SD Card Method
The SD card method allows you to place a microSD card into the DragonBoard™ 410c to automatically boot and install Android onto the board. This method is generally simpler and should be used by beginners. 

This method requires the following hardware:
- DragonBoard™ 410c with power supply
- Host machine (Linux, Mac OS X, or Windows)
- MicroSD card with 4GB or more of storage
- USB Mouse and/or keyboard
- HDMI Monitor with full size HDMI cable

Skip to the [Install Android Using SD Card]() section to use this method.   

## Fastboot Method
Fastboot is supported by the board and can be used for installs.  This is for advanced users who are most likely modifying/customizing source code and will need to download such updates to the board for test/execution. 

This method requires the following hardware:
- DragonBoard™ 410c with power supply
- Host machine (Linux, Mac OS X, or Windows)
- USB to microUSB cable
- USB Mouse and/or keyboard (not required to perform flash)
- HDMI Monitor with full size HDMI cable (not required to perform flash)

Skip to the [Install Android Using Fastboot]() to use this method.

***

#### Step 2: Choose your Method

**Choose your Installation Method:**

- [**Install Android using SD Card**]()
- [**Install Android Using Fastboot**]()


***


# Install Android using SD Card
[Back to Step 2]()

#### Step 3: Choose your Host Machine

- [**Linux Host**]()
- [**Mac OSX Host**]()
- [**Windows Host**]()


***


## Linux Host

- [Getting Started]()
- [Install Image onto SD Card]()
- [Flashing SD Card Image to the DragonBoard™ 410c]()


***

This section is intended for users who would like to use the SD Card Method for Android installation with their Linux host machine.


### Getting Started

This section builds the SD Card image for the DragonBoard™ 410c. The steps in this section are executed entirely from the host PC. It is assumed that the developer is using a Linux development host.

**Step 1**: Prepare MicroSD card

Make sure you have backed up all valuable data from SD card. Everything on SD card, prior to flashing Linux image, will be lost by the end of this procedure.

**Step 2**: [Download Android SD Card Install Image](http://builds.96boards.org/releases/dragonboard410c/qualcomm/android/latest/dragonboard410c_sdcard_install_android*.zip)

**Step 3**: Unzip the downloaded install file

> Note the directory the install image was extracted to, as this will be required in the next step. There are multiple tools to unzip and extract these archives.

Your SD card and install file should be ready! In the next section we will flash your install file onto your SD card.

### Install Image onto SD Card

> Note: SD card does not need to be formatted in any special way since this procedure will write the entire image, including the partition table.

**From the command prompt on the host computer, enter the following sequence of commands:**

```shell
# cd to the directory the install file was extracted to
$ cd <extraction directory>

$ sudo dd if=db410c_sd_install_android.img of=/dev/XXX bs=4M oflag=sync status=noxfer
```

**Warning:** Executing the sync flag command as outlined above is very
important! Do not skip this step!

**Warning:** Be very careful not to overwrite your hard drive! In most
cases, XXX will be mmcblk0 or sdb.

**XXX** is the SD card device name ([Click here for instructions on how to find microSD card device name]())

**Flashing your SD card could take several minutes. Please be patient. When SD card is done flashing, eject device and move to the next section.**

### Flashing SD Card Image to the DragonBoard™ 410c

Once the image is written on the SD Card per the previous section,
perform the following steps to flash the image into the eMMC memory on
the DragonBoard™ 410c:

- Make sure DragonBoard™ 410c is unplugged
- Insert the microSD card into the DragonBoard™ 410c
- Set the S6 switch on the DragonBoard™ 410c to: `0-1-0-0` {SD Boot switch set to “ON”}
- Plug a USB keyboard and/or mouse into either of the two USB
  connectors on the DragonBoard™ 410c
  
>Note: If no mouse is used, the keys in the parenthesis on the
installer screen can be used to initiate install commands. For
example “Install(i)” would be the “i” key on the keyboard. Arrow
keys may also be used during the command initiation sequences.

- Connect an HDMI monitor to the DragonBoard™ 410c with an HDMI cable, and power
  on the monitor
- Connect the power cable to the DragonBoard™ 410c

When the board powers up, it will boot into an installer similar to the
figure below:

<img src="http://i.imgur.com/F18wlgU.png" data-canonical-src="http://i.imgur.com/F18wlgU.png" width="400" height="250"/>

- Select the image to install and then click on “Install” (or type
  “i”) and the OS will be installed into the eMMC memory on the
  DragonBoard™ 410c.

After installation completes, a “Flashing has completed and OS has
installed successfully....” message will appear on the HDMI monitor
connected to the DragonBoard™ 410c.

- Remove the SD Card and click “OK” as instructed, and the DragonBoard™ 410c will
  reboot into the newly installed OS

**First boot into Android OS should take a few minutes. Please be patient while your DragonBoard™ 410c boots up.

**Congratulations! You are now booting your newly installed OS directly
from eMMC on the DragonBoard™ 410c!**


***


## Mac OSX Host

- [Getting Started]()
- [Install Image onto SD Card]()
- [Flashing SD Card Image to the DragonBoard™ 410c]()

This section is intended for users who would like to use the SD Card Method for Android installation with their Mac OS X host machine.


### Getting Started

This section builds the SD Card image for the DragonBoard™ 410c. The steps in this section are executed entirely from the host PC. It is assumed that the developer is using a MAC OS X development host.

**Step 1**: Prepare MicroSD card

Make sure you have backed up all valuable data from SD card. Everything on SD card prior to installing image will be lost by the end of this procedure.

**Step 2**: [Download Debian SD Card Install Image](http://builds.96boards.org/releases/dragonboard410c/qualcomm/android/latest/dragonboard410c_sdcard_install_android*.zip)

**Step 3**: Unzip the downloaded install file

> Note the directory the install image was extracted to, as this will be required in the next step. There are multiple tools to unzip and extract these archives. **In most cases MAC OS X will unzip file on its on and leave it in your Downloads folder**.

Your SD card and install file should be ready! In the next section we will flash your install file onto your SD card.

### Install Image onto SD Card

> Note: SD card does not need to be formatted in any special way since this procedure will write the entire image, including the partition table.

**From the terminal on the Mac OS X host machine(press Command+Space and type in "terminal" to access terminal), enter the following sequence of commands:**

```shell
# cd to the directory the install file was extracted to
$ cd <extraction directory>

$ sudo dd if=db410c_sd_install_android.img of=/dev/XXX bs=4m
$ sudo sync
```

**NOTE:** Executing the sync flag command as outlined above is very
important! Do not skip this step!

**Warning:** Be very careful not to overwrite your hard drive! In most
cases, XXX will be disk1, disk2, etc...

**XXX** is the SD card device name ([Click here for instructions on how to find microSD card device name](https://github.com/96boards/documentation/wiki/DragonBoard410c-Linux-Install#instructions-on-how-to-find-microsd-card-devices-name-in-mac-os-x-xxx))

**Flashing your SD card could take several minutes. Please be patient. When SD card is done flashing, eject device and move to the next section.**

### Flashing SD Card Image to the DragonBoard™ 410c

Once the image is written on the SD Card per the previous section,
perform the following steps to flash the image into the eMMC memory on
the DragonBoard™ 410c:

- Make sure DragonBoard™ 410c is unplugged
- Insert the microSD card into the DragonBoard™ 410c
- Set the S6 switch on the DragonBoard™ 410c to: `0-1-0-0` {SD Boot switch set to “ON”}
- Plug a USB keyboard and/or mouse into either of the two USB
  connectors on the DragonBoard™ 410c
  
>Note: If no mouse is used, the keys in the parenthesis on the
installer screen can be used to initiate install commands. For
example “Install(i)” would be the “i” key on the keyboard. Arrow
keys may also be used during the command initiation sequences.

- Connect an HDMI monitor to the DragonBoard™ 410c with an HDMI cable, and power
  on the monitor
- Connect the power cable to the DragonBoard™ 410c

When the board powers up, it will boot into an installer similar to the
figure below:

<img src="http://i.imgur.com/F18wlgU.png" data-canonical-src="http://i.imgur.com/F18wlgU.png" width="400" height="250"/>

- Select the image to install and then click on “Install” (or type
  “i”) and the OS will be installed into the eMMC memory on the
  DragonBoard™ 410c.

After installation completes, a “Flashing has completed and OS has
installed successfully....” message will appear on the HDMI monitor
connected to the DragonBoard™ 410c.

- Remove the SD Card and click “OK” as instructed, and the DragonBoard™ 410c will
  reboot into the newly installed OS

**First boot into Android OS should take a few minutes. Please be patient while your DragonBoard™ 410c boots up.

**Congratulations! You are now booting your newly installed OS directly
from eMMC on the DragonBoard™ 410c!**


***



## Windows Host

- [Getting Started]()
- [Install Image using SD Card]()
- [Flashing SD Card Image to the DragonBoard™ 410c]()

This section is intended for users who would like to use the SD Card Method for Linux installation with their Windows host machine.

Please watch this [optional video tutorial]() (Coming soon) if you are having trouble following the document.

### Getting Started

This section builds the SD Card image for the DragonBoard™ 410c. The steps in this section are executed entirely from the host PC. It is assumed that the developer is using a Windows development host.

**Step 1**: Prepare MicroSD card

Make sure you have backed up all valuable data from SD card. Everything on SD card prior to installing image will be lost by the end of this procedure.

**Step 2**: [Download Android SD Card Install Image](http://builds.96boards.org/releases/dragonboard410c/qualcomm/android/latest/dragonboard410c_sdcard_install_android*.zip)

**Step 3**: Unzip the downloaded install file

> Note the directory the install image was extracted to, as this will be required in the next step. There are multiple tools to unzip and extract these archives.

**Step 4**: Download the [Win32DiskImager tool](http://sourceforge.net/projects/win32diskimager/)

Your SD card, install file, and necessary tools(Win32DiskImager tool) should be ready! In the next section we will flash your install file onto your SD card.


## Install Image onto SD Card

1. Open the Win32DiskImager tool, and click the folder icon (top right). Find your way to the appropriate img (This is why you need to remember the location of your extracted image.)

<img src="http://i.imgur.com/cqk6LhL.png" data-canonical-src="http://i.imgur.com/cqk6LhL.png" width="300" height="150"/>

2. Insert your microSD card into your host computer (through a USB SD card-reader, if necessary).

3. Be sure you have the correct device selected and click "write." **There may be a warning about corrupting the device. Click "Yes" to proceed.**

**Upon completion you should see the following pop-up:**

<img src="http://i.imgur.com/HzYujlw.png" data-canonical-src="http://i.imgur.com/HzYujlw.png" width="150" height="100"/>

**Flashing your SD card could take several minutes. Please be patient. When SD card is done flashing, eject device and move to the next section.**

### Flashing SD Card Image to the DragonBoard™ 410c

Once the image is written on the SD Card per the previous section,
perform the following steps to flash the image into the eMMC memory on
the DragonBoard™ 410c:

- Make sure DragonBoard™ 410c is unplugged
- Insert the microSD card into the DragonBoard™ 410c
- Set the S6 switch on the DragonBoard™ 410c to: `0-1-0-0` {SD Boot switch set to “ON”}
- Plug a USB keyboard and/or mouse into either of the two USB
  connectors on the DragonBoard™ 410c
  
>Note: If no mouse is used, the keys in the parenthesis on the
installer screen can be used to initiate install commands. For
example “Install(i)” would be the “i” key on the keyboard. Arrow
keys may also be used during the command initiation sequences.

- Connect an HDMI monitor to the DragonBoard™ 410c with an HDMI cable, and power
  on the monitor
- Connect the power cable to the DragonBoard™ 410c

When the board powers up, it will boot into an installer similar to the
figure below:

<img src="http://i.imgur.com/F18wlgU.png" data-canonical-src="http://i.imgur.com/F18wlgU.png" width="400" height="250"/>

- Select the image to install and then click on “Install” (or type
  “i”) and the OS will be installed into the eMMC memory on the
  DragonBoard™ 410c.

After installation completes, a “Flashing has completed and OS has
installed successfully....” message will appear on the HDMI monitor
connected to the DragonBoard™ 410c.

- Remove the SD Card and click “OK” as instructed, and the DragonBoard™ 410c will
  reboot into the newly installed OS

**First boot into Android OS should take a few minutes. Please be patient while your DragonBoard™ 410c boots up.

**Congratulations! You are now booting your newly installed OS directly
from eMMC on the DragonBoard™ 410c!**


***


# Install Debian Using Fastboot
[Back to Step 2]()

#### Step 3: Choose your Host Machine

- [**Linux Host**]()
- [**Mac OSX Host**]()
- [**Windows Host**]()


***


##Linux Host

- [Getting Started]()
- [Flash Bootloader into on-board eMMC]()
- [Flash Android Release]()

### Getting Started

This section will explain the fastboot method for installation of the Android images onto
the DragonBoard™ 410c. 

**Step 1**: Make sure fastboot is set up on host computer. Android SDK “Tools only” for Linux can be downloaded [here](http://developer.android.com/sdk)


- The Linux “Tools Only” SDK download does not come with fastboot, you will need to use the Android SDK Manager to install platform-tools.
- To do this follow the “SDK Readme.txt” instructions included in your SDK “Tools Only” download.

If you are still having trouble setting up fastboot, <a href="https://youtu.be/W_zlydVBftA" target="_blank">click here</a> for a short tutorial video

**Step 2**: Connect host computer to DragonBoard™ 410c

- DragonBoard™ 410c must be powered off (unplugged from power)
- Make sure microSD card slot on DragonBoard™ 410c is empty
- S6 switch on DragonBoard™ 410c must be set to ‘0-0-0-0’. All switches should be in “off” position
- Connect USB to microUSB cable from host computer to DragonBoard™ 410c

**Step 3**: Boot DragonBoard™ 410c into fastboot mode

**Please read all bullet points before attempting**

- Press and hold the Vol (-) button on the DragonBoard™ 410c, this is the S4 button. DragonBoard™ 410c should still NOT be powered on
- While holding the Vol (-) button, power on the DragonBoard™ 410c by plugging it in
- Once DragonBoard™ 410c is plugged into power, release your hold on the Vol (-) button.
- Board should boot into fastboot mode.

From the connected host machine terminal window, run the following commands:

```shell
# Check to make sure fastboot device is connected

fastboot devices
```

**At this point you should be connected to your DragonBoard™ 410c with a USB to microUSB cable. Your DragonBoard™ 410c should be booted into fastboot mode and ready to be flashed with the appropriate images.**


***


### Flash Bootloader into on-board eMMC

In this section we will continue by downloading and flashing the bootloader onto your DragonBoard™ 410c. This will be achieved by accessing and executing a script located in the downloaded bootloader folder.

**Step 1**: Download Bootloader

Bootloader zip ([Direct Download](http://builds.96boards.org/releases/dragonboard410c/linaro/rescue/latest/dragonboard410c_bootloader_emmc_android*.zip) / <a href="http://builds.96boards.org/releases/dragonboard410c/linaro/rescue/latest/" target="_blank">View Build Folder</a>)

**Step 2**: Flash Bootloader

Open up terminal and execute the following commands:

```shell
# cd to the directory the bootloader zip file was extracted
cd <extraction directory>

sudo ./flashall
```
The bootloader is now installed on the DragonBoard™ 410c!

***

### Flash Android Release

In this section we will flash all remaining parts of the operating system. In order to do this we will be using the fastboot commands that are now readily available to us in our Terminal command line.

**Step 1**: Download the following files from the latest build folder to a local folder on the host computer by clicking on the six links below:

- boot.img.tar.xz              [Download](http://builds.96boards.org/releases/dragonboard410c/qualcomm/android/latest/boot.img.tar.xz)
- system.img.tar.xz          [Download](http://builds.96boards.org/releases/dragonboard410c/qualcomm/android/latest/system.img.tar.xz)
- userdata.img.tar.xz       [Download](http://builds.96boards.org/releases/dragonboard410c/qualcomm/android/latest/userdata.img.tar.xz)
- recovery.img.tar.xz       [Download](http://builds.96boards.org/releases/dragonboard410c/qualcomm/android/latest/recovery.img.tar.xz)
- persist.img.tar.xz          [Download](http://builds.96boards.org/releases/dragonboard410c/qualcomm/android/latest/persist.img.tar.xz)
- cache.img.tar.xz           [Download](http://builds.96boards.org/releases/dragonboard410c/qualcomm/android/latest/cache.img.tar.xz)


**Step 2**: Unzip and flash all `.img` files to DragonBoard™ 410c

Host computer should still be connected to the DragonBoard™ 410c, and  DragonBoard™ 410c should still be booted into fastboot mode. 

To unzip and flash the `.img` files to the DragonBoard™ 410c, execute the following From the host PC command line:

```shell
# Check to make sure fastboot device connected.
$ sudo fastboot devices

# cd to the directory the with .img files
$ cd <extraction directory>

for f in *.tar.xz; do tar xJf $f; done
sudo fastboot flash boot boot.img
sudo fastboot flash system system.img
sudo fastboot flash userdata userdata.img
sudo fastboot flash recovery recovery.img
sudo fastboot flash persist persist.img
sudo fastboot flash cache cache.img
```

Now reboot the DragonBoard™ 410c

**Please read all bullet points before attempting**

- Unplug the power to the DragonBoard™ 410c
- Unplug the micro USB fastboot cable from DragonBoard™ 410c
- Make sure you are plugged into an HDMI monitor, keyboard and mouse
- Plug the power back into the DragonBoard™ 410c

**First boot into Android OS should take a few minutes. Please be patient while your DragonBoard™ 410c boots up.

**Congratulations! You are now booting your newly installed OS directly
from eMMC on the DragonBoard™ 410c!**

***

## Mac OSX Host

- [Getting Started]()
- [Flash Bootloader into on-board eMMC]()
- [Flash Android Release]()

### Getting Started

This section will explain the fastboot method for installation of the Linux images onto
the DragonBoard™ 410c.  

**Step 1**: Make sure fastboot is set up on host computer. Android SDK “Tools only” for Mac OS X can be downloaded [here](http://developer.android.com/sdk)

- The Mac OS X “Tools Only” SDK download does not come with fastboot, you will need to use the Android SDK Manager to install platform-tools.
- To do this follow the “SDK Readme.txt” instructions included in your SDK “Tools Only” download.

If you are still having trouble setting up fastboot, [click here]()(Coming Soon) for a short tutorial video

**Step 2**: Connect host computer to DragonBoard™ 410c

- DragonBoard™ 410c must be powered off (unplugged from power)
- Make sure microSD card slot on DragonBoard™ 410c is empty
- S6 switch on DragonBoard™ 410c must be set to ‘0-0-0-0’. All switches should be in “off” position
- Connect USB to microUSB cable from host computer to DragonBoard™ 410c

**Step 3**: Boot DragonBoard™ 410c into fastboot mode

**Please read all bullet points before attempting**

- Press and hold the Vol (-) button on the DragonBoard™ 410c, this is the S4 button. DragonBoard™ 410c should still NOT be powered on
- While holding the Vol (-) button, power on the DragonBoard™ 410c by plugging it in
- Once DragonBoard™ 410c is plugged into power, release your hold on the Vol (-) button.
- Board should boot into fastboot mode.

From the connected host machine terminal window, run the following commands:

```shell
# Check to make sure fastboot device is connected

fastboot devices
```

**At this point you should be connected to your DragonBoard™ 410c with a USB to microUSB cable. Your DragonBoard™ 410c should be booted into fastboot mode and ready to be flashed with the appropriate images.**



***


### Flash Bootloader into on-board eMMC

In this section we will continue by downloading and flashing the bootloader onto your DragonBoard™ 410c. This will be achieved by accessing and executing a script located in the downloaded bootloader folder.

**Step 1**: Download Bootloader

Bootloader zip ([Direct Download](http://builds.96boards.org/releases/dragonboard410c/linaro/rescue/latest/dragonboard410c_bootloader_emmc_android*.zip) / <a href="http://builds.96boards.org/releases/dragonboard410c/linaro/rescue/latest/" target="_blank">View Build Folder</a>)

**Step 2**: Flash Bootloader

Open up terminal and execute the following commands:

```shell
# cd to the directory the bootloader zip file was extracted
cd <extraction directory>

sudo ./flashall
```
The bootloader is now installed on the DragonBoard™ 410c!

***

### Flash Android Release

In this section we will flash all remaining parts of the operating system. In order to do this we will be using the fastboot commands that are now readily available to us in our Terminal command line.

**Step 1**: Download the following files from the latest build folder to a local folder on the host computer by clicking on the six links below:

- boot.img.tar.xz              [Download](http://builds.96boards.org/releases/dragonboard410c/qualcomm/android/latest/boot.img.tar.xz)
- system.img.tar.xz          [Download](http://builds.96boards.org/releases/dragonboard410c/qualcomm/android/latest/system.img.tar.xz)
- userdata.img.tar.xz       [Download](http://builds.96boards.org/releases/dragonboard410c/qualcomm/android/latest/userdata.img.tar.xz)
- recovery.img.tar.xz       [Download](http://builds.96boards.org/releases/dragonboard410c/qualcomm/android/latest/recovery.img.tar.xz)
- persist.img.tar.xz          [Download](http://builds.96boards.org/releases/dragonboard410c/qualcomm/android/latest/persist.img.tar.xz)
- cache.img.tar.xz           [Download](http://builds.96boards.org/releases/dragonboard410c/qualcomm/android/latest/cache.img.tar.xz)


**Step 2**: Unzip and flash all `.img` files to DragonBoard™ 410c

Host computer should still be connected to the DragonBoard™ 410c, and  DragonBoard™ 410c should still be booted into fastboot mode. 

To unzip and flash the `.img` files to the DragonBoard™ 410c, execute the following From the host PC command line:

```shell
# Check to make sure fastboot device connected.
$ sudo fastboot devices

# cd to the directory the with .img files
$ cd <extraction directory>

for f in *.tar.xz; do tar xJf $f; done
sudo fastboot flash boot boot.img
sudo fastboot flash system system.img
sudo fastboot flash userdata userdata.img
sudo fastboot flash recovery recovery.img
sudo fastboot flash persist persist.img
sudo fastboot flash cache cache.img
```

Now reboot the DragonBoard™ 410c

**Please read all bullet points before attempting**

- Unplug the power to the DragonBoard™ 410c
- Unplug the micro USB fastboot cable from DragonBoard™ 410c
- Make sure you are plugged into an HDMI monitor, keyboard and mouse
- Plug the power back into the DragonBoard™ 410c

**First boot into Android OS should take a few minutes. Please be patient while your DragonBoard™ 410c boots up.

**Congratulations! You are now booting your newly installed OS directly
from eMMC on the DragonBoard™ 410c!**


***


## Windows Host (In Progress)

- [Getting Started]()
- [Flash Bootloader into on-board eMMC]()
- [Flash Android Release]()

### Getting Started

This section will explain the fastboot method for installation of the Linux images onto
the DragonBoard™ 410c. 

**Step 1**: Make sure fastboot is set up on host computer. Android SDK “Tools only” for Windows can be downloaded [here](http://developer.android.com/sdk)

- The Windows “Tools Only” SDK download does not come with fastboot, you will need to use the Android SDK Manager to install platform-tools.
- To do this follow the “SDK Readme.txt” instructions included in your SDK “Tools Only” download.

If you are still having trouble setting up fastboot, [click here]()(Coming soon) for a short tutorial video

**Step 2**: Connect host computer to DragonBoard™ 410c

- DragonBoard™ 410c must be powered off (unplugged from power)
- Make sure microSD card slot on DragonBoard™ 410c is empty
- S6 switch on DragonBoard™ 410c must be set to ‘0-0-0-0’. All switches should be in “off” position
- Connect USB to microUSB cable from host computer to DragonBoard™ 410c

**Step 3**: Boot DragonBoard™ 410c into fastboot mode

**Please read all bullet points before attempting**

- Press and hold the Vol (-) button on the DragonBoard™ 410c, this is the S4 button. DragonBoard™ 410c should still NOT be powered on
- While holding the Vol (-) button, power on the DragonBoard™ 410c by plugging it in
- Once DragonBoard™ 410c is plugged into power, release your hold on the Vol (-) button.
- Board should boot into fastboot mode.

From the connected host machine terminal window, run the following commands:

```shell
# Check to make sure fastboot device is connected

fastboot devices
```

**At this point you should be connected to your DragonBoard™ 410c with a USB to microUSB cable. Your DragonBoard™ 410c should be booted into fastboot mode and ready to be flashed with the appropriate images.**


***


### Flash Bootloader into on-board eMMC

In this section we will continue by downloading and flashing the bootloader onto your DragonBoard™ 410c. This will be achieved by accessing and executing a script located in the downloaded bootloader folder.

**Step 1**: Download Bootloader

Bootloader zip ([Direct Download](http://builds.96boards.org/releases/dragonboard410c/linaro/rescue/latest/dragonboard410c_bootloader_emmc_android*.zip) / <a href="http://builds.96boards.org/releases/dragonboard410c/linaro/rescue/latest/" target="_blank">View Build Folder</a>)

**Step 2**: Flash Bootloader

Open up terminal and execute the following commands:

```shell
# cd to the directory the bootloader zip file was extracted
cd <extraction directory>

sudo ./flashall
```
The bootloader is now installed on the DragonBoard™ 410c!

***

### Flash Android Release

In this section we will flash all remaining parts of the operating system. In order to do this we will be using the fastboot commands that are now readily available to us in our Terminal command line.

**Step 1**: Download the following files from the latest build folder to a local folder on the host computer by clicking on the six links below:

- boot.img.tar.xz              [Download](http://builds.96boards.org/releases/dragonboard410c/qualcomm/android/latest/boot.img.tar.xz)
- system.img.tar.xz          [Download](http://builds.96boards.org/releases/dragonboard410c/qualcomm/android/latest/system.img.tar.xz)
- userdata.img.tar.xz       [Download](http://builds.96boards.org/releases/dragonboard410c/qualcomm/android/latest/userdata.img.tar.xz)
- recovery.img.tar.xz       [Download](http://builds.96boards.org/releases/dragonboard410c/qualcomm/android/latest/recovery.img.tar.xz)
- persist.img.tar.xz          [Download](http://builds.96boards.org/releases/dragonboard410c/qualcomm/android/latest/persist.img.tar.xz)
- cache.img.tar.xz           [Download](http://builds.96boards.org/releases/dragonboard410c/qualcomm/android/latest/cache.img.tar.xz)


**Step 2**: Unzip and flash all `.img` files to DragonBoard™ 410c

Host computer should still be connected to the DragonBoard™ 410c, and  DragonBoard™ 410c should still be booted into fastboot mode. 

To unzip and flash the `.img` files to the DragonBoard™ 410c, execute the following From the host PC command line:

```shell
# Check to make sure fastboot device connected.
$ sudo fastboot devices

# cd to the directory the with .img files
$ cd <extraction directory>

for f in *.tar.xz; do tar xJf $f; done
sudo fastboot flash boot boot.img
sudo fastboot flash system system.img
sudo fastboot flash userdata userdata.img
sudo fastboot flash recovery recovery.img
sudo fastboot flash persist persist.img
sudo fastboot flash cache cache.img
```

Now reboot the DragonBoard™ 410c

**Please read all bullet points before attempting**

- Unplug the power to the DragonBoard™ 410c
- Unplug the micro USB fastboot cable from DragonBoard™ 410c
- Make sure you are plugged into an HDMI monitor, keyboard and mouse
- Plug the power back into the DragonBoard™ 410c

**First boot into Android OS should take a few minutes. Please be patient while your DragonBoard™ 410c boots up.

**Congratulations! You are now booting your newly installed OS directly
from eMMC on the DragonBoard™ 410c!**

***

#End of Document

***


## Instructions on how to find microSD card devices name in Linux (XXX)

**Step 1**: Access command prompt (make sure SD card is **NOT** inserted into host PC)

**Step 2**: Run the following command

Code:

```shell    
$ df -aTh
```

Sample print out:
 
```shell   
    linaro-alip@linaro:~>$ df -aTh               
    rootfs           rootfs                  20G     19G  131M  100% /
    devtmpfs         devtmpfs               1,9G    8,0K  1,9G    1% /dev
    /dev/sda13       ext4                    20G     19G  131M  100% /
    sysfs            sysfs                     0       0     0     - /sys
    tmpfs            tmpfs                  1,9G       0  1,9G    0% /sys/fs/cgroup
    securityfs       securityfs                0       0     0     - /sys/kernel/security
    debugfs          debugfs                   0       0     0     - /sys/kernel/debug
    /dev/sda14       ext4                   384G     72G  311G   19% /home
    linaro-alip@linaro:~>$
```

**Step 3**: Insert SD card and run command again

Code:

```shell    
$ df -aTh
```

Sample print out:
   
```shell 
linaro-alip@linaro:~>$ df -aTh               
rootfs           rootfs                  20G     19G  131M  100% /
devtmpfs         devtmpfs               1,9G    8,0K  1,9G    1% /dev
/dev/sda13       ext4                    20G     19G  131M  100% /
sysfs            sysfs                     0       0     0     - /sys
tmpfs            tmpfs                  1,9G       0  1,9G    0% /sys/fs/cgroup
securityfs       securityfs                0       0     0     - /sys/kernel/security
debugfs          debugfs                   0       0     0     - /sys/kernel/debug
/dev/sda14       ext4                   384G     72G  311G   19% /home
/dev/sdb1        ext4                     8G      0M    8G    -  /media/storage
linaro-alip@linaro:~>$
```

Notice our sample print out is now detecting a new device at `/dev/sbd1`:

```shell
/dev/sdb1        ext4                     8G       -    8G    -  /media/storage
```

It is important to notice and compare the characteristics of the device to what we know about the device. In our sample we have a type ext4, 8G device with 8G free space. Our host PC has assigned it a device name of `sdb1`.
Your device name can vary, this is why you should check your list of devices before and after inserting the SD card.

It's time to continue with the flashing process.

[Click here to go back]()

## or 

**Warning:** Executing the sync flag command as outlined above is very
important! Do not skip this step!

**Warning:** Be very careful not to overwrite your hard drive! In most
cases, XXX will be mmcblk0 or sdb. This can be found by using the
following sequence:

1. Make sure the SD Card is not in the host PC
2. From the host PC terminal command line, run the following command:
```shell
   lsblk
```
3. Note the listed blocks such as sda, sdb, etc.
4. Insert the SD Card into the host PC
5. From the host PC terminal command line, run the following command:
```shell
   lsblk
```
6. There will be a new device in the list, this will be your SD Card
   identity (XXX).  It also has a size parameter that should match the size of the SD Card.

[Click here to go back]()

***


## Instructions on how to find microSD card devices name in Mac OS X (XXX)

**Step 1**: Access Terminal (make sure SD card is **NOT** inserted into host PC)

**Step 2**: Run the following command

Code:

```shell
$ diskutil list
```

Sample print out:

```shell
MacUser$ diskutil list
/dev/disk0 (internal, physical):
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:      GUID_partition_scheme                        *251.0 GB   disk0
   1:                        EFI EFI                     209.7 MB   disk0s1
   2:          Apple_CoreStorage Macintosh HD            220.7 GB   disk0s2
   3:                 Apple_Boot Recovery HD             650.0 MB   disk0s3
   4:       Microsoft Basic Data                         29.3 GB    disk0s4
/dev/disk1 (internal, virtual):
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:                  Apple_HFS MAC                    +220.4 GB   disk1
```

**Step 3**: Insert SD card and run command again

Code:

```shell    
$ diskutil list
```

Sample print out:
   
```shell 
MacUser$ diskutil list
/dev/disk0 (internal, physical):
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:      GUID_partition_scheme                        *251.0 GB   disk0
   1:                        EFI EFI                     209.7 MB   disk0s1
   2:          Apple_CoreStorage Macintosh HD            220.7 GB   disk0s2
   3:                 Apple_Boot Recovery HD             650.0 MB   disk0s3
   4:       Microsoft Basic Data                         29.3 GB    disk0s4
/dev/disk1 (internal, virtual):
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:                  Apple_HFS MAC                    +220.4 GB   disk1
                                 Logical Volume on disk0s2
                                 C5C98C5A-96EE-486D-8A68-C52108524FBD
                                 Unlocked Encrypted
/dev/disk2 (internal, physical):
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:     FDisk_partition_scheme                        *31.9 GB    disk2
   1:               Windows_NTFS Untitled                31.9 GB    disk2s1
```

Notice our sample print out is now detecting a new device as IDENTIFIER `disk2` with partition `disk2s1`:

```shell
/dev/disk2 (internal, physical):
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:     FDisk_partition_scheme                        *31.9 GB    disk2
   1:               Windows_NTFS Untitled                31.9 GB    disk2s1
```

It is important to notice and compare the characteristics of the device to what we know about the device. In our sample we have a type Windows_NTFS, 31.9G device. Our host PC has assigned it a device name of `disk2` with a partition of `disk2s1.
**Your device name can vary, this is why you should check your list of devices before and after inserting the SD card.**

It's time to continue with the flashing process.

[Click here to go back]()