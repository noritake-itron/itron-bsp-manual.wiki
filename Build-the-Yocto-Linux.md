### [Noritake-Itron Board Support Platform User Manual](https://github.com/noritake-itron/itron-bsp-manual/wiki)
# Build the Yocto Linux
---
###### *[<< back to Home](https://github.com/noritake-itron/itron-bsp-manual/wiki/Home)*

---
## Index
* [Setting a development environment](#Setting-a-development-environment)
* [Itron BSP platform](#Itron-BSP-platform)
* [Supported Yocto features and options](#Supported-Yocto-features-and-options)

---
###### *[ << . ](#Noritake-Itron-Board-Support-Platform-User-Manual) [1](#Setting-a-development-environment) [ . >> ](#Itron-BSP-platform)*
---

## Setting a development environment

### Supported Linux distributions

The full list of the Linux distributions that is suitable for lates Yocto Project development is referenced here.

[Yocto Project Quick Start](https://www.yoctoproject.org/docs/latest/yocto-project-qs/yocto-project-qs.html#the-linux-distro)

[Yocto Project Reference Manual](https://www.yoctoproject.org/docs/latest/ref-manual/ref-manual.html#detailed-supported-distros)

For Yocto Warrior we recommend using Ubuntu 16.04 64-bit on a physical PC or inside a Virtual Machine:

[Click here to set up Ubuntu Linux OS on a virtual machine for Windows](https://bitbucket.org/noritake-itron/itron-bsp-manual/wiki/setting-up-ubuntu-linux-on-a-virtual-machine)

### Installation recommendations

* Set the number of CPUs to maximum possible
* Set the memory size to at least 4GB.
* Set the disk size to be at least 200GB. 300GB is better.
* Use Bridge for networking.
* Install the VMWare tools.
* If you have an extra hard drive you can use it as a physical partition and set your home directory to it.
* Update Ubuntu right after the first login.

### Required packages

Follow the links below and install all required packages on your machine.

[Yocto Project Quick Start](https://www.yoctoproject.org/docs/latest/yocto-project-qs/yocto-project-qs.html#packages)

[Yocto Project Reference Manual](https://www.yoctoproject.org/docs/2.5/ref-manual/ref-manual.html#required-packages-for-the-host-development-system)


Please make sure your host PC is running Ubuntu 16.04 64-bit and install the following packages:

```
sudo apt-get install gawk wget git diffstat unzip texinfo gcc-multilib \
build-essential chrpath socat cpio python python3 python3-pip python3-pexpect \
xz-utils debianutils iputils-ping libsdl1.2-dev xterm
```

```
sudo apt-get install autoconf libtool libglib2.0-dev libarchive-dev python-git \
sed cvs subversion coreutils texi2html docbook-utils python-pysqlite2 \
help2man make gcc g++ desktop-file-utils libgl1-mesa-dev libglu1-mesa-dev \
mercurial automake groff curl lzop asciidoc u-boot-tools dos2unix mtd-utils pv \
libncurses5 libncurses5-dev libncursesw5-dev libelf-dev zlib1g-dev
```

---
###### *[ << . ](#Setting-a-development-environment) [2](#Itron-BSP-platform) [ . >> ](#Supported-Yocto-features-and-options)*
---

## Itron BSP platform

### Repo installation

To get the BSP (Board Support Package) you need to have `repo` - the multiple git repository tool - installed.

Repo is a tool built on top of Git. Repo helps manage many Git repositories, does the uploads to revision control systems, and automates parts of the development workflow.

Install the `repo` utility:

```
$ mkdir ~/bin
$ curl http://commondatastorage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
$ chmod a+x ~/bin/repo
```

### Download Yocto Warrir BSP for TX modules

Download the BSP source:
```
$ PATH=${PATH}:~/bin
$ mkdir ~/itron-fslc-yocto
$ cd ~/itron-fslc-yocto
$ repo init -u https://github.com/noritake-itron/itron-bsp-platform.git -b fsl-warrior
$ repo sync -j4
```

At the end of the commands, you have every metadata you need to start work with.
You can use any directory to host your build.
The source code is checked out at `itron-fslc-yocto/sources`.

#### Update Yocto Warrior BSP

To update BSP sources please use the following command:

```
$ repo sync -j4
```

---
######*[ << . ](#Itron-BSP-platform) [4](#Supported-Yocto-features-and-options) [ . >> ](#markdown-header-5)*
---

## Supported Yocto features and options