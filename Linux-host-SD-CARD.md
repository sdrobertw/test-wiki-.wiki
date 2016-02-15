## Linux Host

This section show how to install the Linaro based Debian operating system to your DragonBoard™ 410c using a Linux host computer.
***

- [**Step 1**: Prepare MicroSD card](https://github.com/sdrobertw/test-wiki-/wiki/Linux-host-SD-CARD#step-1-prepare-microsd-card)
- [**Step 2**: Find SD Card Device name](https://github.com/sdrobertw/test-wiki-/wiki/Linux-host-SD-CARD#step-2-find-sd-card-device-name)
- [**Step 3**: Download _Debian SD Card Install Image_](https://github.com/sdrobertw/test-wiki-/wiki/Linux-host-SD-CARD#step-3-download-debian-sd-card-install-image)
- [**Step 4**: Unzip _Debian SD Card Install Image_](https://github.com/sdrobertw/test-wiki-/wiki/Linux-host-SD-CARD#step-4-unzip-debian-sd-card-install-image)
- [**Step 5**: Go to directory with _Debian SD Card Install Image_ folder using Terminal](https://github.com/sdrobertw/test-wiki-/wiki/Linux-host-SD-CARD#step-5-go-to-directory-with-debian-sd-card-install-image-folder-using-terminal)
- [**Step 6**: Locate SD Card Install Image](https://github.com/sdrobertw/test-wiki-/wiki/Linux-host-SD-CARD#step-6-locate-sd-card-install-image)
- [**Step 7**: Install Image onto SD Card](https://github.com/sdrobertw/test-wiki-/wiki/Linux-host-SD-CARD#step-7-install-image-onto-sd-card)
- [**Step 8**: Prepare DragonBoard™ 410c with SD card](https://github.com/sdrobertw/test-wiki-/wiki/Linux-host-SD-CARD#step-8-prepare-dragonboard-410c-with-sd-card)
- [**Step 9**: Install Linaro/Debian onto DragonBoard™ 410c](https://github.com/sdrobertw/test-wiki-/wiki/Linux-host-SD-CARD#step-9-install-linarodebian-onto-dragonboard-410c)

***

####**Step 1**: Prepare MicroSD card

- Ensure data from mircoSD card is backed up
- Everything on microSD card will be lost by the end of this procedure.

####**Step 2**: Find SD Card Device name

- Use host computer
- Open "Terminal" application
- Remove SD card from host computer and run the following command:
```shell
lsblk
```
- Note all recognized disk names
- **Insert SD card** and run the following command (again):
```shell
lsblk
```
- Note the newly recognized disk. This will be your SD card.
- **Remember** your SD card device name, it will be needed in **Step 7**.

####**Step 3**: Download _Debian SD Card Install Image_

- Debian SD Card Install Image
   - [Direct Download]() - Downloads pre-built SD Card image directly without leaving wiki
   - [Build Folder]() - Take you to build folder located at builds.96Boards.org
- Remember the directory where file is downlaoded

####**Step 4**: Unzip _Debian SD Card Install Image_

- When unzipped, this download will be a folder with the falling contents
   - Linaro/Debian Install Image (.img)
   - Readme

####**Step 5**: Go to directory with _Debian SD Card Install Image_ folder using Terminal

- Use host computer
- Open "Terminal" application
- `cd` to the directory with your unzipped **Debian SD Card Install Image**

```shell
cd <extraction directory>

#Example: 
#<extraction directory> = /home/YourUserName/Downloads
#For this example we assume the "Debian SD Card Install Image" is in the Downloads folder.
cd /home/YourUserName/Downloads
```

####**Step 6**: Locate SD Card Install Image

- Make sure you are in the extraction directory

**Unzipped Debian SD Card download will be a folder. This folder should be listed in your directory. Type `ls` from command line for a list of files that can be found in your current directory**:

```shell
ls

#output
dragonboard410c_sdcard_install_debian-XX
```

- Unzipped folder should be called dragonboard410c_sdcard_install_debian-XX, where XX represents the Debian release number
- `cd` into this directory

```shell
cd dragonboard410c_sdcard_install_debian-XX
```

- Inside this folder you will find the install image
   - `db410c_sd_install_debian.img`
- This `.img` file is what will be flashed to your SD Card.

####**Step 7**: Install Image onto SD Card

**Checklist:**

- SD card inserted into host computer
- Recall SD Card device name from [**Step 2**](https://github.com/sdrobertw/test-wiki-/wiki/Linux-host-SD-CARD#step-2-find-sd-card-device-name)
- From within the dragonboard410c_sdcard_install_debian-XX folder, using the Terminal execute the following commands:

**Execute:**

```shell
sudo dd if=db410c_sd_install_debian.img of=/dev/XXX bs=4M oflag=sync status=noxfer
```

**Note:**

- `if=db410c_sd_install_debian.img`: should match the name of the image that was downloaded.
- `of=/dev/XXX`: XXX should match the name of the SD Card device name from [**Step 2**](https://github.com/sdrobertw/test-wiki-/wiki/Linux-host-SD-CARD#step-2-find-sd-card-device-name). Be sure to use the device name with out the partition.
- This command will take some time to execute. Be patient and avoid tampering with the terminal until process has ended.
- Once SD card is done flashing, remove from host computer and set aside for **Step 8**

####**Step 8**: Prepare DragonBoard™ 410c with SD card

- Make sure DragonBoard™ 410c is unplugged from power
- Set S6 switch on DragonBoard™ 410c to `0-1-0-0`, "SD Boot switch" should be set to "ON".
   - Please see "1.1 Board Overview" on page 7 from [DragonBoard™ 410c Hardware Manual](http://linaro.co/96b-hwm-db) if you cannot find S6
- Connect an HDMI monitor to the DragonBoard™ 410c with an HDMI cable, and power on the monitor
- Plug a USB keyboard and/or mouse into either of the two USB connectors on the DragonBoard™ 410c
- Insert the microSD card into the DragonBoard™ 410c
- Plug power adaptor into DragonBoard™ 410c, wait for board to boot up.

####**Step 9**: Install Linaro/Debian onto DragonBoard™ 410c

<img src="http://i.imgur.com/F18wlgU.png" data-canonical-src="http://i.imgur.com/F18wlgU.png" width="400" height="250"/>

- If **Steps 1 - 8** were followed correctly, the above screen should be visible from your DragonBoard™ 410c
- Select the image to install and click “Install” (or type “i”). OS will be installed into the eMMC memory
- This process can take a few minutes to complete
- Upon completion, “Flashing has completed and OS has installed successfully....” message will appear.

Before clicking "OK":

- Remove the SD Card
- Set S6 switch on DragonBoard™ 410c to `0-0-0-0`, all switches should be set to "OFF"
- Now click "OK" button and allow DragonBoard™ 410c to reboot.

**Congratulations! You are now booting your newly installed operating system directly from eMMC on the DragonBoard™ 410c!**