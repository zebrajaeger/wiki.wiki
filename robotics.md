## Robotics

### Stepper Driver (Modules)

| Type | V_min (V) | V_max (V) | I_max rms (A) | Microsteps |
| ---- | ----: | ----: | ----: | ----: |
| [A4983](https://www.allegromicro.com/~/media/Files/Datasheets/A4983-Datasheet.ashx) | 8 | 35 | 2.0 | 16 |
| [A4988](https://www.pololu.com/file/0J450/a4988_DMOS_microstepping_driver_with_translator.pdf) | 8 | 35 | 2.0 | 16 |
| [DRV8825](http://www.ti.com/lit/ds/symlink/drv8825.pdf) | 8.2 | 45 | 2.5 | 32 |
| [TMC2100](https://www.trinamic.com/products/integrated-circuits/details/tmc2100/) | 5 | 46 | 1.2/1.4 | 256 |
| [TMC2130](https://www.trinamic.com/products/integrated-circuits/details/tmc2130/) | 5 | 46 | 1.2/1.4 | 256 |
| [TMC2208](https://www.trinamic.com/products/integrated-circuits/details/tmc2208-la/) | 4.75 | 36 | 1.4 | 256 |
| [TMC2209](https://www.trinamic.com/products/integrated-circuits/details/tmc2209-la/) | 4.75 | 29 | 2.0 | 256 |
| [TMC5160](https://www.trinamic.com/products/integrated-circuits/details/tmc5160/) | 8 | 60 | Extern | 256 |
| [STSPIN820](https://www.st.com/resource/en/datasheet/stspin820.pdf) | 7 | 45 | 1.5 | 256 |


### Ramp Generators

* [TMC429](https://www.trinamic.com/fileadmin/assets/Products/ICs_Documents/TMC429_datasheet.pdf)
  * Lib: https://platformio.org/lib/show/5822/TMC429