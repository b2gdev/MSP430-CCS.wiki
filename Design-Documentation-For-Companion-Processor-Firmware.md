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

Execution Follow:

1.	Enable both power supplies for the companion processor (CP_BATPWR_nEN = 0;  CP_USBPWR_nEN = 0;)
 
2.	Switch off the main power switches (CP_PWR_nEN = 1;)
 

3.	Initialize MP power status to off
4.	Initialize System Status = false, GPIO stable = false
5.	Connect USB switch to TPS65950 (CP_USBOTG_S = 0;)
