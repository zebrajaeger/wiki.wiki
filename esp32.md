# ESP32

## JTAG

### JTAG 10

<img src="./jtag_10.png" width="50%" alt="JTAG 10">

### JTAG 20

<img src="./jtag_20.png"  alt="JTAG 20">

### Connection

|Name|Jtag-10 Pin|Jtag-20 Pin|ESP32-WROOM32 Name|ESP32-WROOM32 Pin|
|-|-:|-:|:-:|-:|
|Vtar|1|1,2|Vcc / 3V3|2|
|GND|3,5,7,9|4,6,8,10,12,14,16,18,20|GND|1,15,38,39|
|TDI|8|5|GPIO12|14|
|TDO|6|13|GPIO15|23|
|TCK|4|9|GPIO13|16|
|TMS|2|7|GPIO14|13|
|SRST|10|15|EN|3|

### Best praxis

- Connection between JTAG connector and ESP via 100Ω resistor.
- Pull ups for all signals with 10kΩ resistor: TDI (see section below!), TDO, TCK, TMS and SRST

## Important

Some pins have a special function so the device may not boot.

|Name|Pin WROOM32|Hint|
|-|-|-|
|GPIO0 / !PGM|25|Pull UP + switch to GND to enable flashing via serial Port|
|GPIO2 | 24 |Must be either left unconnected/floating, or driven Low, in order to enter the serial bootloader. In normal boot mode (GPIO0 high), GPIO2 is ignored.|
|GPIO12 / TDI|14|__NO__ pull-up, otherwise the device cannot boot. As alternative, set FUSE (see section below) |

## FUSEs

The most important things to know about fuses ist:

- GPIO12 controls the voltage of the SPI Flash.
  - If true, the flash-voltage is 1.8V instead 3.3V and the device cannot boot.
  - see the GPIO12(MTDI) section here: <https://github.com/espressif/esptool/wiki/ESP32-Boot-Mode-Selection>  
  - Other option is to change the fuse 'XPD_SDIO_FORCE'. Search for 'VDD_SDIO ' here: <https://docs.espressif.com/projects/esp-idf/en/latest/api-reference/system/efuse.html>
