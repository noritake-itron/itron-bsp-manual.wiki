### [Noritake-Itron Board Support Platform User Manual](https://github.com/noritake-itron/itron-bsp-manual/wiki)
# Setting up Ubuntu Linux on a Virtual Machine

### [Noritake-Itron Board Support Platform User Manual](https://github.com/noritake-itron/itron-bsp-manual/wiki)
# Setting up Ubuntu Linux on a Virtual Machine

---
######*[<< back to Home](https://github.com/noritake-itron/itron-bsp-manual/wiki/Home)*

---
## Index
* [Downloading VMware Workstation](https://github.com/noritake-itron/itron-bsp-manual/wiki/setting-up-ubuntu-linux-on-a-virtual-machine#markdown-header-downloading-vmware-workstation)
* [Installing VMware Workstation](https://github.com/noritake-itron/itron-bsp-manual/wiki/setting-up-ubuntu-linux-on-a-virtual-machine#markdown-header-installing-vmware-workstation)
* [After Installation](https://github.com/noritake-itron/itron-bsp-manual/wiki/setting-up-ubuntu-linux-on-a-virtual-machine#markdown-header-after-installation)
* [Installing Ubuntu in VMware](https://github.com/noritake-itron/itron-bsp-manual/wiki/setting-up-ubuntu-linux-on-a-virtual-machine#markdown-header-installing-ubuntu-in-vmware)

---
######*[ << . ](#markdown-header-tx-software-platform-manual) [1](#markdown-header-1) [ . >> ](#markdown-header-2)*
---
Note: This method is for a Windows virtual machine.


## Downloading VMware Workstation

To download VMware Workstation:
 
* Navigate to the [VMware Workstation Download Center](https://my.vmware.com/en/web/vmware/free#desktop_end_user_computing/vmware_workstation_player/14_0).
* Based on your computer requirements, click Download for VMware Workstation for Windows or VMware Workstation for Linux.
* Once downloaded, run the .exe file.
* Review the End User License Agreement and click Yes.
* Follow the rest of the setup wizard to your preferences, then click Finish.
* Your PC may require restarting.

If the installer fails to download, try:

* Delete the cache in your web browser
* Disable the pop-up blocker in your web browser
* Disable the pop-up blocker in your web browser
* Download using a different web browser application
---
######*[ << . ](#markdown-header-1) [2](#markdown-header-2) [ . >> ](#markdown-header-3)*
---
## Installing VMware Workstation

You must have only one VMware Workstation installed at a time. You must uninstall the previous version of VMware Workstation before installing a new version.
If the installer reports an error when you run it, you must verify the download. For more information, see [Verifying the integrity of downloaded installer files](https://kb.vmware.com/s/article/1537?r=2&other.KM_Utility.getArticleDetails=1&other.KM_Utility.getArticleMetadata=1&other.KM_Utility.getAllTranslatedLanguages=1&ui-comm-runtime-components-aura-components-siteforce-qb.Quarterback.validateRoute=1).

To install VMware Workstation on a Windows host:

Log in to the Windows host system as the Administrator user or as a user who is a member of the local Administrators group.

Open the folder where the VMware Workstation installer was downloaded. The default location is the Downloads folder for the user account on the Windows host. 
Note: The installer file name is similar to VMware-workstation-full-xxxx-xxxx.exe, where xxx-xxxx is the version and build numbers. 
 
Right-click the installer and click Run as Administrator.
 
Select a setup option:

* Typical: Installs typical Workstation features. If the Integrated Virtual Debugger for Visual Studio or Eclipse is present on the host system, the associated Workstation plug-ins are installed.

* Custom: Lets you select which Workstation features to install and specify where to install them. Select this option if you need to change the shared virtual machines directory, modify the VMware Workstation Server port, or install the enhanced virtual keyboard driver. The enhanced virtual keyboard driver provides better handling of international keyboards and keyboards that have extra keys.

Follow the on-screen instructions to finish the installation.

Restart the host machine.

---
######*[ << . ](#markdown-header-2) [3](#markdown-header-3) [ . >> ](#markdown-header-4)*
---

## After Installation

On Windows host systems:

* The installer creates a desktop shortcut, a quick launch shortcut, or a combination of these options in addition to a Start Menu item.

* To start VMware Workstation on a Windows host system, select Start > Programs > VMware Workstation.

---
######*[ << . ](#markdown-header-3) [4](#markdown-header-4) [ . >> ](#markdown-header-back-to-top)*
---

## Installing Ubuntu in VMware

Navigate to the [Ubuntu Downloads page](https://www.ubuntu.com/download/alternative-downloads)
Click on a version to download it. Version 16 or above recommended.

On the VMware Player select "Create New Virtual Machine"

Select "Installer disc image file" and browse to the Ubuntu iso you downloaded. 

You should see that it will use Easy Install – this takes care of most of the hard work for you. Click Next.

Enter your full name, username and password and hit Next.

Select the maximum disk size and type. Unless you’re planning on some really CPU intensive work inside the VM, select the “Split virtual disk into multiple files” option. Hit next when you’re happy with the settings. 

This brings you to the confirmation page. Click “Customize Hardware”.

In the hardware options section select the amount of memory you want the VM to use. Leave everything else as it is and click Close. 

[View our recommended settings here](https://github.com/noritake-itron/itron-bsp-manual/wiki/build-the-yocto-linux#markdown-header-2)

This brings you back to the confirmation page. Click Finish.

You will probably be prompted to download VMware Tools for Linux. Click “Download and Install” to continue. 

Wait for it to install. Ubuntu will then start to install.

When all is done you’ll be presented with the Ubuntu login screen. So enter your password and you’re on your way.

Click the clock in the top right to set your time and date settings.

---
######*[<< back to Top](https://github.com/noritake-itron/itron-bsp-manual/wiki/edit/setting-up-ubuntu-linux-on-a-virtual-machine)*

######*[<< back to Home](https://github.com/noritake-itron/itron-bsp-manual/wiki/Home)*
---