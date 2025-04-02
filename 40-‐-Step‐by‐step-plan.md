[<img align="right" width="235" src="https://github.com/user-attachments/assets/ad194370-ccc3-45c7-949e-5bdf297b6ddb">](https://github.com/losehu/uv-k5-bootloader-custom/wik)

<br>

# The Basic Steps to join this feature

> 1. Make Calibration and configuration backup.
> 1. Stack 2 x M24M02RD EEPROMs.
> 1. Load _LOSEHU_ firmware.
> 1. Re-store the calibration and configuration.
> 1. Check the EEPROM status to be 512KB (4Mbit). 
> 1. Go to Multi-boot and write the EEPROM.
> 1. Use ST-LINK to flash the LOSEHU bootloader.
> 1. Now load firmwares to the loader and write to the device.


It is already described in a document, but the steps will be described and explained here below.

## -1- Make Calibration and Configuration backup
> [!IMPORTANT]
> * Don't miss this step. Always keep a backup of calibration data.
> * For all steps below, _**use Google Chrome as browser**_

Use [k5prog-win](https://github.com/OneOfEleven/k5prog-win) or [K5Web](https://k5.vicicode.com/#/tool/backup). **Tip:** use right mouse click and open in _New Window_.
1. Turn on the radio in normal mode and connect the USB cable.
1. Click on `Connect` and then `Backup Calibration`.
1. `Backup Config`uration also.

<img width="500" src="https://github.com/user-attachments/assets/74773f1e-ab48-424a-9208-fbf6ac15c95e" hspace="30" >

## -2- Stack 2 x M24M02RD EEPROMs

The M24M02 is a **2-Mbit** I2C serial access EEPROM (electrically erasable programmable memory) organized as 256 K × 8 bits.

> [!IMPORTANT]
>Beware of orientation of the Eeprom-IC on the PCB (the other way around).

We use 2 eeproms soldered in parallel, except pin 3. 

Pin 3 is the Chip enable (E2)
This input signal is used to set the value that is to be looked for on the least significant bit b3 of the _**7-bit device select code**_. 
This input must be tied to VCC or VSS, to establish the device select code as shown in Figure 4.
When not connected (left floating), this input is read as low (0).

<img width="300" src="https://github.com/user-attachments/assets/3b71a532-3b66-46d5-8725-625aafa0fd25" hspace="30" >

### Remove the PCB
The EEPROM is located at the back of the PCB. There are 5 screws (2 of them are located behind the LCD).
Once the 2 screws behind the LCD are removed. Reattach the LCD to the PCB to prevent the flat cable from being damaged.

### Replace the EEPROM
Desolder the original chip BL24C64 (64Kb) and solder the 2Mib chip. Be careful to keep the same orientation.

<img width="500" src="https://github.com/user-attachments/assets/e1a27662-c20f-4da1-9ecb-5f7877fc2c5c" hspace="30" >

#### Add the second EEPROM (PCB version R51-V1.8)
The radio I modded is a UV-K5(99) and it came with a PCB version R51-V1.8. On this PCB there is already a populated footprint for another EEPROM.

<img width="500" src="https://github.com/user-attachments/assets/e85c6ce5-9bee-459b-9073-31e7333032e9" hspace="30" >

#### For older PCB versions 

If there is not an extra location to solder the 2nd chip, you need to solder jumper wires between the two chips or try to put second chip on top (if that fits into the casing ?)

* Connect all the pads of the two chips in parallel (pad 1 to pad1, pad 2 to pad 2 e.t.c), except pad 3.
* Pad 3 on the 1st EEPROM is connected to ground. Pad 3 on the 2nd EEPROM should be pulled up to Vcc. 
* Put a wire or a 10K resistor between pad 3 and pad 8 on the 2nd chip.

<img width="500" src="https://github.com/user-attachments/assets/221824f5-fda3-4ec8-b541-1670c1893821" hspace="30" >

<br> 

<br> 

* You can also use an 2*2M Expansion board and solder that in place of the original eeprom and add both 2Mb eeproms on top.

<img width="300" src="https://github.com/user-attachments/assets/3a9ed8d7-fd3a-4009-b1d2-231b6d99ece9" hspace="30" >

## -3- Load LOSEHU firmware

Before you can use [K5Web](https://k5.vicicode.com/#/chirp/base) to program the firmwares into Eeprom, you need to be on _**a firmware that can “see” the 4Mbit of EEPROM**_.

The only one that worked for me was one you make in a special made DIY section of k5WEB. 

I selected Chinese for top 2 options, and left everything else default, the firmware generated had like 400000 or something in the name. 

You must do this _before you flash the bootloader MCU_ on the radio using ST Link, otherwise it wont boot until you put original bootloader back on. 

With this firmware we will be able to access the 4Mb EEPROM and write the firmwares of your choice.

* Go to [LOSEHU DIY](https://k5.vicicode.com/#/idea/losehu) and select the `Chinese Channel Name`. 

<img width="500" src="https://github.com/user-attachments/assets/bd615848-178d-461d-8728-430586db02ef" hspace="30" >

* Click on `Generate` to go directly to _K5Web Flasher_. This firmware _name ends with **400000000**_.
  * or (optional) `Download` to flash it with the tool of your choice. 

* Put the radio in _flash mode_ (_White LED_ must be **ON**)

* Click `Flash` and _select used com-port_, to store the firmware in the flash memory of the radio.

<img width="500" src="https://github.com/user-attachments/assets/0f1f9fab-8cb9-40c8-9ba7-14f0fc999fe5" hspace="30" >

> The radio restarts in normal mode. On the display there might be blocks in stead of readable text. _No worry._ ;-)

*  _Optionally_ install the _**Chinese font library**_, if you intend to use this firmware.

> You find this _optional_ function under [Set Patch](https://k5.vicicode.com/#/tool/chi). This installation takes some time. Progress is shown on PC-screen.

<img width="500" src="https://github.com/user-attachments/assets/40729860-541a-4acc-8d28-f2be8bbfea98" hspace="30" >

## -4- Re-store the Calibration and Configuration

In [Backup/Restore](https://k5.vicicode.com/#/tool/backup) tool, 
1. * Power-ON the radio in _normal mode_ and Press `Connect` and select correct COM-port. 

> The screen may look like this **_all dots_** that normal; there's random data in your Eeprom.

<img width="300" src="https://github.com/user-attachments/assets/6a2d4128-718c-447f-af95-8392034dce22" hspace="30" >

> We will fix that in next steps, until we have _activated Multiboot_.

2. * Press `Restore Calibration` to restore your previously saved callibration.
1. * Optionally you can click on `Restore Config` to restore your previously saved configuration.

<img width="500" src="https://github.com/user-attachments/assets/429c2881-e436-4f58-be7d-cbba377e2136" hspace="30" >

4. * once ready Press `Disconnect`.

## -5- Check the EEPROM status
It must be 512KB (4Mbit). Use [K5Web Basic Information](https://k5.vicicode.cn/#/chirp/base)

* Press `Connect` and select correct COM-port.

<img width="300" src="https://github.com/user-attachments/assets/6d0eba78-d1e9-4439-9a4b-046b59856e1c" hspace="30" >

* Press `Test`.
* The result should be **EEPROM Size: 512KB (4Mbit)** (see last line).

<img width="300" src="https://github.com/user-attachments/assets/73ee6e0e-8ba8-4ebe-9107-4d474685d737" hspace="30" >

* Press `Disconnect`.

## -6- Go to Multi-boot and write the Eeprom

* With the radio connected in _normal mode_ open [Multi-booting](https://k5.vicicode.com/#/tool/bl) tool 

* Press `Connect` and select correct COM-port.

* click `Write to device`.

<img width="500" src="https://github.com/user-attachments/assets/d5728fb4-0e6c-4f48-a7af-007bb8932267" hspace="30" >

* Info: _The bottom lines mean_
>     Bootloader writing progress: 98.4%
>     Bootloader writing progress: 99.0%
>     Bootloader writing progress: 99.5%
>     Firmware quantity writing progress: 0.0%
>     Bootloader version writing progress: 0.0%
>     Writing completed

* once ready Press `Disconnect` and _disconnect your radio_.

## -7- Replace the official bootloader

### Wire ST-Link interface to radio

Use ST-LINK interface (or J-Link）to flash the LOSEHU bootloader into the MCU-Flash (DP32G030 chip).

Due to language requirements (Chinese input method), approximately 150KB is needed, so this bootloader is only suitable for UVK5 with 4Mib (512KB) EEPROM.

* Download and install the [ST-Link](https://www.st.com/en/development-tools/stsw-link009.html) driver

* Solder some wires to the PCB to realise connectivity to the ST-Link

<img width="500" src="https://github.com/user-attachments/assets/7e42c24a-b1c9-47b5-a92e-ae0de669ecba" hspace="30" >

* No need to place battery at radio !
* Press and hold `PTT` before next step sp radio will turn on the radio in _flashing mode_ at next step
* Connect the ST-Link at USB port of PC
* Radio display will _light up_ and you can release the `PTT`.

<img width="500" src="https://github.com/user-attachments/assets/58cb6acd-5c9c-44f3-9442-fb1d53f0ecd7" hspace="30" >

### Flash the losehu bootloader

* Download the _latest bootlader file_ ["Source code (zip)"](https://github.com/losehu/uv-k5-bootloader-custom/releases).
* Unzip the complete directory **bl-toolkit**
* Run `losehu_bootloader.bat` (found in bl-toolkit folder)

<img width="500" src="https://github.com/user-attachments/assets/58c01d27-7fad-4bb0-b56a-21f3f6e7528f" hspace="30" >

<img width="500" src="https://github.com/user-attachments/assets/9acd3bbe-2d32-420c-bc08-62f20fecffcf" hspace="30" >

* Disconnect ST-link 
* De-solder the wires
* Reassemble the radio

## -8- Now load your Firmware Selection to the 4Mb Eeprom.
Now we have _Losehu firmware flashed_ and are able to address the 4Mb.

* Turn ON radio in _normal mode_ and connect programming cable.
* Use [Multi-booting tool](https://k5.vicicode.com/#/tool/bl).
* Press `Connect` and select correct COM-port.
> [!NOTE] 
> Select firmware in ***.packed.bin** format
* Click `Select Firmware` and `Open` the firmwares you want to write (up to 4 files).
* Drag each one on the _**first white square**_.
* Click `Write to device` to write all of them. _This will take some time .... approx 6 minutes per firmware_

> **Note**: Due to flash size limitations, individual firmware size should not exceed 60KB.

<img width="800" src="https://github.com/user-attachments/assets/f4185161-af26-436b-84e2-a79c9bf5fb6c" hspace="30" >

* Check logging for ! like this line
> Firmware-file 固件文件检测到写入错误！！！
>
> It means firmware-file **detected a write error!!!**
>
> If you get the _screen below_ you forgot to press `Write to device` and there are NO _selectable Firmwares in the Eeprom_
<img width="300" src="https://github.com/user-attachments/assets/f15f5121-cc24-45f4-b733-111ab9d7763e" hspace="30" >

* `Turn OFF` the radio and start over [here (this chapter)](https://github.com/losehu/uv-k5-bootloader-custom/wiki/40-%E2%80%90-Step%E2%80%90by%E2%80%90step-plan#-8--now-load-your-firmware-selection-to-the-4mb-eeprom).

## Test flashing using Eeprom

* Turn ON the radio while the `Menu` button pressed shortly or wait until 
* you see a screen with "**Boot OK - Release key**". After that ...
* You should see a _list of the installed firmwares_ in EEPROM. Like this screen ...

<img width="400" src="https://github.com/user-attachments/assets/66604a86-f4fb-48e8-ad14-14f39334fb94" hspace="30" >

* _**Select**_ your choice with the `arrows` and use the `Menu` button to start flashing. _It takes less than 10 seconds_. 

<img width="450" src="https://github.com/user-attachments/assets/6e24267d-cfca-413a-a766-915562af0ed9" hspace="30" >

<br>

<br>

> **Note**
> * If it stucks for a while and it's not rebooting you might have forgotten to restore the calibration data.
> * If you have any issues with the bootloader you can restore the _official bootloader._
>   * Run `qs_bootloader.bat` (found in bl-toolkit folder)

# ENJOY Multiboot ;-)
* When the (multiboot-)loader is _finished copying_ the selected firmware into flash memory, it automatically starts the in flash loaded firmware.
* When you _turn the radio back on_, this firmware remains active. Until you do the next step.
* [_Switching to another firmware_](https://github.com/losehu/uv-k5-bootloader-custom/wiki/40-%E2%80%90-Step%E2%80%90by%E2%80%90step-plan#test-flashing-using-eeprom) is now so easy... approx 15 seconds.

# How to reprogram the radio with _new multiboot items_ 

* The same steps? No you can skip Steps 1,2 and 4,5,6 and 7.
* So _**only perform step 3 and 8**_.

1. _Make Calibration and configuration backup_.
1. _Stack 2 x M24M02RD EEPROMs._
1. **[Load _LOSEHU_ firmware](https://github.com/losehu/uv-k5-bootloader-custom/wiki/40-%E2%80%90-Step%E2%80%90by%E2%80%90step-plan#-3--load-losehu-firmware) _in Flash to be able to access the 4Mb EEPROM_**
1. _Re-store the calibration and configuration._
1. _Check the EEPROM status to be 512KB (4Mbit)._
1. _Go to Multi-boot and write the EEPROM._
1. _Use ST-LINK to flash the LOSEHU bootloader._
1. **Now [load firmwares to the loader](https://github.com/losehu/uv-k5-bootloader-custom/wiki/40-%E2%80%90-Step%E2%80%90by%E2%80%90step-plan#-8--now-load-your-firmware-selection-to-the-4mb-eeprom)** and **_write to the device_.**

