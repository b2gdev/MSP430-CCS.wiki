The objective of this document is to give a high level overview about the firmware of the companion processor. This document has been organized under the following key topics.

1. Clock setup
2. Start Sequence
3. OMAP status pins
4. TimerA functions
5. TimerB functions
6. SPI command processing
7. Power switch interrupt
8. Charger detect interrupt
9. Low power modes
10. BEEP 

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
10. Select action according to battery level


    |           Level           |        Action       |
    |---------------------------|---------------------|
    |    BAT_LEVEL_SHORT_CCT    |    Go to step 11    |
    |    BAT_LEVEL_DEAD         |    Go to step 11    |
    |    BAT_LEVEL_WEAK         |    Go to step 11    |
    |    BAT_LEVEL_GOOD         |    Go to step 13    |
    |    BAT_FULL               |    Go to step 13    |
11. 3 Medium beeps
12. Wait in low power mode 4 until the charger is detected (CP_VBUS_OTG_DET == FALSE)
13. Enable charger section option 1 and 2(CP_CHRG_PWRON = 1;)
    ![](https://drive.google.com/uc?id=0B-vV81AxHSyfbksxNmZ4Ym1tOGs)
14. Configure power switch interrupts
15. Wait for power switch Off to On transition
16. Medium length beep sound
17. Switch on the main power switches (Android boot-up starts)
18. Init timerB, keypad, BRD
19. Enable 3.3V to 1.8V level translators (P8.5 of CP)

    ![](https://drive.google.com/uc?id=0B-vV81AxHSyfUm50VU9xeWFWd3M)
20. Main loop

### MAIN LOOP
    ![](https://drive.google.com/uc?id=0B-vV81AxHSyfN0ktUWRsbnlNS1U)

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
![](https://drive.google.com/uc?id=0B-vV81AxHSyfN3NtbjA1enpPckU)
* Charger option 2 - BQ24160
![](https://drive.google.com/uc?id=0B-vV81AxHSyfQjdaOUdrY1phZkU)

## 5. TIMERB FUNCTIONS
TimerBruns at every 4ms. Clock is maintained by TmrB_Heartbeat variable. Time is tracked by time_stamp_start variable. Main function of TimerB is reading Braille keypad.
### READING BRAILLE KEYPAD
Braille keypad is read by TimerB. At every two runs of TimerB (8 ms), keypad is scanned in the following order

1. Read all 9 Braille keys when MP is not off  and PWR_SW is on
2. Read row 0 - Volume up, Volume Down, except on the following cases

    a. MP is off
    b. MP is suspend and PWR_SW is off
3. Read the following when MP is not off  and PWR_SW is on 

    a. Row 0 - Navigation right key  
    b. Row 1 -Navigate Left, Navigate Down, Navigate OK
    c. Row 2 - Navigate UP, Forward, Backward

In order to get a valid key, keys are sampled (buffered) at every read of Braille keypad. Buffer is analyzedafter filling it to check weather a key is really pressed.If a certain key is present in the buffer for more than 75% of the entries it is taken as a valid key(If all keys are pressed it is not taken as a valid key).
TP power on pin (CC_CP_PWRON) is also handled by TimerB. Other than on power switch toggle, pulses are sent to TP power on (CC_CP_PWRON) pin on the instances mentioned below (When keypad is active).
* 1s pulse on shutdown menu combination press
* 8s pulse on restart combination press
