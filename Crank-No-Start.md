### Links:
- https://www.rx8club.com/series-i-trouble-shooting-95/engine-cranks-but-wont-start-165956/page3/
- https://www.rx8club.com/series-i-tech-garage-22/ignition-condenser-266166/

### Diagnostic Flow:
I CANNOT GUARANTEE AGAINST IMPROPER USE OR UNAUTHORIZED MODIFICATIONS OF THIS INFORMATION. I ASSUME NO LIABILITY FOR PROPERTY DAMAGE OR INJURY INCURRED AS A RESULT OF ANY OF THE INFORMATION CONTAINED IN THIS SOURCE. USE THIS INFORMATION AT YOUR OWN RISK. I RECOMMEND SAFE PRACTICES WHEN WORKING ON VEHICLES AND OR WITH TOOLS SEEN OR IMPLIED IN THIS SOURCE. DUE TO FACTORS BEYOND MY CONTROL, NO INFORMATION CONTAINED IN THIS SOURCE SHALL CREATE ANY EXPRESSED OR IMPLIED WARRANTY OR GUARANTEE OF ANY PARTICULAR RESULT. ANY INJURY, DAMAGE, OR LOSS THAT MAY RESULT FROM IMPROPER USE OF THESE TOOLS, EQUIPMENT, OR FROM THE INFORMATION CONTAINED IN THIS SOURCE IS THE SOLE RESPONSIBILITY OF THE USER AND NOT MY OWN.
1. Starter Issue - if the **starter cranks too slowly** even with the fully charged battery jumper:
    1. remove spark plugs, disconnect the battery, and crank the engine manually with a breaker bar to make sure that the seizing engine is not the issue here.
    1. with a good battery jumper, crank the engine while measuring voltage drops between the battery terminals and the starter leads to make sure failing battery to starter cables/wires are not the issue. 
    1. If voltage drops are under **1.2 volts** (FIXME: need to double check the numbers for Rx8), it means the starter gets all the juice it needs and cranks slowly simply because it's a dying starter - replace the starter and make sure it's the updated version (**N3R3-18-400** should fit 04 despite being an 07 starter) since earlier Rx8 models were built with weak starters from the factory.
1. Intake Issues:
    - Vacuum Leaks - [smoke test](https://www.amazon.com/AutoLine-Pro-Automotive-Detector-Diagnostic/dp/B07JVT1NG2/ref=sr_1_1_sspa?dchild=1&keywords=smoke+tester&qid=1608567759&sr=8-1-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUEyN1QyMTU3RDhORVRFJmVuY3J5cHRlZElkPUEwNjI1MDc0MUNUSkJBUkdQOUlFWSZlbmNyeXB0ZWRBZElkPUEwMjYxNDE4MTVaMU5aUTFPT0lVNiZ3aWRnZXROYW1lPXNwX2F0ZiZhY3Rpb249Y2xpY2tSZWRpcmVjdCZkb05vdExvZ0NsaWNrPXRydWU=) the intake (also cranking the engine with slightly depressed gas pedal should help assuming the vacuum leak is negligible with respect to amount of air coming thru the slightly opened throttle).
    - Throttle Valve may not be responding to the gas pedal:
        1. Get visual access to the throttle body.
        1. Depress the gas pedal and watch it open.
1. Flooded Engine - [De-flood the engine](https://www.youtube.com/watch?v=jen70zeNMPU)
1. [Ignition issues](https://www.youtube.com/watch?v=i7BGqvuTaNU):
    - Check that spark is fired (Spark Plugs, Wires, Coils, [Condenser N3A1-66-991](https://www.rx8club.com/series-i-tech-garage-22/ignition-condenser-266166/)). **FIXME: not sure if all spark plugs are fired during cranking.**
    - It's good practice to just replace the old Coils (around $40 for all 4), Wires(around $80 for all 4), Spark plugs (around $120 for all 4), and the Condenser ($15 only 1 needed).
1. Bad **Eccentric Shaft Sensor**.
    1. If the **Fuel Injectors** are triggered and the **Spark Plugs** are fired then the sensor does not need to be replaced - just clean it and reset NVRAM!
    1. Clean the sensor (located at the front of the engine right next to the Eccentric Shaft) using aerosol meant for cleaning the electronic components.
    1. [Reset NVRAM](https://github.com/alex-aleyan/wenkel/wiki/reset-NVRAM) after cleaning or replacing the sensor.
1. Fuel System issues:
    - Fuel **Pressure** (spraying starting fluid into intake past the throttle body to see if engine starts briefly is a common trick to see if fuel is the issue):
        1. check if you can hear **Fuel Pump** operating by turning the key to the **ON** position (but not cranking the engine).
        1. check fuel pump relay voltages (2 relays).
        1. check fuel pressure (if you can do this test first, then you don't need to do the other checks in this **Fuel Pressure** subsection).
        1. check voltage at the pump.
    - Fuel **Injectors**:
        1. Check that the fuel injectors are triggered
        1. If injectors are triggered, they might still be clogged/faulty (very unlikely but happens) - pull out the injectors with the fuel rail and crank the car while watching the injectors spraying (I would use glass bottles to collect fuel to see if they spray somewhat equal amounts).
1. Exhaust System Issues:
    - **Clogged catalytic converter** may be the cause - gut the cat and replace it once the "no crank" issue is resolved (I would just buy a cat from a car that's being parted out and gut that cat to use it as my temp cat for diagnostic purposes).
    - Don't worry about O2 sensors since the system does not utilize their readings until the engine runs, warms up, and enters closed loop.
1. Compression Issue - perform compression test.