|   **CE Debian RPB - 16.03**   |    **CE AOSP RPB - 16.03**<br>(Developer Preview) |  OpenEmbedded |
|:-----------------------------:|:---------------------------:|:-:|
|    <a href="https://github.com/96boards/documentation/wiki/DragonBoard™-410c-RP-Download#your-build-choice" target="_blank">Install instructions</a>   |   <a href="https://github.com/96boards/documentation/wiki/DragonBoard™-410c-RP-Download#your-build-choice-1" target="_blank">Install instructions</a>  | 1  |
|    <a href="https://github.com/linaro/documentation/wiki/DragonBoard™-410c-RPB-Debian-Build-Source-16.03" target="_blank">Build from source</a>      |    <a href="https://github.com/Linaro/documentation/wiki/DragonBoard™-410c-RPB-AOSP-Build-Source-16.03" target="_blank">Build from source</a>    | 2 |
|       [Known issues](https://github.com/linaro/documentation/wiki/RPB-16.03-Known-Issues#dragonboard-410c)        |      [Known issues](https://github.com/linaro/documentation/wiki/RPB-16.03-Known-Issues#dragonboard-410c)       |  3  |
|        [Test Report](https://builds.96boards.org/releases/reference-platform/debian/dragonboard410c/16.03/CE-Debian-RPB-16.03-Dragonboard410c-TestReport.pdf)        |       [Test Report](https://builds.96boards.org/releases/reference-platform/aosp/dragonboard410c/16.03/CE-AOSP-RPB-16.03-DB410c-TestReport.pdf)       |  4  |

**to be paired with the each CE - RPB** above table is a mock.

***

## OpenEmbedded and Yocto Project

In this guide you will learn where to acquire, and how to build a variety of DragonBoard 410c distributions using OpenEmbedded. Users should have a basic understanding of OpenEmbedded and/or Yocto project, and should be comfortable with building from source.

It is recommended to read through the documentation before proceeding with this guide:

- http://openembedded.org/wiki/Main_Page
- http://yoctoproject.org/
- https://www.yoctoproject.org/documentation

[Click here]() - To learn more about the layers used by the DragonBoard 410c OpenEmbedded Reference Platform Build

***

## Contents

- [Update host system](#update-96boards-system)
- [Install package dependencies](#install-package-dependencies)
- [Set up development environment](#set-up-development-environment)
- [Build images](#build-images)
- [Flash image to 96Boards](#flash-image-to-996Boards)

***

## Update host system

The package list and versions on your host machine could be out of date. It is important to run a few commands prior to moving to the next step.

These commands will help us make sure everything on the host machine is current:

- **apt-get update**: Downloads package lists from online repositories and "updates" them to get information on the newest versions of packages and their dependencies.
- **apt-get upgrade**: Fetches and installs newest package versions which currently exist on the system. APT must know about these new versions by way of 'apt-get update'
- **apt-get dist-upgrade**: In addition to performing the function of upgrade, this option also intelligently handles changing dependencies with new versions of packages

**Commands:**

```shell
$ sudo apt-get update

$ sudo apt-get upgrade

$ sudo apt-get dist-upgrade
```

Note: If at any point during this process you are prompted with a 'Y/N', select Y and press Enter.

***

In order to successfully set up your build environment, you will need to install the following package dependencies.

**Step 1**: You will need git installed on your Linux host machine

`$ sudo apt-get install git`

**Step 2**: Visit the OpenEmbedded (Getting Started) wiki to see which distribution specific dependencies you will need

http://www.openembedded.org/wiki/Getting_started

**Step 3**: Install 96Boards specific dependencies (Case specific)

Setting up the build environment will first search for `whiptail`, if it is not present then it will search for `dialog`. You only need one of the following packages to ensure your setup-environement runs correctly:


`$ sudo apt-get install whiptail`

or

`$ sudo apt-get install dialog`

**Please Note**: If you are running Ubuntu 16.04 you will need to add the following line to your `/etc/apt/sources.list`

`deb http://archive.ubuntu.com/ubuntu/ xenial universe`

```shell
$ cd /etc/apt/
#vim text editor is used in this example
#sudo is used to allow editing, sources.list is set to read only
$ sudo vim sources.list
```

All required dependencies should now be installed on your host environment, you are ready to begin your build environment setup.

***

## Set up development environment

**Set up repo**

The Qualcomm BSP layer can be used with any OE based distribution, such as Poky. The following instructions are provided to get started with 96boards Open Embedded Reference Software Platforms.

To manage the various git trees and the OpenEmbedded environment, a repo manifest is provided. If you do not have repo installed on your host machine, you first need to install it, using the following instructions (or similar):

```shell
mkdir -p ${HOME}/bin
curl https://storage.googleapis.com/git-repo-downloads/repo > ${HOME}/bin/repo
chmod a+x ${HOME}/bin/repo
export PATH=${HOME}/bin:${PATH}
```

**Initialize your Build Invironments**

```shell
mkdir oe-qcom && cd oe-qcom
repo init -u https://github.com/96boards/oe-rpb-manifest.git -b jethro
repo sync
source setup-environment [<build folder>]
```

After the command repo sync returns, all the OpenEmbedded recipes have been downloaded locally.
you will be prompted to choose the target machine, **pick dragonboard-410c**
you will be prompted to choose the distro, for now, it is recommended to use **rpb**

The script `setup-environment` will create default configuration files in /conf, you can inspect them and modify them if needed. Note that `conf/local.conf` and `conf/bblayers.conf` are symlink, and under source control. It is generally better not to modify them, and use `conf/site.conf` and `conf/auto.conf` instead.

**Steps:**

**Step 1:** From `source setup-environment` GUI, choose dragonboard-410

**Step 2:** You will be prompted with the option to read the EULA License Agreement.

```shell
Would you like to read the EULA ? (y/n)
```

You must read this agreement and accept the terms at the end

```shell
Do you accept the EULA you just read? (y/n)
```

**Step 3:** Now that you have set up your build environment you will be presented with a list showing your configurations. For example:

```shell
MACHINE = "dragonboard-410c"
SDKMACHINE = "x86_64"
DISTRO = "rpb"
```

Any of these configurations can be changed by going into the `/conf` folder and editing the `auto.conf` file. You can also edit these directly from within the folder with setup-environement with the following commands:

```shell
MACHINE=<Machine choice> . ./setup-environment
SDKMACHINE=<SDK machine choice> . ./setup-environment
DISTRO=<Distro choice> . ./setup-environment 
```

**Step 4:** You will also be presented a list of targets:

```shell
Some of common targets are:
	rpb-console-image
	rpb-desktop-image
	rpb-wayland-image
	core-image-base
	core-image-minimal
```

These targets will differ depending on the DISTRO you have chosen. For this example, with `DISTRO = "rpb"` you will have the choice between `rpb-console-image` and `rpb-desktop-image`

Choose your target and proceed to building your image.

***

## Build images

To build a console image, you can run:

```shell
$ bitbake rpb-console-image
```

At the end of the build, your build artifacts will be found in tmp-eglibc/deploy/images/dragonboard-410c. The two artifacts you will use to update your DragonBoard are:

- rpb-console-image-dragonboard-410c.ext4.gz and
- boot-dragonboard-410c.img

***

## Flash image to 96Boards

Link to Fastboot process (already written)

***

RPB: desktop image will most likely use X11
Wayland: includes Wayland and Weston as the default compositor. Wayland refers to a protocol
Weston is an implementation of it.