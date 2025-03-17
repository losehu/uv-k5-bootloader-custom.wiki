[<img align="right" width="235" src="https://github.com/user-attachments/assets/ad194370-ccc3-45c7-949e-5bdf297b6ddb">](https://github.com/losehu/uv-k5-bootloader-custom/wik)
<br>
# Basic idea

Replace the BL24C64 with an even bigger EEPROM and store multiple firmwares, and write a bootloader allowing you to flash them from EEPROM to chip flash on the fly.

**LOSEHU_BASE_BOOT** is the _new base bootloader_ used to replace the official Quansheng bootloader.

The bootloader file L_BLXXX.bin generated after running make in the main directory is stored in EEPROM and loaded into RAM by the base bootloader.

L_BLXXX.bin performs functions such as (the original) _serial port firmware flashing_ and _firmware switching_ (new function).

# NEW Bootloader for _Firmware Switching_


## Function Description
* Capable of reading firmware from EEPROM and writing it to flash, allowing switching between different firmware versions.
* Reads valid firmware from EEPROM and allows selection via button press for loading.
## Principle Description
* Rewrite the UV-K5 bootloader to load _Bootloader B_ into RAM from EEPROM on startup, then jump to _Bootloader B_ in RAM.
* Bootloader B:
  * Reads firmware from EEPROM and writes it to _FLASH_.
  * Supports traditional burning communication protocols.
## Requirements
* Due to language requirements (Chinese input method), approximately 150KB is needed, so this bootloader is only suitable for UVK5 with 4Mib (512KB) EEPROM.
* Due to _flash size limitations_, individual firmware size should not exceed _60KB_.
* Requires ST-Link（or J-Link） to flash the new bootloader into UVK5's FLASH.
## Instructions
* Refer to the _**losehu Bootloader Manual**_.pdf in section [Documentation](https://github.com/losehu/uv-k5-bootloader-custom/wiki/60-%E2%80%90-Documentation)
*  `LOSEHU_BASE_BOOT` is the base bootloader used to replace the official Quansheng bootloader.
*  The bootloader file `L_BLXXX.bin` generated after running `make` in the main directory is stored in EEPROM and loaded into RAM by the base bootloader.
*  `L_BLXXX.bin` performs functions such as serial port firmware flashing and firmware switching.

# The principle of this bootloader in detail
 
## Bootloader A
1. **Bootloader A (4KB)**
   * Programmed using STLINK to replace the original bootloader.
   * Main functions:
     * **Press MENU while powering on**: Load Bootloader B from EEPROM into RAM and execute Bootloader B in RAM.
     * **Press PTT while powering on**: Enable firmware upgrade via the serial port.

## Bootloader B
2. **Bootloader B (about 12KB)**
   * Stored in EEPROM.
   * Main functions:  
     * Select the firmware to load via the UI.
     * Read the selected firmware from EEPROM and write it to flash memory for the next boot.

## Configuration File Management for Each Firmware _(not implemented yet)_
1. **Backing up individual configuration files to EEPROM for each firmware** is a good idea. _**But not yet implemented**_
2. However, the backup process takes a long time, meaning that switching firmware would take a long time, which does not align with my design concept. Currently, switching only takes 7 seconds.
3. The size of each firmware’s configuration file is uncertain and difficult to manage. If possible, I would only consider backing up the first 8KB of content.

## EEPROM Distribution for Firmware
1. We have developed a web page called K5WEB, which supports both Chinese and English. The URL is: https://k5.vicicode.com/#/tool/bl.
2. We divided the EEPROM into several 40B blocks, and users can decide which blocks to store each firmware in.
3. Our multi-firmware only supports a 512KB EEPROM because we placed Bootloader B and other firmware in the 256-512KB region.
