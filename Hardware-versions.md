Not all ZY12PDN boards are born equal. Please help the document the different versions. Edit the page and add additional information.


## Original version (STM32F030F4)

<img src="images/ZY12PDN-STM32F030F4.png" width="400">


The original version is likely from *YZXStudio* and features a STM32F030F4 microcontroller with a Cortex-M0 CPU, 48 MHz clock, 4 KB of RAM and 16 KB of flash in a TSSOP20 package. Close to the USB-C connector, it says "ZY12PDN" and "YZX" in silver.


## Boards with XM1008F6P6 microcontroller

<img src="images/ZY12PDN-XM1008F6P6.png" width="400">

Later versions have a Chinese XM1008F6P6 microcontroller, which seems to be a 1-to-1 replacement for the STM32 microcontroller. The microcontroller is in a TSSOP20 package as well. The the "ZY12PDN" and "YZX" labels are also present.

The code works without modification.


## Boards with HK32F030F4 microcontroller

<img src="images/ZY12PDN-HK32F030F4.png" width="400">

Some versions seem to have a HK32F030F4 microcontroller, which likely is a 1-to-1 replacement for the STM32 microcontroller. The microcontroller is in a TSSOP20 package as well.

The code hasn't been tested with this board yet. It might require minor modifications.


## ZYPDE

<img src="images/ZYPDE.png" width="400">

The ZYPDE board from *YZXStudio* looks like a successor to the ZY12PDN. It supports additional modes incl. UDB PD 3.0 and 120W. It uses a GigaDevice GD32E230F8V6 microcontroller. It's a more capable microcontroller with a Cortex-M23 CPU, 72 MHz clock, 8 KB of RAM and 64 KB of flash in a small LGA20 package.

This code certainly will not work on this board. It is even unclear how it would be uploaded since there are no debugging pads on the back side.
