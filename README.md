# 6.Implemetation-of-Instrumentation-Amplifier
**Aim:**
To implement Instrumentation-Amplifier-using-Op-amp

**APPARATUS REQUIRED:**
S.No	Name of the Apparatus	Range	Quantity
1.	Function Generator	3 MHz	1
2.	DSO	30 MHz	1
3.	Dual RPS	(0 – 30) V	2
4.	Op-Amp	µA741	3
5.	Bread Board		1
6.	Resistors	1K,10K,2.2K	1,4,2
7.	Connecting wires and probes	As required	

**THEORY:**

An instrumentation amplifier is the intermediate stage of a instrumentation system. The signal source of the instrumentation amplifier is the output of the transducer. Many transducers output do not have the ability or sufficient strength to drive the next following stages. Therefore, instrumentation amplifiers are used to amplify the low-level output signal of the transducer so that it can drive the following stages such as indicator or displays.
The major requirements of a instrumentation amplifier are precise, low-level signal amplification where low-noise, low thermal and time drifts, high input resistance & accurate closed-loop gain, low power consumption, high CMRR & high slew rate for superior performance.
The output of Instumentation amplifier is given by
            Vo = RF/R1[1+ 2R’/R][V2-V1]
 

  
**PROCEDURE:**

1.	Select the entire resistor with the same value. Let R be the gain varying resistor with different values of resistance for simplicity let R be a constant value.
2.	Connect the circuit as shown in the circuit diagram.
3.  + Vcc and - Vcc supply is given to the power supply terminal of the Op-Amp IC.
4.	Give the input V1 and V2 to the non-inverting terminals of first & second op-amp respectively.
5.	By varying the value of RG, measure the output voltage for common mode and differential mode operation. Since RG is selected as constant value, provide different input value of V1 and V2.
6.	Check the theoretical value with the experimental value.
7.	The output voltage is obtained in the Multimeter and the input and output voltage waveforms are plotted in a graph sheet.


  **CIRCUIT DIAGRAM**
<img width="1600" height="1135" alt="image" src="https://github.com/user-attachments/assets/84c8d58e-f060-46c9-aa6f-c03f44d1bd7a" />


  **MODEL GRAPH:**
<img width="1600" height="1201" alt="image" src="https://github.com/user-attachments/assets/154fa20c-d23e-42ee-9f0f-6b437665685c" />

<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/0224b381-1dba-42e7-a649-1ce77c96bbb5" />

  **TABULATION:**
 <img width="1600" height="1195" alt="image" src="https://github.com/user-attachments/assets/5a5fde3c-5e37-4ec5-8eae-59701d1c59af" />


**MODEL CALCULATION:**

<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/ff5c34c1-9098-4e51-a12a-1e2ef2afe89c" />


**RESULT:**
Thus a Instrumentation Amplifier was implemented using op-amp IC 741.
 

