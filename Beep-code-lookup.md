The buzzer’s beeps will be audible during normal operations. Additional beeps available for debugging are disabled 
by  default.  If  needed,  they  need  to  be  enabled  at  compile  time  via  “#define  ENABLE_CHRG_TONE”  in  the cp_timer_a.h file. Charger related beep codes are specific to the charger that is being used (Charger option 1 or 2). A description of all the possible beep codes are described below, 

| Beep Type | Possible Scenarios |
|----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1 medium beep | 100ms beep - Boot-up after a shut down<br>100ms beep - Fault status (Charger Option 2) *<br>125ms beep - After switch Off-On transition after a hardware reset |
| 1 long beep | 1s beep after a hardware reset |
| 2 short beeps | Two 20ms beeps - Charge in progress (Charger Option 1) * ^<br>Two 20ms beeps - Watchdog expired (Charger Option 2) * |
| 2 medium beeps | Two 50ms beeps - Battery weak (Charger Option 1) *<br>Two 100ms beeps - System boot-up indication 2 - Kernel initialized<br>Two 100ms beeps - Charging done (Charger Option 2) * |
| 2 long beeps | Two 250ms beeps - Unpredicted state (Charger Option 1) * ^ |
| 3 short beeps | Three 20ms beeps - Charging done (Charger Option 1) * ^<br>Three 20ms beeps - Battery related fault (Charger Option 2) * |
| 3 medium beeps | Three 50ms beeps - Weak battery condition noted after a hardware reset<br>Three 50ms beeps - Battery dead (Charger Option 1) *<br>Three 100ms beeps - MIN_SYS_MODE (Charger Option 2) * |
| 4 short beeps | Four 20ms beeps - Charger fault status (Charger Option 1) * ^<br>Four 20ms beeps - USB related fault (Charger Option 2) * |
| 4 medium beeps | Four 50ms beeps - Battery short circuit (Charger Option 1) *<br>Four 100ms beeps - VIN_DPM_MODE (Charger Option 2) * |
| 4 long beeps | Four 1s beeps - System is about to restart |
| 5 short beeps | Five 20ms beeps - Temperature related fault (Charger Option 2) * |

\* These beeps will only be heard if ‘#define ENABLE_CHRG_TONE’ was set 

^ These beeps may not be heard due to I2C related issues with Charger option 1 