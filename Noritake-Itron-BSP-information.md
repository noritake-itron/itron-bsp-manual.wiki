### [Noritake-Itron Board Support Platform User Manual](https://github.com/noritake-itron/itron-bsp-manual/wiki)
# Noritake-Itron BSP information

---
###### *[<< back to Home](https://github.com/noritake-itron/itron-bsp-manual/wiki/Home)*

---
## Index
* [Release Notes](#Release-Notes)
* [Noritake-Itron Repositories](#Noritake-Itron-Repositories)

---
###### *[ << . ](#Noritake-Itron-Board-Support-Platform-User-Manual) [1](#Release-Notes) [ . >> ](#Noritake-Itron-Repositories)*
---

## Release Notes

### System build based on: 
* Yocto: Poky 2.7
* BSP: NXP Warrior BSP L4.19.35-1.1.0
* Linux: Freescale imx_4.19.35-1.1.0

### Supported machines

The following machines are provided by Noritake-Itron:

* **tx10**: The i.MX8Mini board with the 10.1-inch TFT display (LVDS 1280x800).

### Supported images

The following images are provided by Noritake-Itron for evaluation purpose:

* **fsl-image-gui**: Default Itron demo image with a GUI without any QT content. This image recipe works on all backends for X11, DirectFB, Frame Buffer and Wayland.

* **fsl-image-qt5**: Extends fsl-image-gui image with QT5.X support and various QT samples for X11, Frame Buffer and Wayland backends.

### Supported distro

The following distros are supported by Noritake-Itron:

* **fsl-imx-wayland**: Distro for Wayland without X11. This distro includes Wayland feature but doesn't have X11 support.

* **fsl-imx-xwayland**: Distro for Wayland with X11. This distro includes both Wayland and X11 features.


---
###### *[ << . ](#Release-Notes) [2](#Noritake-Itron-Repositories)*
---

## Noritake-Itron Repositories

| Feature | Repository Name | Repository Link |
| ---- | ---- | ---------- |
| Manual | itron-bsp-manual | https://github.com/noritake-itron/itron-bsp-manual |
| BSP Platform | itron-bsp-platform | https://github.com/noritake-itron/itron-bsp-platform |
| Setup Release script | itron-setup-release | https://github.com/noritake-itron/itron-setup-release |
| SD Card scripts | itron-sd-card | https://github.com/noritake-itron/itron-sd-card |
| Itron Meta Layer | meta-itron-imx | https://github.com/noritake-itron/meta-itron-imx |
| Linux | linux-imx | https://github.com/noritake-itron/linux-imx |
| U-Boot | uboot-imx | https://github.com/noritake-itron/uboot-imx |

---
###### *[<< back to Top](#Noritake-Itron-BSP-information)*

###### *[<< back to Home](https://github.com/noritake-itron/itron-bsp-manual/wiki/Home)*
---










