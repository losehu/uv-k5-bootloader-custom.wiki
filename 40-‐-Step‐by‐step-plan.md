[<img align="right" width="235" src="https://github.com/user-attachments/assets/ad194370-ccc3-45c7-949e-5bdf297b6ddb">](https://github.com/losehu/uv-k5-bootloader-custom/wik)

<br>

# These are the basic steps to join this feature

> 1. Make Calibration and configuration backup.
> 1. Stack 2 x M24M02RD EEPROMs.
> 1. Load LOSEHU132H firmware.
> 1. Re-store the calibration and configuration.
> 1. Check the EEPROM status to be 512KB (4Mbit). 
> 1. Go to Multi-boot and write the EEPROM.
> 1. Use ST-LINK to flash the LOSEHU bootloader.
> 1. Now load firmwares to the loader and write to the device.


It is already described in a document, but the steps will be described and explained here below.

## Make Calibration and configuration backup.
## Stack 2 x M24M02RD EEPROMs.

The M24M02 is a **2-Mbit** I2C serial access EEPROM (electrically erasable programmable memory) organized as 256 K × 8 bits.

> [!IMPORTANT]
>Beware of orientation on the PCB (the other way around).

We use 2 eeproms soldered in parallel, except pin 3. 

Pin 3 is the Chip enable (E2)
This input signal is used to set the value that is to be looked for on the least significant bit b3 of the _**7-bit device select code**_. 
This input must be tied to VCC or VSS, to establish the device select code as shown in Figure 4.
When not connected (left floating), this input is read as low (0).

<img width="300" src="https://github.com/user-attachments/assets/3b71a532-3b66-46d5-8725-625aafa0fd25" hspace="50" >

## Load LOSEHU132H firmware.
Before you can use k5web to flash the flashfirms, you need to be on _**a firmware that can “see” the 4Mbit of EEPROM**_.

The only one that worked for me was one you make in DIY section of k5WEB, i selected Chinese for top 2 options, and left everything else default, the firmware generated had like 400000 or something in the name. 

You must do this before you flash the MCU on the radio using ST Link, otherwise it wont boot until you put original bootloader back on. 

## Re-store the calibration and configuration.

## Check the EEPROM status
It must be 512KB (4Mbit). Use https://k5.vicicode.cn/#/chirp/base

## Go to Multi-boot and write the EEPROM.

## Use ST-LINK to flash the LOSEHU bootloader.
Requires ST-Link（or J-Link）to flash new bootloader into UVK5’s FLASH (DP32G030 chip)

Due to language requirements (Chinese input method), approximately 150KB is needed, so this bootloader is only suitable for UVK5 with 4Mib (512KB) EEPROM.

### Solder some wires to the PCB to realise connectivity to the ST-Link

<img width="300" src="https://github.com/user-attachments/assets/7e42c24a-b1c9-47b5-a92e-ae0de669ecba" hspace="50" >

### Replace the official bootloader

* Download and install the ST-Link driver
* Connect with the ST-Link and turn on the radio in _flashing mode_

* Download the latest bootlader.
* Run losehu_bootloader.bat (found in bl-toolkit folder)

### De-solder the wires

## Now load firmwares to the loader and write to the device.
Due to flash size limitations, individual firmware size should not exceed 60KB.


...