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
![](https://03157cf9e2cb3689f9db95dc8161062874a021a5.googledrive.com/secure/ACc40b3Ft85h8kqR06LRrpFQxeX1y_5FfXCjv210MLEtAU0m4m76u5gf95IjewZODi5d9a4eyNwOWCRpg6D2cDZRQ-1WNkGa-qud491_xun0m27UJ5OpinhRDaviEyPFypqN3VtMgpCIHkhJUAI_EhVQ5-T0ymS4uFrQi_OGUIFDnZDZRVyC1NrketKvL5CFrb5dCQ2bYV4ZPIIh6LaNZzPWwi5ft3bEw18dx5KYeqZU1MQd8K5fxsUrPdMUpZhduuLXxV5mIZeXeJIq-VWAsc0bbgCcX06jx2CWW4PAjRd3CkRxUKuxd5gH6EnhEzMwIANszc6whlnoaTBKXl0kHayTUGtEsL1PJyRacU92rpZkI4J7lvuFSSzmWEB176eEHhzl4USsko_IYJsL7VLxHLkVH_HtwSwiEYsxw9X4WBZJjrehn7sJPdq30Jgj-reqL6rS1t2YE0uzipLBNZgBBDYYK0r0fYUQI2OIXbmFMkD25AS-NmbJUFKhy9C3QXWZ3jxqyL8vMJWDefWZpuaXIUNOwuQtEgFr1NaCJ731sm31gAO44fl7cPVnoc4Qf0H8nguYFln6PX_U/host/0B-vV81AxHSyffjBqdUkxQjZaMFA2V0NTMnZXbUE4dXdYNTZVMUlZVHRWQlFfRW5LY3p4NVk/Step1.png)

    2. Switch off the main power switches (CP_PWR_nEN = 1;)
![](https://03157cf9e2cb3689f9db95dc8161062874a021a5.googledrive.com/secure/ACc40b3Ft85h8kqR06LRrpFQxeX1y_5FfXCjv210MLEtAU0m4m76u5gf95IjewZODi5d9a4eyNwOWCRpg6D2cDZRQ-1WNkGa-qud491_xun0m27UJ5OpinhRDaviEyPFypqN3VtMgpCIHkhJUAI_EhVQ5-T0ymS4uFrQi_OGUIFDnZDZRVyC1NrketKvL5CFrb5dCQ2bYV4ZPIIh6LaNZzPWwi5ft3bEw18dx5KYeqZU1MQd8K5fxsUrPdMUpZhduuLXxV5mIZeXeJIq-VWAsc0bbgCcX06jx2CWW4PAjRd3CkRxUKuxd5gH6EnhEzMwIANszc6whlnoaTBKXl0kHayTUGtEsL1PJyRacU92rpZkI4J7lvuFSSzmWEB176eEHhzl4USsko_IYJsL7VLxHLkVH_HtwSwiEYsxw9X4WBZJjrehn7sJPdq30Jgj-reqL6rS1t2YE0uzipLBNZgBBDYYK0r0fYUQI2OIXbmFMkD25AS-NmbJUFKhy9C3QXWZ3jxqyL8vMJWDefWZpuaXIUNOwuQtEgFr1NaCJ731sm31gAO44fl7cPVnoc4Qf0H8nguYFln6PX_U/host/0B-vV81AxHSyffjBqdUkxQjZaMFA2V0NTMnZXbUE4dXdYNTZVMUlZVHRWQlFfRW5LY3p4NVk/Step2.png)

    3. Initialize MP power status to off
    4. Initialize System Status = false, GPIO stable = false
    5. Connect USB switch to TPS65950 (CP_USBOTG_S = 0;)
![](https://03157cf9e2cb3689f9db95dc8161062874a021a5.googledrive.com/secure/ACc40b3Ft85h8kqR06LRrpFQxeX1y_5FfXCjv210MLEtAU0m4m76u5gf95IjewZODi5d9a4eyNwOWCRpg6D2cDZRQ-1WNkGa-qud491_xun0m27UJ5OpinhRDaviEyPFypqN3VtMgpCIHkhJUAI_EhVQ5-T0ymS4uFrQi_OGUIFDnZDZRVyC1NrketKvL5CFrb5dCQ2bYV4ZPIIh6LaNZzPWwi5ft3bEw18dx5KYeqZU1MQd8K5fxsUrPdMUpZhduuLXxV5mIZeXeJIq-VWAsc0bbgCcX06jx2CWW4PAjRd3CkRxUKuxd5gH6EnhEzMwIANszc6whlnoaTBKXl0kHayTUGtEsL1PJyRacU92rpZkI4J7lvuFSSzmWEB176eEHhzl4USsko_IYJsL7VLxHLkVH_HtwSwiEYsxw9X4WBZJjrehn7sJPdq30Jgj-reqL6rS1t2YE0uzipLBNZgBBDYYK0r0fYUQI2OIXbmFMkD25AS-NmbJUFKhy9C3QXWZ3jxqyL8vMJWDefWZpuaXIUNOwuQtEgFr1NaCJ731sm31gAO44fl7cPVnoc4Qf0H8nguYFln6PX_U/host/0B-vV81AxHSyffjBqdUkxQjZaMFA2V0NTMnZXbUE4dXdYNTZVMUlZVHRWQlFfRW5LY3p4NVk/Step5.png)

    6. Init ADC
    7. Long beep sound
    8. Init timerA
    9. Get battery level depending on battery voltage

|                       Level                      |    Limits   (Volt)    |                   |
|:------------------------------------------------:|:---------------------:|-------------------|
|                                                  |       Low   (>)       |    High   (<=)    |
|    BAT_LEVEL_SHORT_CCT                           |    -                  |    2.7            |
|    BAT_LEVEL_DEAD                                |    2.7                |    3.1            |
|    BAT_LEVEL_WEAK                                |    3.1                |    3.3            |
|    BAT_LEVEL_GOOD                                |    3.3                |    4.15           |
|    BAT_FULL (Function returns BAT_LEVEL_GOOD)    |    4.15               |    -              |

    10. Select action according to battery level

|           Level           |        Action       |
|:-------------------------:|:-------------------:|
|    BAT_LEVEL_SHORT_CCT    |    Go to step 11    |
|    BAT_LEVEL_DEAD         |    Go to step 11    |
|    BAT_LEVEL_WEAK         |    Go to step 11    |
|    BAT_LEVEL_GOOD         |    Go to step 13    |
|    BAT_FULL               |    Go to step 13    |

    11. 3 Medium beeps
    12. Wait in low power mode 4 until the charger is detected (CP_VBUS_OTG_DET == FALSE)
    13. Enable charger section option 1 and 2(CP_CHRG_PWRON = 1;)
![](https://03157cf9e2cb3689f9db95dc8161062874a021a5.googledrive.com/secure/ACc40b3Ft85h8kqR06LRrpFQxeX1y_5FfXCjv210MLEtAU0m4m76u5gf95IjewZODi5d9a4eyNwOWCRpg6D2cDZRQ-1WNkGa-qud491_xun0m27UJ5OpinhRDaviEyPFypqN3VtMgpCIHkhJUAI_EhVQ5-T0ymS4uFrQi_OGUIFDnZDZRVyC1NrketKvL5CFrb5dCQ2bYV4ZPIIh6LaNZzPWwi5ft3bEw18dx5KYeqZU1MQd8K5fxsUrPdMUpZhduuLXxV5mIZeXeJIq-VWAsc0bbgCcX06jx2CWW4PAjRd3CkRxUKuxd5gH6EnhEzMwIANszc6whlnoaTBKXl0kHayTUGtEsL1PJyRacU92rpZkI4J7lvuFSSzmWEB176eEHhzl4USsko_IYJsL7VLxHLkVH_HtwSwiEYsxw9X4WBZJjrehn7sJPdq30Jgj-reqL6rS1t2YE0uzipLBNZgBBDYYK0r0fYUQI2OIXbmFMkD25AS-NmbJUFKhy9C3QXWZ3jxqyL8vMJWDefWZpuaXIUNOwuQtEgFr1NaCJ731sm31gAO44fl7cPVnoc4Qf0H8nguYFln6PX_U/host/0B-vV81AxHSyffjBqdUkxQjZaMFA2V0NTMnZXbUE4dXdYNTZVMUlZVHRWQlFfRW5LY3p4NVk/Step13.png)

    14. Configure power switch interrupts
    15. Wait for power switch Off to On transition
    16. Medium length beep sound
    17. Switch on the main power switches (Android boot-up starts)
    18. Init timerB, keypad, BRD
    19. Enable 3.3V to 1.8V level translators (P8.5 of CP)

![](https://03157cf9e2cb3689f9db95dc8161062874a021a5.googledrive.com/secure/ACc40b3Ft85h8kqR06LRrpFQxeX1y_5FfXCjv210MLEtAU0m4m76u5gf95IjewZODi5d9a4eyNwOWCRpg6D2cDZRQ-1WNkGa-qud491_xun0m27UJ5OpinhRDaviEyPFypqN3VtMgpCIHkhJUAI_EhVQ5-T0ymS4uFrQi_OGUIFDnZDZRVyC1NrketKvL5CFrb5dCQ2bYV4ZPIIh6LaNZzPWwi5ft3bEw18dx5KYeqZU1MQd8K5fxsUrPdMUpZhduuLXxV5mIZeXeJIq-VWAsc0bbgCcX06jx2CWW4PAjRd3CkRxUKuxd5gH6EnhEzMwIANszc6whlnoaTBKXl0kHayTUGtEsL1PJyRacU92rpZkI4J7lvuFSSzmWEB176eEHhzl4USsko_IYJsL7VLxHLkVH_HtwSwiEYsxw9X4WBZJjrehn7sJPdq30Jgj-reqL6rS1t2YE0uzipLBNZgBBDYYK0r0fYUQI2OIXbmFMkD25AS-NmbJUFKhy9C3QXWZ3jxqyL8vMJWDefWZpuaXIUNOwuQtEgFr1NaCJ731sm31gAO44fl7cPVnoc4Qf0H8nguYFln6PX_U/host/0B-vV81AxHSyffjBqdUkxQjZaMFA2V0NTMnZXbUE4dXdYNTZVMUlZVHRWQlFfRW5LY3p4NVk/Step19.png)

    20. Main loop

### MAIN LOOP

![](https://03157cf9e2cb3689f9db95dc8161062874a021a5.googledrive.com/secure/ACc40b3Ft85h8kqR06LRrpFQxeX1y_5FfXCjv210MLEtAU0m4m76u5gf95IjewZODi5d9a4eyNwOWCRpg6D2cDZRQ-1WNkGa-qud491_xun0m27UJ5OpinhRDaviEyPFypqN3VtMgpCIHkhJUAI_EhVQ5-T0ymS4uFrQi_OGUIFDnZDZRVyC1NrketKvL5CFrb5dCQ2bYV4ZPIIh6LaNZzPWwi5ft3bEw18dx5KYeqZU1MQd8K5fxsUrPdMUpZhduuLXxV5mIZeXeJIq-VWAsc0bbgCcX06jx2CWW4PAjRd3CkRxUKuxd5gH6EnhEzMwIANszc6whlnoaTBKXl0kHayTUGtEsL1PJyRacU92rpZkI4J7lvuFSSzmWEB176eEHhzl4USsko_IYJsL7VLxHLkVH_HtwSwiEYsxw9X4WBZJjrehn7sJPdq30Jgj-reqL6rS1t2YE0uzipLBNZgBBDYYK0r0fYUQI2OIXbmFMkD25AS-NmbJUFKhy9C3QXWZ3jxqyL8vMJWDefWZpuaXIUNOwuQtEgFr1NaCJ731sm31gAO44fl7cPVnoc4Qf0H8nguYFln6PX_U/host/0B-vV81AxHSyffjBqdUkxQjZaMFA2V0NTMnZXbUE4dXdYNTZVMUlZVHRWQlFfRW5LY3p4NVk/MainLoop.png)

## 3. OMAP STATUS PINS
Two pins are used to identify the status of the MP
    * OMAP status 1 - Indicates whether Android is booted up or whether it is shutdown. Pin states are listed below.

|    Situation                                 |    State            |
|----------------------------------------------|---------------------|
|    Boot up (Until u-boot loading starts)     |    Unpredictable    |
|    Stating (After u-boot loading started)    |    Down             |
|    Android running                           |    Up               |
|    Android Shut down                         |    Down             |

    * OMAP status 2 - Indicates a software reboot. This pin is up during the power down phase of asoftware reboot.

