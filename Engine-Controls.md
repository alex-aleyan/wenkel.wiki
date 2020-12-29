RESUME AT FUEL SECTIONS - PAGE 136

### Table of Contents
* [Engine Overview](https://github.com/alex-aleyan/wenkel/wiki/ENGINE-CONTROLS#engine-overview)
* [Intake](https://github.com/alex-aleyan/wenkel/wiki/ENGINE-CONTROLS#intake)
* [Fuel](https://github.com/alex-aleyan/wenkel/wiki/ENGINE-CONTROLS#fuel)
* [Ignition](https://github.com/alex-aleyan/wenkel/wiki/ENGINE-CONTROLS#ignition)
* [Exhaust](https://github.com/alex-aleyan/wenkel/wiki/ENGINE-CONTROLS#exhaust)
* [Starting](https://github.com/alex-aleyan/wenkel/wiki/ENGINE-CONTROLS#Starting)
* [Charging](https://github.com/alex-aleyan/wenkel/wiki/ENGINE-CONTROLS#Charging)
* [Metering Oil Pump](https://github.com/alex-aleyan/wenkel/wiki/ENGINE-CONTROLS#metering-oil-pump)

### Measuring Tools:
- Dial gauge (already have one).
- Feeler Gauges set
- Bore Gauges set
- Micrometer set

### Engine Overview: 
<img src="https://github.com/alex-aleyan/wenkel/blob/master/images/engine_00.PNG" width="800">

- High Performance RENESIS 13B-MSP) JM1 FE 17364 0 XXXXXX:
- Compression Ration: 10.0
- Compression Pressure: 120psi @ 250rpm

### Main Relay:
- Main Relay is turned on in the KEY ON position.
- Turning key from ON to OFF positions, the Main Relay turns on for a few minutes to run:
    - fully closed throttle learning function.
    - metering oil pump control function.
    - electrical fan after-cleaning function.
    - EVAP system leak detection function. 

### Intake
<img src="https://github.com/alex-aleyan/wenkel/blob/master/images/intake_00.PNG" width="800">
<img src="https://github.com/alex-aleyan/wenkel/blob/master/images/intake_04.PNG" width="600">
<img src="https://github.com/alex-aleyan/wenkel/blob/master/images/intake_03.PNG" width="600">
<img src="https://github.com/alex-aleyan/wenkel/blob/master/images/intake_01.PNG" width="800">
<img src="https://github.com/alex-aleyan/wenkel/blob/master/images/intake_02.PNG" width="800">
<img src="https://github.com/alex-aleyan/wenkel/blob/master/images/intake_05.PNG" width="400">

- Three intake ports per combustion chamber (<img src="https://github.com/alex-aleyan/wenkel/blob/master/images/color_gray_scale.PNG" width="35">**primary**, <img src="https://github.com/alex-aleyan/wenkel/blob/master/images/color_pink.PNG" width="25">**secondary** and <img src="https://github.com/alex-aleyan/wenkel/blob/master/images/color_brown.PNG" width="25">**auxiliary**):
- Sequential Dynamic Intake System (**S-DAIS**) for controlling the secondary and auxiliary ports.
- **Variable Intake Valve**.
- primary intake is used at low rpm only.
- Operation:

    <img src="https://github.com/alex-aleyan/wenkel/blob/master/images/intake_06.PNG" width="600">

    - <img src="https://github.com/alex-aleyan/wenkel/blob/master/images/color_pink.PNG" width="25"> at **3750** rpm, the **Secondary Shutter Valve (SSV)** opens up the secondary port:
        - Solenoid switches from **OFF/De-energized/BARO** to **ON/Energized/Vacuum**.
        - Vacuum is fed to **SSV Actuator** to allow air in thru the **Secondary Port**, and **Secondary Fuel Injection** is activated.
    - <img src="https://github.com/alex-aleyan/wenkel/blob/master/images/color_green.PNG" width="25"> at **5500** rpm, the **Variable Fresh Air Duct (FAD|VFAD)** opens a special valve to shorten the air intake manifold:
        - Solenoid switches from **OFF/De-energized/Vacuum** to **ON/Energized/BARO**.
    - <img src="https://github.com/alex-aleyan/wenkel/blob/master/images/color_brown.PNG" width="25"> at **6250** rpm and ECT>(68F/20C), the **Auxiliary Port Valve (APV)** opens up:
        - Duty signal is set to the APV motor and APV gradually opens. 
        - If the APV-Open condition is not met based on the APV position sensor feedback - minus duty signal is sent to the APV motor reversing the motor and closing the APV.
    - <img src="https://github.com/alex-aleyan/wenkel/blob/master/images/color_yellow.PNG" width="25"> at **7250** rpm, the **Variable Dynamic Effect Intake-Air Valve (VDI)** opens up to lengthen the intake manifold and for increased mid-range torque (I would expect the opposite - to reduce the intake manifold length or to widen it):
        - Solenoid switches from **OFF/De-energized/BARO** to **ON/Energized/Vacuum**.
### Fuel:
<img src="https://github.com/alex-aleyan/wenkel/blob/master/images/fuel_00.PNG" width="800">
<img src="https://github.com/alex-aleyan/wenkel/blob/master/images/fuel_01.PNG" width="800">
<img src="https://github.com/alex-aleyan/wenkel/blob/master/images/fuel_02.PNG" width="800">
<img src="https://github.com/alex-aleyan/wenkel/blob/master/images/fuel_03.PNG" width="800">
<img src="https://github.com/alex-aleyan/wenkel/blob/master/images/fuel_04.PNG" width="800">

- Fuel Type: Unleaded Premium (unleaded high-octane).
- Fuel tank capacity: 15.9 US Gal.
- Fuel Pressure: 390 KPa or **56.6 PSI**.
- Pressure Regulator is built into the fuel pump unit and non-serviceable (must replace the fuel pump).
- Fuel filter (High Pressure) is built into the fuel pump.
- Fuel Injection:

    <img src="https://github.com/alex-aleyan/wenkel/blob/master/images/fuel_05.PNG" width="400">

    - Total of 3 injectors per rotor.
        - Primary Intake Port utilize one 12-hole injectors (FP1, RP1) and one 4-hole injector (FP2, RP2).
        - Secondary Port utilizes one 4-hole injectors (FS, RS).
    - Control Modes:
        - **Synchronized** injection control (timed) - performs fuel injection at the rotor intake stroke according to designated timing.
        - **Unsynchronized** injection control (untimed) - performs fuel injection regardless of rotor intake stroke as long as fuel injection conditions are met.
        - **Fuel Cut** control - stops fuel injection temporarily.
    - Fuel Injection Timing at Engine Start:
        - Used during cranking until engine speed exceeds 500 rpm.
        - Injects at **BTDC 455 CA** (**C**rank **A**ngle position; not sure about this part - since for every rotation of the rotor the Eccentric Shaft makes 3 rotations does it mean the rotor position is determined along **360º x 3 rotations = 1080º**).
        - ```Final Injection time = Ineffective Injection Time + Injection Time```
            - **Ineffective Injection Time** - compensates for the degrading battery, and is based on the battery voltage; increases as batter voltage decreases 
            - **Injection Time** is based on:
                - **engine speed correction** - Correction amount lengthens as the engine speed increases.
                - **basic injection time** (based on ECT; decreases as ECT increases).
                - **throttle valve opening angle correction** - Correction amount shortens as the throttle valve opening angle increases.
                - **BARO correction** - Correction amount lengthens (time) as the
BARO increases.
                - **volume decrease correction** - After starter is on for approx. 1 s and any one of the following conditions are met, injection time gradually decreases:
                    - ECT at fixed value or more
                    - Engine speed at target engine speed or more.
                    - Approx. 5 s of cranking time elapsed (decreasing amount of fuel injected into the chambers prevents the cat damage).
    - Fuel Injection Timing after Engine Start:
        - ```Injection Start Position = BTDC 275º + Injection End Position + Final Injection Pulse Width```
        - Injection End position decreases as engine speed increases.
    - Air/Fuel Ratio:
        - The **front HO2S sensor**'s feedback is compared against the target air/fuel ratio, and the difference is used to calculate the injector pulse width.
        - The **rear HO2S sensor**'s feedback is compared against the target air/fuel ratio, and the difference is used to calculate the injector pulse width.
- Fuel Pump:
    - **Fuel Pump Relay** is the main relay for the **Fuel Pump** and is always supplying the current to the pump.
    - **Fuel Pump Speed Control Relay** bypasses the **Fuel Pump Resistor** (**0.304-0.336 Ohms**) thus supplying higher voltage to the **Fuel Pump**.
### Ignition:
<img src="https://github.com/alex-aleyan/wenkel/blob/master/images/ignition_00.PNG" width="800">

- Leading and trailing spark plugs have different lengths.
- Spark Plugs:
    - Spark plugs contain an internal resister to reduce noise caused by the ignition system.
    - Leading (white paint): **NGK RE7A-L**, **NGK RE6A-L** (hot type for engines that operate at low RPM).
    - Trailing (blue paint): **NGK RE9B-T**.
- Ignition Wires:
    - Trailing side wires are marked with **blue** and **green** tapes.
- Coils.
- [Condenser N3A1-66-991](https://www.rx8club.com/series-i-tech-garage-22/ignition-condenser-266166/): 
### Exhaust:
- two exhaust ports per rotor in a side housing.
  - reduces gas flow resistance (almost the double the exhaust port area than of the 13B-REW).
  - eliminates intake/exhaust overlap.
  - increases thermal efficiency, power, and fuel efficiency.
- the unburned gases are not carried in the next combustion cycle
### Starting:
<img src="https://github.com/alex-aleyan/wenkel/blob/master/images/starter_00.PNG" width="400">

- Starter
- Starter Interlock Switch (Located on the Clutch Pedal - requires Clutch pedal to be depressed when starting the car).
### Charging:
### Metering Oil Pump: