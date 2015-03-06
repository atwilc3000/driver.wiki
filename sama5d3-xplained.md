> [Wiki](Home) ▸ [Quick Start Guide](/atwilc3000/driver/wiki/quick-start-guide) ▸ **Linux SAMA5D3 Xplaind Board**

## Introduction
This page provides how to integrate the ATWILC3000/1000 into the SAMA5D3 Xplained board. Visit the following sites for more information.

* ​https://github.com/linux4sam
* http://www.atmel.com/tools/atsama5d3-xpld.aspx
* http://www.at91.com/linux4sam/bin/view/Linux4SAM/

## Buildroot-at91
### Download 
* Download the buildroot-at91.

`git clone https://github.com/linux4sam/buildroot-at91.git`

* Then, checkout the buildroot-2013.11-at91.
```
cd buildroot-at91
git checkout origin/buildroot-2013.11-at91 -b buildroot-2013.11-at91
```

### Build
* Configure the buildroot: `make sama5d3_xplained_defconfig`
* ATWILC3000 requires more packages in the buildroot. Issue the following: 

   `make menuconfig`
* Select the followings in the menuconfig:
   * Target packages --> Networking applications --> bluez-utills
   * Target packages --> Networking applications --> dhcp
   * Target packages --> Networking applications --> hostapd
   * Target packages --> Networking applications --> wpa_supplicant
* Then, build by issuing the following: `make`

## Linux kernel
The Linux kernel is downloaded while building the buildroot. For example, the Linux kernel source is located in the `/output/build/linux-${SHA}`. The following section describes how to port Atmel wireless drivers in the Linux Kernel.

### Patch the kernel with Atmel 802.11 drivers
* Add the followings in the `/arc/arm/configs/sama5d3_xplained_defconfig` in case of SDIO use.

```
# here is sama5d3_xplained_defconfig

CONFIG_ATMEL_SMARTCONNECT=y
CONFIG_WILC3000=m
CONFIG_WILC3000_SDIO=y
```

* Add the following in the `/driver/net/wireless/Kconfig`.

```
# here is Kconfig
source "drivers/net/wireless/atmel/Kconfig"
```

* Add the atmel directory in the `/driver/net/wireless/Makefile`.

```
# here is Makefile
obj-$(CONFIG_ATMEL_SMARTCONNECT) += atmel/
```

* Create the **atmel** directory if not existing in the `/driver/net/wireless/`.
* Download the latest wireless drivers from the [ATWILC3000 driver](https://github.com/atwilc3000/driver). (Refer to the [Release Note](https://github.com/atwilc3000/driver/releases) )

### Build 
* Remove the followings before making new kernel image.

```
buildroot/output/build/linux-${SHA}/.stamp_configured
buildroot/output/build/linux-${SHA}/.stamp_built
buildroot/output/build/linux-${SHA}/.stamp_images_installed
buildroot/output/build/linux-${SHA}/.stamp_target_installed
```
* Go to the root directory of buildroot-at91 and issue the following again: `make`

Then, the outputs necessary to flash the board are generated like the followings.

```
/output/build/linux-${SHA}/arch/arm/boot/zImage 				
output/build/linux-${SHA}/arch/arm/boot/dts/at91-sama5d3_xplained.dtb 	
/output/images/rootfs.ubi 
```

## Hardware consideration
### WLAN

### Bluetooth

## Flash
The SAM-BA tool is required to download images into the SAM boards. Download and install [SAM-BA](http://www.atmel.com/tools/ATMELSAM-BAIN-SYSTEMPROGRAMMER.aspx) in Window or Linux machine.

Download the prebuilt image for [SAMA5D4 Xplained](http://www.at91.com/linux4sam/bin/view/Linux4SAM/GettingStarted). Then, modify the **demo_linux_nandflash.tcl** file like the followings.

* Replace `set kernelFile          "zImage-sama5d3_xplained.bin"` by `set kernelFile          "zImage"`.
* Replace `set rootfsFile          "atmel-xplained-demo-image-sama5d3_xplained.ubi"` by `set rootfsFile          "rootfs.ubi"`.

Now, it's time to change the boot mode for flashing new images. Open the **JP5** and push the **reset** button. Then, close the **JP5** back. Run `demo_linux_nandflash.bat` in Windows machine. For Linux users, run `demo_linux_nandflash.sh` in Linux machine. 

For detailed information on flashing images visit [here](http://www.at91.com/linux4sam/bin/view/Linux4SAM/GettingStarted_xplained).

For more information, visit the [AT91 Linux4sam](http://www.at91.com/linux4sam/bin/view/Linux4SAM/GettingStarted). It's also helpful to visit the [AT91 SAM community](http://www.at91.com/).

## Running wireless drivers
Issue the following command to insert the wilc3000.ko.

`insmod /lib/modules/3.10.0/kernel/drivers/net/wireless/atmel/wilc3000/wilc3000.ko`. 

Then, refer to the followings for simple demo:

* [WiFi STA mode](/atwilc3000/driver/wiki/WiFi#sta-mode)
* [WiFi AP mode](/atwilc3000/driver/wiki/WiFi#ap-mode)
* [WiFi P2P mode](/atwilc3000/driver/wiki/WiFi#p2p-mode)
* [Bluetooth](/atwilc3000/driver/wiki/Bluetooth)


