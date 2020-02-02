#jlpcb

## Basic components

List: https://github.com/rljacobson/JLCPCBBasicLibrary/blob/master/BasicLibrary.md

### USB

|Name|
|:---|
|CH340G|
|CP2102-GMR|
|FT232RL-REEL|
|CP2104-F03-GMR|
|CH376S|

### DC/DC

|Name|Type|Uin[V]|Uout[V]|I[A]/(Ipeak)[A]|
|:---|:---|---:|---:|---:|
|TPS5430DDAR|buck|5.5-36|1.2|3(4)|
|MP1584|buck|4.5-28|0.8|3|
|MP2359|buck|4.5-24|0.8|(1.2)|
|XL1509-ADJE1|buck|4.5-40|1.23|2|
|MP2451|buck|3.3-36|0.8-0.8*Uin|0.6|
|TPS54331DR|buck|3.5-28|0.8|3|
|MP2303ADN-LF-Z|buck|4.75-28|0.8-25|3|
|LM2596SX-5.0/NOPB|buck|-40|5|3|
|LM2576SX-5.0|buck|-40V|5|3|
|MP1482DS-LF-Z|buck|4.75-18|0.923|2|
|-|-|-|-|-|
|FP6291|boost|2.6-5.5|0.6-12|0.5-2.5|
|TPS61040DBVRG4|boost|1.8-6|1.2-28|0.4|
|-|-|-|-|-|
|MC34063ADR|buck,boost,switching|3-40||(1.5)|

|Name|Type|Uin[V]|Uout[V]|I[A]/(Ipeak)[A]|
|:---|:---|---:|---:|---:|
|UC3843BD1R2G|
|TL494CDR|
|MC33063ADR2G|

### LDO

|Name|Uin[V]| Uout[V] | I[A] |
|---|---:|---:|---:|
|AMS1117-3.3|4.6 - 12|3.3|1|
|AMS1117-5.0|6.3 - 12|5|1|
|XC6206P332MR| 3.3 - 6 |3.3 |0.2|
|HT7533-1|3.4 - 30| 3.3 | 0.1|
|HT7550-1| 5.1 - 30| 5 | 0.1|

### Battery

TP4056-42-ESOP8
TP4054
TP4057-42-SOT26-R

### Voltage Reference

CJ431
DW01+G

### Power Management

ICL7660AIBAZA-T

### Mosfet

| Name | Type | U[V] | I[A] | R[mΩ]@Ugs[V] |
|---|---:|---:|---:|---|
|AO3401A|P|-30|-4|85@-2.5, 60@-4.5, 50@-10|
|2N7002|N|60|0.115|7000@5, 5000@10|
|AO3400A|N|30|5.7|48@2.5, 32@4.5, 26.5@10|
|SI2301CDS-T1-GE3|P|-20|-3.1| 142@2.5, 112@4.5|
|AO4407A|P|-30|-12|38@5, 13@10, 11@20|
|LBSS84LT1G|P|50|0.13|5000@5|
|APM4953KC-TRG|2P|-30|-4.9|80@-4.5, 53@-10|
|FS8205|2N|20|6|37@2.5, 28@4.5|
|FS8205A|2N|20|6|35@2.5, 25@4.5|

### Diodes

### General

|Name|U[V]|I[A]|Uf[V]@I[A]|
|---|---:|---:|---|
|M7|1000|1|1.1@1|
|SM4007PL|1000|1|1.1@1|

### Schottky

|Name|U[V]|I[A]|Uf[V]@I[A]|
|---|---|---|---|
|B5819W|40|1|0.6@1|
|SS54|40|5|0,4@1, 0.55@5|
|SS14|30|1|0.55@1|
|SS210|100|2|~0.75@1, 0,85@2|
|SS34|40|3|0.4@1, 0.55@3|
|SS36-E3/57T|60|3|0.45@1, 0.75@3|

### Optocoupler / Digital Isolators
|Name|
|:---|
|EL357N(B)(TA)-G|
|EL357N(C)(TA)-G|
|6N137S1 (TA)|
|-|
|ADUM1201ARZ-RL7|
|ADM2483BRWZ-REEL|

### LED Driver

|Name|
|:---|
|TM1638|
|TM1640|
|TM1620|

### LED

|Name|Part#|
|:---|:---|
|Red Light|C2286|
|Green|C2297|
|Yellow Light|C72038|
|Red Light 贴片LED|C84256|
|Green light|C72043|
|Blue light|C72041|
|Yellow light|C2296|
|Blue light|C2293|
|White light|C34499|
|White light|C2290|

### Sensor

#### Current

ACS712ELCTR-20A-T
