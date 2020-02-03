# Electronic

## MOSFETs

|Type|U_DS (V)|U_GS_min (V)|RDS_on (mΩ) @ V|Package|
|:---|---:|---:|---:|---:|
| [AO3400](http://www.aosmd.com/pdfs/datasheet/ao3400.pdf) | 30 | 2.5 | 52@2.5  / 28@10 | SOT23 |
| [IRLML6344](https://www.infineon.com/dgdl/irlml6344pbf.pdf?fileId=5546d462533600a4015356689c44262c) | 30 | 2.5 | 37@2.5 / 29@4.5 | SOT23 |

## MOSFET Drivers

### MOSFET Driver

|Type|Channels|Package|
|---|---|---|
|[MCP1401](http://ww1.microchip.com/downloads/en/devicedoc/20002052d.pdf)|1|SOT23|

### Photovoltaic MOSFET Driver

|Type|U_out (V)|I_out_short (µA)|Package|
|:---|---:|---:|---:|
| [VOM1271T](http://www.vishay.com/docs/83469/vom1271t.pdf) | 8.4 | 15 | ? |
| [TLP3906](https://toshiba.semicon-storage.com/info/docget.jsp?did=15186&prodName=TLP3906) | 7 | 12 | SOPIC-6|

## Memory

### FRAM

|Type|Bus|U_cc (V)|Size|Package|JLPCB|
|:---|---:|---:|---:|---:|---|
| [MB85RC16](https://www.fujitsu.com/uk/Images/MB85RC16.pdf) | I²C | 3.3 | 2048 x 8 | SOP8 | [1+:$0.5803](https://lcsc.com/search?q=MB85RC16)|
| [FM24C04](https://www.mouser.com/datasheet/2/343/FM24C04C_ds-17395.pdf) | I²C | 5 | 512 x 8 | SOP8 |[1+:$1.1045](https://lcsc.com/products/FRAM_504.html?q=FM24C04)|

## PWM driver

|Type|Bus|U_cc (V)|Channels|Resolution|Package|Special|Package|JLPCB|
|:---|---:|---:|---:|---:|---:|:---|---|---|
| [PCA9685](https://www.nxp.com/docs/en/data-sheet/PCA9685.pdf) | I²C | 2.3-5.5 | 16 | 4096 | TSSOP28 | MOSFET Driver |TSSOP28| [1+:$2.603](https://lcsc.com/search?q=PCA9685)|

## Data Converter

### ADC

|Type|Bus|Channels|Resolution|SPS|U (V)|Package|JLPCB|
|---|---|---:|---:|---:|---:|---|---|
|[ADS1115](http://www.ti.com/lit/ds/symlink/ads1114.pdf)|I²C|4|16|8-860|2.0-5.5|VSSOP10|[1+:$2.1591](https://lcsc.com/search?q=ADS1115)|
|[MCP3424](http://ww1.microchip.com/downloads/en/DeviceDoc/22088c.pdf)|I²C|4|18|3.75(18Bit)-240(12bit)|2.7-5.5|SOIC8|

### DAC

|Type|Bus|Channels|Resolution|U (V)|Package|JLPCB|
|---|---|---:|---:|---:|---|---|
|[MCP4728](http://ww1.microchip.com/downloads/en/DeviceDoc/22187E.pdf)|I²C|4|12|2.7-5.5|MSOP10|1+:$2.0849|

## LED

### PWM

|Type|U (V)|I (A)|Steps|Package||
|---|---:|---:|---|---|--|
|[WS2811](https://datasheet.lcsc.com/szlcsc/Worldsemi-WS2811_C114581.pdf)|3.5-5.5/20|16.5m|256|

### DC/DC

|Type||U (V)|I (A)|Package||
|---|---|---:|---:|---|---|
| [AL8805](https://datasheet.lcsc.com/szlcsc/Diodes-Incorporated-AL8805W5-7_C127927.pdf) | buck |6-36| 1 |JLPCB|
| [AL8861](https://www.diodes.com/assets/Datasheets/AL8861.pdf) | buck |4.5-40 | 1.5 ||
| [TPS54200/TPS54201](http://www.ti.com/lit/ds/symlink/tps54201.pdf) | buck |4.5-28 | 1.5 ||
| [PT4119](http://www.micro-bridge.com/data/crpowtech/PT4119.pdf) | buck |6-30 | 0.8 ||5+:$0.0833|
| [PT4115](https://datasheet.lcsc.com/szlcsc/CR-PowTech-Shanghai-PT4115EE89E_C126161.pdf) | buck |6-50 | 1.5 ||1+:$0.1409|
| [PT4205](https://datasheet.lcsc.com/szlcsc/CR-PowTech-Shanghai-PT4205_C32982.pdf) | buck |5-30| 1.2 |||

## Step Down

|Type|U (V)|I (A)|Sync|Package|JLPCB|
|---|---|---:|---:|---|---|
| [JW5026](https://datasheet.lcsc.com/szlcsc/JoulWatt-Tech-JW5026_C185109.pdf) | 4.7-40|1|X|SOT23-6|1+:$0.2303|
| [TPS54202](https://datasheet.lcsc.com/szlcsc/Texas-Instruments-TI-TPS54202DDCR_C191884.pdf) | 4.5-28|2|X|SOT23-6|1+:$0.2803|
