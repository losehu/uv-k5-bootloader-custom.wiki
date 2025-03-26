[<img align="right" width="235" src="https://github.com/user-attachments/assets/ad194370-ccc3-45c7-949e-5bdf297b6ddb">](https://github.com/losehu/uv-k5-bootloader-custom/wik)
<br>

# Basic idea
Customize the radio so that a :sparkles:_Selection of multiple firmwares_:sparkles: is possible.

## Working memories of the radio

<img align="right" width="400" src="https://github.com/user-attachments/assets/e2e35a90-9a4d-4ae7-a490-f879db694a48" hspace="50" >

* Built-in 64K bytes FLASH memory for _program storage_ area 
* Built-in 16K bytes of RAM as _data storage_ area 
* External 64K bytes Eeprom for _Configuration and Configuration storage_ area

## challenge: 'Flash' size cannot be expanded
## challenge: 'Flash' boundary condition
The radio has a limited internal memory (64K) of 4K is which is occupied for the bootloader, so 60K is available to store the radio working program (firmware). This size of the 'flash' cannot be increased because the 'flash' is intern to the processor.

## the solution: 'Trick'
Booting the radio from Eeprom is not possible, but reading/writing data from it is possible.
We achieve this in several steps.
1. To fill the library, a "Special firmware" is needed that can "address 4Mb" instead of 64Kb.
1. In order to be able to choose which firmware is selected from Eeprom, the bootloader is modified. 
1. The new bootloader must be uploaded into the processor via an ST-link interface. 
1. The selection choice only becomes available if the `M`-key is pressed during power ON

# How to Expand memory?
The flash memory is located in the processor and cannot be expanded.
What can be adjusted is the external Eeprom. This contains the channel list. After enlarging the Eeprom, there is more space and a library for multiple firmwares can be placed behind the channel list.
You cannot boot the radio from Eeprom, but you can read/write data from it.

This is how the idea came about ...
Replace the BL24C64 with an even bigger Eeprom and store multiple firmwares, and write a bootloader allowing you to flash them from Eeprom to chip flash on the fly.

# Bootloader

## The _original_ behavior
* When you turn on the UVK5, it boots via a _bootloader _to the _firmware_ in the flash memory.
* If you hold the `PTT` while turning on, the bootloader does not continue to the firmware, but you can load other firmware into flash-memory.
* _Hidden menu_ is activated by holding `PTT` + `SIDE BUTTON 1` while turning on the radio and then Release All Keys. This enables _additional menu items_ in the firmware.

## The _NEW_ behavior
The same as Original, but with :sparkles:_Selection of multiple firmwares_:sparkles: when `M`-key is pressed during power ON.

# NEW Bootloader for _Firmware Switching_

## Function Description
* Capable of reading firmware from Eeprom and writing it to flash, allowing switching between different firmware versions.
* Reads valid firmware from Eeprom and allows selection via button press for loading.
## Principle Description
* Rewrite the UV-K5 bootloader to load _Bootloader B_ into RAM from Eeprom on startup, then jump to _Bootloader B_ in RAM.
* Bootloader B:
  * Reads firmware from Eeprom and writes it to _FLASH_.
  * Supports traditional burning communication protocols.
## Requirements
* Due to language requirements (Chinese input method), approximately 150KB is needed, so this bootloader is only suitable for UVK5 with 4Mib (512KB) Eeprom.
* Due to _flash size limitations_, individual firmware size should not exceed _60KB_.
* Requires ST-Link（or J-Link）to flash the new bootloader into UVK5's flash.
## Instructions
* See chapter [40 ‐ Step‐by‐step plan](https://github.com/losehu/uv-k5-bootloader-custom/wiki/40-%E2%80%90-Step%E2%80%90by%E2%80%90step-plan) or read the original _**losehu Bootloader Manual**_.pdf in section [Documentation](https://github.com/losehu/uv-k5-bootloader-custom/wiki/60-%E2%80%90-Documentation)

# The principle of this bootloader in detail
 
## Bootloader A (4KB)
*  `LOSEHU_BASE_BOOT` is the base bootloader used to replace the official Quansheng bootloader.
   * Stored in Flash. First 4KB.
   * Programmed using STLINK to replace the original bootloader.
   * Main functions:
     * If `No key` is pressed, _start actual firmware_ in flash memory at address +4Kb
     * If **Pressed `PTT` while powering on**, _Enable firmware upgrade_ via the serial port.
       * _Programm code_ is "Read the key. If PTT is held down, 2 will be written at 0X01FF0".
     * If **Pressed `MENU` while powering on**, _no extra enabling_
     * Load Bootloader B from Eeprom into RAM.
     * Execute Bootloader B in RAM.
## Bootloader B (about 12KB)
*  `L_BLXXX.bin` performs functions such as serial port _firmware flashing_ and _firmware switching_.
   * Stored in beginning of the Eeprom.
   * Programming in Eeprom requires special _Online Web interface_ [ Multi-booting](https://k5.vicicode.com/#/tool/bl) _Bootloader B_ 
   * Main functions:  
     * Serial port _firmware flashing_ (original code).
     * Select the firmware to load via the UI.
     * Read the selected firmware from Eeprom and write it to flash memory for the next boot.
       * _Programm code_ is 
          * Read 0X01FF0. If it is 2, enter the _firmware flash mode_, otherwise 
          * Enter _Menu to switch the firmware_
          * Read the starting address of the firmware from (0x40010 + 32 * n ) (n>=1)
          * Eeads the termination address of the firmware from (0x40010 + 32 * n+4) (n>=1)
          * Write (0x40010 + 32 * n)～(0x40010 + 32 * n+4) to flash

## Configuration File Management for Each Firmware _(not implemented yet)_
At this moment _**All the firmware(s) share the same Configuration**_.
1. **Backing up individual configuration files to Eeprom for each firmware** is a good idea. _**But not yet implemented**_
2. However, the backup process takes a long time, meaning that switching firmware would take a long time, which does not align with my design concept. Currently, switching only takes 7 seconds.
3. The size of each firmware’s configuration file is uncertain and difficult to manage. If possible, I would only consider backing up the first 8KB of content.

## Eeprom Distribution for Firmware
1. We have developed a web page called K5WEB, which supports both Chinese and English. The URL is: https://k5.vicicode.com/#/tool/bl.
2. We divided the Eeprom into several 40B blocks, and users can decide which blocks to store each firmware in.
3. Our multi-firmware only supports a 512KB Eeprom because we placed Bootloader B and other firmware in the 256-512KB region.
