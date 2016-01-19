The objective of this document is to give a high level overview about the firmware of the companion processor. Two codes are placed in MSP430 program memory to support the over-the-air firmware updating feature. 

* Base code
* Running code

Refer [firmware updating documentation](https://github.com/b2gdev/MSP430-CCS/wiki/Firmware-Updating-Documentation) for more information regarding these two codes. This document describes the operations that are common to both codes. This document has been organized under the following key topics.

[1. Clock setup](#1-clock-setup)

[2. Start Sequence](#2-start-sequence)

[3. I2C issue handling](#3-i2c-issue-handling)

[4. OMAP status pins](#4-omap-status-pins)

[5. TimerA functions](#5-timera-functions)

[6. TimerB functions](#6-timerb-functions)

[7. SPI command processing](#7-spi-command-processing)

[8. Power switch interrupt](#8-power-switch-interrupt)

[9. Charger detect interrupt](#9-charger-detect-interrupt)

[10. Low power modes](#10-low-power-modes)

[11. BEEP CODES](#11-beep-codes) 

## ABBREVIATIONS USED
* CP :- Companion processor
* MP :- Main processor
* TP :- TPS65950
* BRD :- Braille display
* LPM:- Low power mode



## 1. CLOCK SETUP

There are two clock sources for CP.

* DCOCLK uses an internal oscillator is configured to 16MHz
* LFXT1CLK uses externally plugged 32768Hz oscillator

The above two sources run three clock signals

* MCLK : Sourced by DCOCLK and drives the CPU
* SMCLK : Sourced by DCOCLK and drives timerB and I2C modules
* ACLK : Sourced by LFXT1CLK and drives timerA and buzzer

In addition to these, ADC module uses an internal ADC oscillator

## 2. START SEQUENCE
This section contains the major tasks that are carried out at the very beginning (Tasks carried out in cp_main.c). 

### Execution Flow:

1. Enable both power supplies for the companion processor (CP_BATPWR_nEN = 0;  CP_USBPWR_nEN = 0;)
    ![](https://github.com/b2gdev/MSP430-CCS/wiki/ResourcesFWDoc/Pics/Step1.png)
2. Switch off the main power switches (CP_PWR_nEN = 1;)
    ![](https://github.com/b2gdev/MSP430-CCS/wiki/ResourcesFWDoc/Pics/Step2.png)
3. Initialize MP power status to off
4. Initialize System Status = false, GPIO stable = false
5. Connect USB switch to TPS65950 (CP_USBOTG_S = 0;)
    ![](https://github.com/b2gdev/MSP430-CCS/wiki/ResourcesFWDoc/Pics/Step5.png)
6. Init ADC
7. Long beep sound
8. Set timerA to battery charger mode (TMR_A_MODE_BAT_CHARGER)
9. Configure power switch interrupts
10. Enable charger section option 1 and 2 (CP_CHRG_PWRON = 1;)
    ![](https://github.com/b2gdev/MSP430-CCS/wiki/ResourcesFWDoc/Pics/Step10.png)
11. Init timerB, keypad
12. Get auto start Android flag (get_first_time_run). This flag is set at the end of the firmware updating process to auto start Android after a firmware update. Android will not auto start except at the first run after a firmware update.
13. If false go to step 17
14. Get battery level depending on battery voltage

    |                       Level                      |    Limits   (Volt)    |                   |
    |--------------------------------------------------|-----------------------|-------------------|
    |                                                  |    Low   (>)          |    High   (<=)    |
    |    BAT_LEVEL_SHORT_CCT                           |    -                  |    2.7            |
    |    BAT_LEVEL_DEAD                                |    2.7                |    3.1            |
    |    BAT_LEVEL_WEAK                                |    3.1                |    3.3            |
    |    BAT_LEVEL_GOOD                                |    3.3                |    4.15           |
    |    BAT_FULL (Function returns BAT_LEVEL_GOOD)    |    4.15               |    -              |

15. If charger is not detected (CP_VBUS_OTG_DET == FALSE) and battery level is not good sound 3 short BEEPS.
16. If not go to step 20
17. Check whether the charger is detected (CP_VBUS_OTG_DET == FALSE)
18. If charger is not detected wait in low power mode 4 for power switch Off to On transition. If an interrupt (charger detect or power switch) occurs go to step 17
19. If charger is detected wait in low power mode 3 for power switch Off to On transition. If an interrupt (charger detect or power switch) occurs go to step 17
20. Disable auto start Android flag
21. Switch on the main power switches (Android boot-up starts)
22. Init BRD
23. Enable 3.3V to 1.8V level translators (P8.5 of CP)

    ![](https://github.com/b2gdev/MSP430-CCS/wiki/ResourcesFWDoc/Pics/Step23.png)
24. Main loop

### MAIN LOOP

![](https://github.com/b2gdev/MSP430-CCS/wiki/ResourcesFWDoc/Pics/MainLoop.png)


## 3. I2C issue handling
I2C issue occurs when the fuel gauge IC (U23 - BQ27200) holds the I2C2 lines (SDA or SCL) low, blocking all communications that are done on I2C2. Communication line I2C2 contains two masters (CP and MP), 5 slaves (fuel gauge IC, charger IC, audio IC, accelerometer and  compass) and one level converter (U63 - PCA9306). I2C2 handles communication
* Between CP and charger IC
* Between CP and fuel gauge IC
* Between MP and fuel gauge IC
* Between MP and audio IC
* Between MP and accelerometer
* Between MP and compass

To handle the I2C issue, CP detects whether there is a block on the line and resets the fuel gauge's I2C part by pulling SDA and SCL low for 22s. Time measuring for I2C issue is done by timerA.

When I2C issue or timeouts are not detected, timerA is at the battery charging mode TMR_A_MODE_BAT_CHARGER interrupting at every 8s. When I2C line is blocked for 16s, CP enters I2C timeouts detected state. Then timerA is initialized to TMR_A_MODE_4_SEC (Interrupting at every 4 sec) and I2C2 level converter is disabled. Once the level converter is disabled communications that occur between MP and the audio IC, accelerometer and compass can be done. If blockage continues for another 8s CP enters I2C issue detected state. Then timeA is initialized to TMR_A_MODE_22_SEC (Interrupts at 22s) and SDA and SCL is pulled low. Communications with the charger IC will not occur during this 22s. After this fix I2C2 will work as normal and timerA is initialized to TMR_A_MODE_BAT_CHARGER.

## 4. OMAP STATUS PINS
Two pins are used to identify the status of the MP

* OMAP status 1 - Indicates whether Android is booted up or whether it is shutdown. Pin states are listed below.

    |    Situation                                 |    State            |
    |----------------------------------------------|---------------------|
    |    Boot up (Until u-boot loading starts)     |    Unpredictable    |
    |    Stating (After u-boot loading started)    |    Down             |
    |    Android running                           |    Up               |
    |    Android Shut down                         |    Down             |

* OMAP status 2 - Indicates a software reboot. This pin is up during the power down phase of a software reboot.

## 5. TIMERA FUNCTIONS
Major functions of this timer is handling charging and measuring time for the I2C issue. TimerA handles charging when an I2C issue is not detected. On charger mode timerA interrupt runs at every 8 sec. TimerA functions depend on the charger option used on the board.
* Charger option 1 - BQ24150A
![](https://github.com/b2gdev/MSP430-CCS/wiki/ResourcesFWDoc/Pics/TimerAOldChgr.png)

* Charger option 2 - BQ24160
![](https://github.com/b2gdev/MSP430-CCS/wiki/ResourcesFWDoc/Pics/TimerANewChgr.png)

## 6. TIMERB FUNCTIONS
TimerBruns at every 4ms. Clock is maintained by TmrB_Heartbeat variable. Time is tracked by time_stamp_start variable. Main function of TimerB is reading Braille keypad.
### READING BRAILLE KEYPAD
Braille keypad is read by TimerB. At every two runs of TimerB (8 ms), keypad is scanned in the following order

1. Read all 9 Braille keys when MP is not off and PWR_SW is on
2. Read row 0 - Volume up, Volume Down, except on the following cases
  1. MP is off
  2. MP is suspend and PWR_SW is off
3. Read the following when MP is not off  and PWR_SW is on 
  1. Row 0 - Navigation right key  
  2. Row 1 -Navigate Left, Navigate Down, Navigate OK
  3. Row 2 - Navigate UP, Forward, Backward

In order to get a valid key, keys are sampled (buffered) at every read of Braille keypad. Buffer is analyzed after filling it to check whether a key is really pressed. If a certain key is present in the buffer for more than 75% of the entries it is taken as a valid key (If all keys are pressed it is not taken as a valid key).
TP power on pin (CC_CP_PWRON) is also handled by TimerB. Other than on power switch toggle, pulses are sent to TP power on (CC_CP_PWRON) pin on the instances mentioned below (When keypad is active).
* 1s pulse on shutdown menu combination press
* 8s pulse on MP reset combination press

CP_STATUS_1 is used to go to the recovery mode during boot-up. If volume down is pressed CP_STATUS_1 is set high. During a boot-up MP reads CP_STATUS_1 and boot to recovery mode if it is high.

## 7. SPI COMMAND PROCESSING
SPI commands that are received from MP are buffered to SPI_1_ReceiveBuffer at SPI_RxIsr interrupt routine.  Processing of MP SPI commands are done by Cmd_RxCommandProcess which is called by the main loop. After receiving a full command, reply for the command is buffered to SPI_1_TransmitBuffer and high to low transition is sent through CP_INT to MP to indicate that the reply is available. Received SPI commands and the actions are listed below.

|    Command                |    Actions                                                                 |    Packet    |
|---------------------------|----------------------------------------------------------------------------|--------------|
|    MSP430 get status      |    Send Firmware version                                                   |    0x0101    |
|    MSP430 get segment     |    Save received update data, Send ACK                                     |    0x0102    |
|    MSP430 get metadata    |    Save received metadata, Send ACK                                        |    0x0103    |
|    Get keypad status      |    Send KEYPAD_MainKeys<br>BRD_CursorKeysBlock_1<br>BRD_CursorKeysBlock_2  |    0x0201    |
|    Display ON / OFF       |    Enable / Disable BRD, Send ACK                                          |    0x0301    |
|    Write to display       |    Write to BRD, Send ACK                                                  |    0x0302    |
|    Get charger status     |    Send fuel gauge status                                                  |    0x0401    |
|    Power status update    |    Update Pwr_CC_Pwr_Status_Update<br>Send ACK                             |    0x0501    |

In addition to these commands if SPI statemachine is not in the middle of a communication (rx_state == RX_STATE_STX1 and transmitter buffer is empty) and BRD cursor key or keypad key is pressed (KEYPAD_KeyChange == TRUE || BRD_KeyChange == TRUE)packet 0x0201 is sent to MP.This packet is not sent on the following events.
* Power switch toggle
* Shutdown combination press
* MP reset combination press

This routine is handled by Cmd_TxCommandProcess which is called by the main loop.

Commands that are necessary to be sent to MP are buffered to SPI_1_TransmitBuffer. Those buffered commands are handled by SPI_TxIsr interrupt service routine.

## 8. POWER SWITCH INTERRUPT
Power switch interrupt is defined on both falling and rising edges of the power switch pin (Switch on to off and off to on transitions). Delay of 200ms is added to avoid switch bounce. Functions of the power switch interrupt are described below.

|    Situation                                                                              |    Actions                                                               |
|-------------------------------------------------------------------------------------------|--------------------------------------------------------------------------|
|    MP power status is off &   Off to On transition & Battery not good                     |    3 short BEEPS                                                         |
|    MP power status is not active &   Off to On transition & Except on the previous case   |    Exit LPM<br>Send 100ms pulse to TP<br>Beep if MP power status is off  |
|    MP power status is active &   On to Off transition                                     |    Exit LPM<br>Send 100ms pulse to TP                                    |
|    MP power status is suspend &   On to Off transition                                    |    Exit LPM                                                              |

## 9. CHARGER DETECT INTERRUPT
Charger detect interrupt is defined on both falling and rising edges (Charger plugged and unplugged). This interrupt takes CP away from LPMs. Charger detect interrupt puts system status to False when MP is off. This is done to run the main loop once again and to put back to correct LPM.

## 10. LOW POWER MODES
Given below are the LMPs used by CP.

|    LMP       |    Functionalities                                                             |    State used                                                                      |    Entry point    |    Exit point         |
|--------------|--------------------------------------------------------------------------------|------------------------------------------------------------------------------------|-------------------|-----------------------|
|    Active    |    CPU on<br>Interrupts on<br>timerB on (SMCLK on)<br>timerA on (ACLK on)         |    N/A                                                                             |    N/A            |    N/A                |
|    LMP1      |    CPU off<br>Interrupts on<br>timerB on (SMCLK on)<br>timerA on (ACLK on)        |    MP is suspend &   Power switch is on                                            |    Main loop      |    TimerB             |
|    LMP3      |    CPU off<br>Interrupts on<br>timerB off (SMCLK off)<br>timerA on (ACLK on)      |    MP is suspend &   Power switch is off<br>Or<br>MP is off &   Charger is plugged   |    Main loop      |    Power switch On    |
|    LPM4      |    CPU off<br>Interrupts on<br>timerB off (SMCLK off)<br>timerA off (ACLK off)    |    MP is off &   Charger not plugged                                               |    Main loop      |    Power switch On    |

## 11. BEEP CODES
[BEEP code lookup](https://github.com/b2gdev/MSP430-CCS/wiki/Beep-code-lookup)

### NOTES
* Power status of MP is traced using status variable CC_Pwr_Status. Same status variable is used for power updates of BRD. Power statuses are listed below
  * Active
  * Middle
  * Suspend
  * Off