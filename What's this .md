# Light Detector with Arduino

This is a simple circuit that activates a **passive buzzer** and an **LED** when the light level goes below a certain threshold.  
It uses an **Arduino UNO**, a **light-dependent resistor (LDR)**, and some basic electronic components.  

## Components
- Arduino UNO  
- LDR (Light Dependent Resistor)  
- 1 LED  
- 1 Passive Buzzer  
- 2 Resistors (for the LDR voltage divider and LED)  
- Breadboard + jumper wires  

## How it works
1. The LDR changes its resistance depending on the light level.  
2. The Arduino reads the voltage from the LDR with an analog pin.  
3. If the light goes below a certain threshold, the Arduino turns ON the LED and buzzer.  
 
