> [Wiki](Home) ▸ [Quick Start Guide](/atwilc3000/driver/wiki/quick-start-guide) ▸ **Android SAMA5D4-EK Board**

## Introduction
This page describes how to integrate the ATWILC3000 into the Android SAMA5D4-EK board. Visit the following sites for more information.

* http://www.at91.com/android4sam/bin/view/Android4SAM/WebHome
* http://www.atmel.com/tools/sama5d4-ek.aspx
* http://www.atmel.com/devices/atwilc3000.aspx

## Download SAMA5D4-EK Android source code
The Android source is maintained at the [Android4Sam](http://www.at91.com/android4sam/bin/view/Android4SAM/WebHome). See the following instructions to get the Android SDK. This instruction is based on NAND flash boot mode. 

```
$ mkdir android4sam_v4.4_rc2
$ cd android4sam_v4.4_rc2
$ repo init -u git://github.com/Android4SAM/platform_sammanifest.git -b android4sam_v4.4_rc2
$ repo sync
```

## Build Android source code
```
$ . build/envsetup.sh
$ lunch sama5d4-eng
$ make
$ mkubi_image -b sama5d4
```

This build process generates **system_ubifs-SAMA5D4-ANDROID-4.4.2_r2.img** and **userdata_ubifs-SAMA5D4-ANDROID-4.4.2_r2.img** in the Android root directory if successful.

## Download SAMA5D4-EK kernel source code
```
$ git clone git://github.com/Android4SAM/linux-at91.git
$ cd linux-at91
$ git checkout -b linux-at91 Android4sam_v4.4_rc2
```

## Build the kernel source
* First, copy the **android4sam_v4.4_rc2/out/target/product/sama5d4/root** directory in the Android source directory.

`$ cp –r android4sam_v4.4_rc2/out/target/product/sama5d4/root ../linux-at91`

* Them, issue the following commands to build the kernel, modules and dtbs.

```
$ make mrproper
$ make ARCH=arm sama5_android_defconfig
$ make ARCH=arm CROSS_COMPILE=(path_to_cross-compiler/cross-compiler-prefix-) zImage
$ make ARCH=arm CROSS_COMPILE=(path_to_cross-compiler/cross-compiler-prefix-)
$ make ARCH=arm CROSS_COMPILE=(path_to_cross-compiler/cross-compiler-prefix-) dtbs
```

## Flash images
### Prebuilt image
* Download the **Android-4.4.2_r2-sama5d4-nandboot-rc2.tgz** from [here](http://www.at91.com/android4sam/bin/view/Android4SAM/Sama5d4ek). 
* Click PB4 (RESET) on the SAMA5D4EK board while pushing PB3. Then, the board goes to boot mode. 
* Run the batch file, **sama5d4_nandflash.bat** for Windows. For Linux, run the script file, **sama5d4_nandflash.sh**.
* Reset the board.

### Engineering image
The following outputs are generated when Android and Kernel are successfully built. 

* android4sam_v4.4_rc2/system_ubifs-SAMA5D4-ANDROID-4.4.2_r2.img
* android4sam_v4.4_rc2/userdata_ubifs-SAMA5D4-ANDROID-4.4.2_r2.img
* linux-at91/arch/arm/boot/zImage
* linux-at91/arch/arm/boot/dts/sama5d4ek.dtb

All of them can be downloaded with **sama5d4_nandflash.bat** or **sama5d4_nandflash.sh** files as done with prebuit images.

## Bring up ATWILC3000
This section describes how to integrate the ATWILC3000 into the SAMA5D4EK Android platform. The patch file for the SAMA5D4EK is available in the following link:
<http://github.com/atwilc3000/patch>



