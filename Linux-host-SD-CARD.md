## Linux Host

In this section we will install the Linaro based Debian operating system to your DragonBoard™ 410c.

***

**Some Useful Terminology**:
- **Terminal**: Command line tool
- **Directory**: File system cataloging structure (Folder), which can contain files and/or other folders.
- **Extraction Directory**: Is the directory where an unzipped file can be found. In our case the unzipped image file
- **lsblk**: Lists information about all available or the specified block devices
- **cd**: Change Directory

***

**Step 1**: Prepare MicroSD card

- Ensure data from mircoSD card is backed up
- Everything on microSD card will be lost by the end of this procedure.

**Step 2**: Find SD Card Device name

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

**Step 3**: Download _Debian SD Card Install Image_

- Debian SD Card Install Image
   - [Direct Download]() - Downloads pre-built SD Card image directly from this wiki
   - [Build Folder]() - Take you to build folder located at builds.96Boards.org
- Remember the directory where file is downlaoded

**Step 4**: Unzip _Debian SD Card Install Image_

**Step 5**: Go to directory with _Debian SD Card Install Image_ folder using Terminal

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

**Step 6**: Install Image onto SD Card

- Use host computer
- Use "Terminal" application
- Make sure you are in the extraction directory

**Unzipped "Debian SD Card Install Image" folder should be listed in your directory. Type `ls` from command line for a list of files that can be found in your current directory**:

```shell
ls

#output
dragonboard410c_sdcard_install_debian-XX
```

- dragonboard410c_sdcard_install_debian-XX, where XX represents the Debian release number
- `cd` into this directory

```shell
cd dragonboard410c_sdcard_install_debian-XX
```

- Inside this folder you will find the install image
   - `db410c_sd_install_debian.img`
- This `.img` file is what will be flashed to your SD Card.

**Step 7**:




