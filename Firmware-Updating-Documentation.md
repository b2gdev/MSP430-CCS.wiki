### Fail safe setup
If firmware updating fails it is not possible to go back to the old code since the old code data is replaced with new data. In order to address this issue another code called the base code is placed in a separate area of the code memory. If a firmware update fails the base code will run. Therefore the system is safe if a firmware update fails.

#### Base code
Base code is located in the code memory of MSP430 in such a way that the address space of the running code does not intersect with base code except in the interrupt vector space. During a firmware update what is written as the reset address (0xFFFE - 0xFFFF) is the reset address of the base code. Therefore when a reset is applied by any means (PUC, brown out reset - BOR) the base code will run. The base code will perform a health check for the running code by verifying the check-sums that are written in the metadata (will be described later) segment. If check-sums are matching the base code will load the reset address of the running code that is stored in the metadata segment and the running code will run. If not the interrupt vector data space is replaced with the interrupt vector data of the base code and the base code will run until a new code update is flashed through the firmware updating process of the base code. Base code cannot be updated through firmware updating. Only the running code is updated though the firmware updating process.

### Memory sections
Code memory and RAM are split into sections as per the table below.

| Section                             | Start location | Length | Description                            |
|-------------------------------------|----------------|--------|----------------------------------------|
| **Information memory**                  |                |        |                                        |
| infoD                               | 0x1000         | 0x0002 | Major no and minor no of the base code |
| infoC                               | 0x1040         | 0x0001 | First time run flag                    |
| infoB                               | 0x1080         | 0x0024 | Metadata structure                     |
| infoA                               | 0x10C0         | 0x0040 | Calibration data. Not to be changed    |
| **RAM**                                 |                |        |                                        |
| COPY_FUNC_RAM                       | 0x1100         | 0x0400 | To place the copy code in RAM          |
| RAM                                 | 0x1500         | 0x1C00 | General purpose RAM                    |
| **Code memory**                         |                |        |                                        |
| Main code memory - Base code        | 0x3100         | 0x62FE |                                        |
| COPYFUNC                            | 0x9400         | 0x0400 | Copy function code memory location     |
| Main code memory - Running code     | 0x9800         | 0x67BE |                                        |
| Interrupt vector space              | 0xFFC0         | 0x0040 |                                        |
| Extended code memory - Base code    | 0x10000        | 0x29FF |                                        |
| Extended code memory - Running code | 0x13000        | 0x31FF |                                        |
| Copy code                           | 0x16200        | 0x9E00 | Firmware update download location      |

### Process
These are the steps carried out in the process of firmware updating. These steps are described in this documentation

