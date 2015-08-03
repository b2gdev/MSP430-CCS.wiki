The objective of this document is to give a high level overview about the firmware of the companion processor. This document has been organized under the following key topics.

[1. Clock setup](#1-clock-setup)

[2. Start Sequence](#2-start-sequence)

[3. OMAP status pins](#3-omap-status-pins)

[4. TimerA functions](#4-timera-functions)

[5. TimerB functions](#5-timerb-functions)

[6. SPI command processing](#6-spi-command-processing)

[7. Power switch interrupt](#7-power-switch-interrupt)

[8. Charger detect interrupt](#8-charger-detect-interrupt)

[9. Low power modes](#9-low-power-modes)

[10. BEEP CODES](#10-beep-codes) 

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
* ACLK : Sourced by LFXT1CLK and drives timerA andbuzzer

In addition to these ADC module uses an internal ADC oscillator

## 2. START SEQUENCE
This section contains the major tasks that are carried out at the very beginning (Tasks carried out in cp_main.c). 

### Execution Flow:

1. Enable both power supplies for the companion processor (CP_BATPWR_nEN = 0;  CP_USBPWR_nEN = 0;)
    ![](https://drive.google.com/uc?id=0B-vV81AxHSyfNVFDNkU5ZTVWZTA)
2. Switch off the main power switches (CP_PWR_nEN = 1;)
    ![](https://drive.google.com/uc?id=0B-vV81AxHSyfRF9IZXhTVldxZzg)
3. Initialize MP power status to off
4. Initialize System Status = false, GPIO stable = false
5. Connect USB switch to TPS65950 (CP_USBOTG_S = 0;)
    ![](https://drive.google.com/uc?id=0B-vV81AxHSyfaEhiYVhyYUtIYXM)
6. Init ADC
7. Long beep sound
8. Init timerA
9. Get battery level depending on battery voltage

    |                       Level                      |    Limits   (Volt)    |                   |
    |--------------------------------------------------|-----------------------|-------------------|
    |                                                  |    Low   (>)          |    High   (<=)    |
    |    BAT_LEVEL_SHORT_CCT                           |    -                  |    2.7            |
    |    BAT_LEVEL_DEAD                                |    2.7                |    3.1            |
    |    BAT_LEVEL_WEAK                                |    3.1                |    3.3            |
    |    BAT_LEVEL_GOOD                                |    3.3                |    4.15           |
    |    BAT_FULL (Function returns BAT_LEVEL_GOOD)    |    4.15               |    -              |
10. Configure power switch interrupts
11. Select action according to battery level


    |           Level           |        Action       |
    |---------------------------|---------------------|
    |    BAT_LEVEL_SHORT_CCT    |    Go to step 12    |
    |    BAT_LEVEL_DEAD         |    Go to step 12    |
    |    BAT_LEVEL_WEAK         |    Go to step 12    |
    |    BAT_LEVEL_GOOD         |    Go to step 13    |
    |    BAT_FULL               |    Go to step 13    |
12. Wait in low power mode 4 until the charger is detected (CP_VBUS_OTG_DET == FALSE)
13. Enable charger section option 1 and 2(CP_CHRG_PWRON = 1;)
    ![](https://drive.google.com/uc?id=0B-vV81AxHSyfbksxNmZ4Ym1tOGs)
14. Init timerB, keypad
15. Wait for power switch Off to On transition
16. Short beep sound
17. Switch on the main power switches (Android boot-up starts)
18. Init BRD
19. Enable 3.3V to 1.8V level translators (P8.5 of CP)

    ![](https://drive.google.com/uc?id=0B-vV81AxHSyfUm50VU9xeWFWd3M)
20. Main loop

### MAIN LOOP

![](https://drive.google.com/uc?id=0B-vV81AxHSyfUnZGRE1HaWdSN1E)

## 3. OMAP STATUS PINS
Two pins are used to identify the status of the MP

* OMAP status 1 - Indicates whether Android is booted up or whether it is shutdown. Pin states are listed below.

    |    Situation                                 |    State            |
    |----------------------------------------------|---------------------|
    |    Boot up (Until u-boot loading starts)     |    Unpredictable    |
    |    Stating (After u-boot loading started)    |    Down             |
    |    Android running                           |    Up               |
    |    Android Shut down                         |    Down             |

* OMAP status 2 - Indicates a software reboot. This pin is up during the power down phase of a software reboot.

## 4. TIMERA FUNCTIONS
TimerA interrupt runs at every 8 sec. Major function of this timer is handling charging, therefore it depends on the charger option used on the board.
* Charger option 1 - BQ24150A
![](https://drive.google.com/uc?id=0B-vV81AxHSyfeXg4U3pueEVJam8)

* Charger option 2 - BQ24160
![](https://drive.google.com/uc?id=0B-vV81AxHSyfSlZ3aTNWeDNIaVU)

## 5. TIMERB FUNCTIONS
TimerBruns at every 4ms. Clock is maintained by TmrB_Heartbeat variable. Time is tracked by time_stamp_start variable. Main function of TimerB is reading Braille keypad.
### READING BRAILLE KEYPAD
Braille keypad is read by TimerB. At every two runs of TimerB (8 ms), keypad is scanned in the following order

1. Read all 9 Braille keys when MP is not off  and PWR_SW is on
2. Read row 0 - Volume up, Volume Down, except on the following cases
  1. MP is off
  2. MP is suspend and PWR_SW is off
3. Read the following when MP is not off  and PWR_SW is on 
  1. Row 0 - Navigation right key  
  2. Row 1 -Navigate Left, Navigate Down, Navigate OK
  3. Row 2 - Navigate UP, Forward, Backward

In order to get a valid key, keys are sampled (buffered) at every read of Braille keypad. Buffer is analyzedafter filling it to check weather a key is really pressed.If a certain key is present in the buffer for more than 75% of the entries it is taken as a valid key(If all keys are pressed it is not taken as a valid key).
TP power on pin (CC_CP_PWRON) is also handled by TimerB. Other than on power switch toggle, pulses are sent to TP power on (CC_CP_PWRON) pin on the instances mentioned below (When keypad is active).
* 1s pulse on shutdown menu combination press
* 8s pulse on MP reset combination press

CP_STATUS_1 is used to go to the recovery mode during boot-up. If volume down is pressed CP_STATUS_1 is set high. During a boot-up MP reads CP_STATUS_1 and boot to recovery mode if it is high.

## 6. SPI COMMAND PROCESSING
SPI commands that are received from MP are buffered to SPI_1_ReceiveBuffer at SPI_RxIsr interrupt routine.  Processing of MP SPI commands are done by Cmd_RxCommandProcess which is called by the main loop. After receiving a full command, reply for the command is buffered to SPI_1_TransmitBuffer and high to low transition is sent through CP_INT to MP to indicate that the reply is available. Received SPI commands and the actions are listed below.

|    Command                |    Actions                                                                 |    Packet    |
|---------------------------|----------------------------------------------------------------------------|--------------|
|    MSP430 get status      |    Send Firmware version                                                   |    0x0101    |
|    Get keypad status      |    Send KEYPAD_MainKeys<br>BRD_CursorKeysBlock_1<br>BRD_CursorKeysBlock_2  |    0x0201    |
|    Display ON / OFF       |    Enable /Disable BRD, Send ACK                                           |    0x0301    |
|    Write to display       |    Write to BRD, Send ACK                                                  |    0x0302    |
|    Get charger status     |    Send fuel gauge status                                                  |    0x0401    |
|    Power status update    |    Update Pwr_CC_Pwr_Status_Update<br>Send ACK                             |    0x0501    |

In addition to these commands if SPI statemachine is not in the middle of a communication (rx_state == RX_STATE_STX1 and transmitter buffer is empty) and BRD cursor key or keypad key is pressed (KEYPAD_KeyChange == TRUE || BRD_KeyChange == TRUE)packet 0x0C is sent to MP.This packet is not sent on the following events.
* Power switch toggle
* Shutdown combination press
* MP reset combination press

This routine is handled by Cmd_TxCommandProcess which is called by the main loop.

Commands that are necessary to be sent to MP are buffered to SPI_1_TransmitBuffer. Those buffered commands are handled by SPI_TxIsr interrupt service routine.

## 7. POWER SWITCH INTERRUPT
Power switch interrupt is defined on both falling and rising edges of the power switch pin (Switch on to off and off to on transitions). Delay of 200ms is added to avoid switch bounce. Functions of the power switch interrupt are described below.

|    Situation                                                                              |    Actions                                                               |
|-------------------------------------------------------------------------------------------|--------------------------------------------------------------------------|
|    MP power status is off &   Off to On transition & Battery not good                     |    3 short BEEPS                                                        |
|    MP power status is not active &   Off to On transition & Except on the previous case   |    Exit LPM<br>Send 100ms pulse to TP<br>Beep if MP power status is off  |
|    MP power status is active &   On to Off transition                                     |    Exit LPM<br>Send 100ms pulse to TP                                    |
|    MP power status is suspend &   On to Off transition                                    |    Exit LPM                                                              |

## 8. CHARGER DETECT INTERRUPT
Charger detect interrupt is defined on both falling and rising edges (Charger plugged and unplugged). This interrupt takes CP away from LPMs. Charger detect interrupt puts system status to False when MP is off. This is done to run the main loop once again and to put back to correct LPM.

## 9. LOW POWER MODES
Given below are the LMPs used by CP.

|    LMP       |    Functionalities                                                             |    State used                                                                      |    Entry point    |    Exit point         |
|--------------|--------------------------------------------------------------------------------|------------------------------------------------------------------------------------|-------------------|-----------------------|
|    Active    |    CPU on<br>Interrupts on<br>timerB on (SMCLK on)<br>timer A on (ACLK on)        |    N/A                                                                             |    N/A            |    N/A                |
|    LMP1      |    CPU off<br>Interrupts on<br>timerB on (SMCLK on)<br>timerA on (ACLK on)        |    MP is suspend &   Power switch is on                                            |    Main loop      |    TimerB             |
|    LMP3      |    CPU off<br>Interrupts on<br>timerB off (SMCLK off)<br>timerA on (ACLK on)      |    MP is suspend &   Power switch is off<br>Or<br>MP is off&   Charger is plugged    |    Main loop      |    Power switch On    |
|    LPM4      |    CPU off<br>Interrupts on<br>timerB off (SMCLK off)<br>timerA off (ACLK off)    |    MP is off &   Charger not plugged                                               |    Main loop      |    Power switch On    |

## 10. BEEP CODES
[BEEP code lookup](https://github.com/b2gdev/MSP430-CCS/wiki/Beep-code-lookup)

### NOTES
* Power status of MP is traced using status variableCC_Pwr_Status. Same status variable is used for power updates of BRD. Power statuses are listed below
  * Active
  * Middle
  * Suspend
  * Off