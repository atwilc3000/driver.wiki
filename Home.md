## Introduction

This wiki page provides information on Atmel 802.11/BT Combo SoC **ATWILC3000** and Atmel 802.11 SoC **ATWILC1000** drivers. For more information, visit [Atmel smartconnect](http://www.atmel.com/products/wireless/wifi/smart-connect.aspx). The **ATWILC1000** is a single chip IEEE 802.11 b/g/n fullMAC link controller, and **ATWILC3000** is a single chip IEEE 802.11 b/g/n and Bluetooth 4.0 optimized for low power mobile applications. Enjoy the tutorials and useful information.

## Tutorials
* [WiFi](/atwilc3000/driver/wiki/wifi)
* [Bluetooth](/atwilc3000/driver/wiki/bluetooth)

## Resources
* [Release Notes](/atwilc3000/driver/releases)
* [Quick Start Guide](/atwilc3000/driver/wiki/quick-start-guide)
* [sama5d3-xplained](/atwilc3000/driver/wiki/sama5d3-xplained)
* [sama5d3xek](/atwilc3000/driver/wiki/sama5d3ek)
* [sam9n12ek](/atwilc3000/driver/wiki/sam9n12ek)
* [sama5d4ek](/atwilc3000/driver/wiki/sama5d4ek)
* [Assignments](/atwilc3000/driver/wiki/assignments)

## Download

Download the official release here: 

<https://github.com/atwilc3000/driver/releases>

<https://github.com/atwilc3000/firmware/releases>

The release candidates' downloads for ATWILC3000 are also available.

For the kernel driver: `git clone https://github.com/atwilc3000/driver.git`

For the firmware: `git clone https://github.com/atwilc3000/firmware.git`

## Build
* Go to the wireless directory.
`cd /kernel/drivers/wireless`

* Create the _atmel_ directory if not available. 
`mkdir atmel`

* Place the wireless driver into the _atmel_ directory.

* Modify the **/wireless/Kconfig** to add wireless driver Kconfig.

```
# Add Atmel Kconfig 
source "drivers/net/wireless/atmel/Kconfig
```

* Modify the **/wireless/Makefile** to add wireless driver in the Kbuild.

```
# Add Atmel here
obj-$(CONFIG_ATMEL_SMARTCONNECT) += atmel/
```

* Configure the kernel with your favorite, for example, `make menuconfig`.

* Build the kernel.

For more practical information, refer to the specific platform [quick start guide](/atwilc3000/driver/wiki/quick-start-guide).