[1. Copy the update from the Android user-space to MSP430](#1-copy-the-update-from-the-android-user-space-to-msp430)

[2. Verify the downloaded update](#2-verify-the-downloaded-update)

[3. Restart or shutdown Android](#3-restart-or-shutdown-android)

[4 Copy code data to their respective locations](#4-copy-code-data-to-their-respective-locations)

[5. Verify whether the code data is copied properly](#5-verify-whether-the-code-data-is-copied-properly)

[6. Reset MSP430](#6-reset-msp430)

#### 1. Copy the update from the Android user-space MSP430

The Android OTA fetcher included in the Android filesystem is responsible for downloading the Android OTA package from the internet. This section describes the process of getting a MSP430 firmware that was downloaded via an Android OTA package to the MSP430's flash memory.

* The Android OTA package that is to update the MSP430 firmware will require the following components 
  * *.cpmem file - The MSP430 firmware data
  * cp430_base_code_reset_addresses.xml - Reset addresses of base code firmwares
  * cp430_fw_updater executable - Utility to verify and transfer the MSP430 firmware data to the MSP430 over SPI

1. cp430_fw_updater

    The cp430_fw_updater, which is an user-space application in Android reads and verifies the code data file (*.cpmem) and sends code data packet by packet to MSP430. In addition to this, it reads the currently available base code version through CP430_CORE_GET_ALL_FW_VERSIONS ioctl and embed the reset address of the base code replacing the reset address from the code data file. cp430_fw_updater code is available in GitHub repository https://github.com/b2gdev/MSP430-Tools. 

    syntax: `$ cp430_fw_updater [code data file (.cpmem) path] [base code reset address XML file path]`

2. Packet protocol

    Two types of information should be transferred to MSP430 during a firmware update. Those are the actual code data and metadata. Metadata consists of information regarding the code sections and other important information regarding the update. Given below are the packets used.

    * Code data packets

    Contains actual code data. One such packet contains data for one MSP430 segment. Size of a code data packet is 513 bytes. If one code data packet fails whole segment is erased from MSP430 code memory and packet is transferred again. Code data packet is shown in the figure below.

    ![](https://github.com/b2gdev/MSP430-CCS/wiki/ResourcesFWUpdate/Pics/SegmentData.png)

    * Metadata packets

    Running code may contain in 4 code sections. Those are

    1. Allocated space for copy function (0x9400 - 0x97FF)

    1. Main code memory (0x9800 - 0xFFBD)

    1. ISR vector space (0xFFC0 - 0xFFFF)

    1. Extended code memory (0x13000 - 0x161FF)

    Metadata consists of code lengths, start locations and check-sums all these sections, firmware version of the running code and the reset address of the running code. Size of the metadata packet is 36 bytes. Metadata packet is shown in the figure below.

    ![](https://github.com/b2gdev/MSP430-CCS/wiki/ResourcesFWUpdate/Pics/MetaData.png)

    There can be several code data packets but there is only one metadata packet for an update.

3. Transport medium

    Since SPI transport connects the main processor (DM3730) and MSP430, it is used to transfer packets needed for the firmware update. DEV_CP430 (0x01) is the device used. This SPI transport supports data transferring to both directions.

4. Saving location

    Code data acquired from SPI is saved in the MSP430 code memory address range 0x16200 - 0x1FFFF. Metadata is saved in the infoB segment (0x1080 - 0x10A3)

Code downloading path is shown in the figure below

![](https://github.com/b2gdev/MSP430-CCS/wiki/ResourcesFWUpdate/Pics/DataTransfer.png)

#### 2. Verify the downloaded update
Since metadata and code data is saved in their respective locations check-sum algorithm is run through the acquired code data and check-sums are compared against the check-sums stored in the metadata segment.

#### 3. Restart or shutdown Android
When Android is restarted or shutdown after downloading a valid firmware update, global interrupts will be disabled. Therefore the keypad functionality, charging function, braille display updating via Android will not be functional. Braille display will print the text "Updating Firmware". Code data copying is started.

#### 4. Copy code data to their respective locations
An issue occurs when copying code data. MSP430 runs its program code from flash memory. Therefore the function that is used to copy code data is also updated when copying code resulting an unpredictable behavior. In order to address with this situation function that is used to copy code data is written to RAM and executed from RAM. This is done in the following form

1. An area is reserved in the flash memory (COPYFUNC) and in the RAM (COPYFUNC_RAM) for the function that is used to copy downloaded data. A section (.copyf) is prepared which is located at COPYFUNC and run form COPYFUNC_RAM. This is configured from the linker configuration file lnk_msp430f2418.cmd (TI compiler) or msp430f2418.ld (GNU compiler)
2. Place the function that is used to copy code data in the prepared section. Therefore it is located in the COPYFUNC and run from COPYFUNC_RAM
3. Copy the function from COPYFUNC to COPYFUNC_RAM (We need this step because we are not using the IAR embedded workbench)
4. Execute the function from RAM

There are certain essential properties in the function that is used to copy code.

1. Function should not call any other function. If such function is called it should be located in COPYFUNC_RAM.
2. Function should not use any absolute address in the code memory. (goto statements should be avoided)

#### 5. Verify whether the code data is copied properly
Once a code section is copied, check-sum is calculated for the copied section and it is compared against the check-sum saved in metadata. If it is not matching that section is written again. If check-sum is still failing after 5 tires writing is aborted and power up clear (PUC) is called. If all sections are properly copied flag that is used to auto start Android is set. Then PUC is called. Verification functionality is also added to the function that is copied to RAM.

#### 6. Reset MSP430
No matter whether all sections were properly copied or not, power up clear (PUC) is called through the watch dog timer module after verification step. This PUC reset will cause a reset for the whole system. If all sections are written properly auto start flag is set, Android will automatically start again. But if any of the sections fail Android will not start automatically.

### Firmware updating flow chart

![](https://github.com/b2gdev/MSP430-CCS/wiki/ResourcesFWUpdate/Pics/StateDiagram.png)