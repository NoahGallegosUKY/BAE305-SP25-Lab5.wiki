# Laboratory Report for Lab 5 of BAE305 Spring 2024
# Lab 5 – The Brain: Microcontrollers
* By: Noah Gallegos, Kyler Kromer
Submitted: 2/3/2025

# Summary
 The purpose of this lab was to work with Microcontrollers. the one used in this lab was from the Arduino Uno and we utilized basic Arduino IDE code. This involved constructing simple circuits, such as an LED circuit that used the Blink code to make a physical LED flash. Additionally, a potentiometer was incorporated, allowing the Serial Monitor in Arduino to read analog input and control the LED's blink rate. Finally, the potentiometer was replaced with a photoresistor, enabling the LED to turn on in low light conditions. By combining the Blink and Analog Read codes, the circuit was modified so that the LED blinks faster in the brighter environments and turns off when it gets darker. We used an O-scope to observe how the actual signal is being affected.

# Materials
List materials used in the lab (not the testing equipment, but that used to build the lab project)
4 Resistors, 4 Capacitors

# Assembly Procedures
Provide basic summary of steps performed in lab (**Do not copy and paste from lab assignment.**) The important part here is to provide detail that you had to develop in the lab which will be more important in later labs.
You must include Schematics, Engineering Drawings, and Programming if appropriate in this section.


1. The first step of lab was to measure the real resistance of the four resistors using the DMM. Below is a picture of measuring the resistance of a resistor:
![image](https://github.com/user-attachments/assets/58a6befb-62f2-4bf3-8204-d12cfdfd0ad3)

Caption: Photo of the reading of the resistance of a resistor using DMM

2. The next portion of this lab requires being able to calculate the the expected resistance, the minimum and maximum values within the tolerance, and also finding the resistance of the cables. The expected resistance can be found by using a resistor color code chart online and reading the bands on the resistor. The resistance of the cables can be found by setting the dial to "Ohms" and touching the probes of the red and black tips together. Below is an image of the formulas needed to calculate the range with the tolerance: 
![image](https://github.com/user-attachments/assets/170092e8-2b6c-4cea-a073-68fcd317c9fa)
Caption: Formulas to calculate the minimum and maximum values of the range of a resistor with a given tolerance (in decimal form). 


3. The third step of the lab involves gathering four capacitors and measuring the value of the capacitors. Make sure to use the correct settings on the DMM or an error code will show up with a loud beep. A photo of the capacitance of a capacitor being measured is below: 
![image](https://github.com/user-attachments/assets/3fbdcfb2-d473-4c0d-bad1-d50c969567d8)
Caption: Photo of lab member measuring the capacitance of a capacitor

4. You will also need to calculate the expected capacitance and the range of capacitance for the four capacitors. In order to do this, you must look up a capacitor code chart and read the numbers on the capacitor that match the chart. A formula for calculating the range of the capacitance is below: 
![image](https://github.com/user-attachments/assets/0c996b33-c8bd-4151-93e6-d1a7307e4151)
Caption: Formula for computing minimum and maximum capacitance values within the range. 

5. The fifth step in this lab is to use the D.C. Power Supply and DMM to measure the output of the power supply. Make sure to plug in the D.C. Power Supply to an outlet and click the power on switch on the back. Next, using the two toggle scrolls that control the voltage and current, set the values to the desired values. For this lab, we will be using the lowest current setting (0.250A) and multiple voltages: +1.5V, +7.0V, +12.0V, 3.3/5.0V, and 12V. To connect the D.C. Power supply and the DMM, you must connect the black and red leads of the multimeter to the "COM" and "VOhm" ports and connect the leads (black to black, red to red) of the DMM to the probes from the D.C. Power Supply by using the clamps. To test the first 3 voltages (+1.5V, +7.0V, and +12.0V) you must have the red and black leads of the D.C. Power Supply plugged into the DC supply. Then, set the current to 0.250A and the voltages to the desired values. To test the 3.3/5.0V and 12V, you must change the connections of the leads in the D.C. Power Supply to the area that says 3.3/5.0V and then next the 12.0V area. Make sure the dial of the DMM is set to voltage. A photo below shows the setup and connections: 
![image](https://github.com/user-attachments/assets/1f8dc5cb-db57-4578-870d-ca9d50e6510c)
Caption: Photo of the connection between the DMM and the D.C. Power Supply. 

6. The last portion of this lab deals with the function generator, oscilloscope, and the DMM. First, make sure to plug both the function generator and oscilloscope into the outlets and power them on with the switch. After this, using the breadboard and a 10k ohm resistor, connect the resistor to the output of the function generator and set the function generator to produce a 2kHz sine wave of maximum amplitude. Photos below show the overall connection and the function generator. Connect the D.C. Power Supply to the breadboard resistor too. First, you will need to use the cursors to make the sine wave readable. After this is complete, you will measure the amplitude and frequency using multiple methods. The first method includes counting the squares that show up on the oscilloscope to gather the total amplitude and voltage. The second method involves using the cursors. To do this, using the scroll toggles, scroll until the peak to peak line is shown, and chart that down. Then, complete this process using the horizontal scroll. The third method is using the measurement button that will give both the frequency and amplitude to be written down. This can be done by simply clicking the measurement button and recording the values.The last method is to use the DMM. In order to do this, connect the function generator leads to the power and ground on the breadboard, then connect the leads of the oscilloscope to the circuit along with the leads of the DMM to the circuit. The DMM dial must be set to voltage and AC in order to read the RMS value. A photo below shows the correct layout. 
![image](https://github.com/user-attachments/assets/f5c3a31b-3fff-494b-9a12-52c3a9aaf7c4)
Caption: Photo showing the connections between the function generator, breadboard, DMM, and oscilloscope. 

7. Test out altering the frequency and amplitude of the sine wave and chart down the results.
 
# Test Equipment
1. Fluke 87 V DMM
2. Oscilloscope Tektronix TS2012
3. Function Generator
4. Power Supply

# Test Procedures
Procedure Step 1. To measure the real resistance of each resistor using the DMM, we had to connect the black lead to the "COM" port and the red lead to the "VOhm" port that is directly to the right of the "COM" port. We then selected the "Ohms" setting for the multimeter dial. Then, we placed the leads on each end of the resistor to read the resistance.

Procedure Step 3: To measure the real capacitance of the capacitors, we will use the DMM. First, connect the black and red leads of DMM to the "COM" and "VOhms" output plugs. Then, set the multimeter dial to the ohms setting and press the yellow button located above the dial, this will display the capacitance in Farads. Lastly, touch the two leads to the legs of the capacitor and note the value on the multimeter.

Procedure Step 5: In order to measure the voltage output from the D.C. Power Supply using the DMM, use the two toggle scrolls that control the voltage and current, set the values to the desired values. For this lab, we will be using the lowest current setting (0.250A) and multiple voltages: +1.5V, +7.0V, +12.0V, 3.3/5.0V, and 12V. To connect the D.C. Power supply and the DMM, you must connect the black and red leads of the multimeter to the "COM" and "VOhm" ports and connect the leads (black to black, red to red) of the DMM to the probes from the D.C. Power Supply by using the clamps. To test the first 3 voltages (+1.5V, +7.0V, and +12.0V) you must have the red and black leads of the D.C. Power Supply plugged into the DC supply. Then, set the current to 0.250A and the voltages to the desired values. To test the 3.3/5.0V and 12V, you must change the connections of the leads in the D.C. Power Supply to the area that says 3.3/5.0V and then next the 12.0V area.

Procedure Step 6: 
First, make sure to plug both the function generator and oscilloscope into the outlets and power them on with the switch. After this, using the breadboard and a 10k ohm resistor, connect the resistor to the output of the function generator and set the function generator to produce a 2kHz sine wave of maximum amplitude. Photos below show the overall connection and the function generator. Connect the D.C. Power Supply to the breadboard resistor too. Then, using the scrolls on the oscilloscope and buttons, you will be able to use the cursor to find the amplitude and frequency of the output. For the DMM reading, the DMM dial must be set to AC voltage, and the reading will display the voltage in an RMS value. 
  
   
# Test Results
The results obtained for step 1 and step 2 of this lab are in the photo of the table below: 

![image](https://github.com/user-attachments/assets/5da1d38e-8a84-4706-97b3-4ad9608ca4a7)
Caption: Table that reads the color code of resistor, expected resistance, minimum and maximum values within tolerance, measured resistance, and if the resistor was within the range or not. The resistance of the cables was found to be 0.03 Ohms. 

The results obtained for the capacitance of the four resistors (results from steps 3 and 4) are in the table below: 

![image](https://github.com/user-attachments/assets/f5629a8c-9629-4b9c-9c50-5690c72611a6)
Caption: Table that includes the capacitor number, capacitor expected value, range of capacitance, and the measured value of the capacitor.
 
The results for the fifth step of the procedure that involved using the D.C. Power Supply are listed below in a table format: 

![image](https://github.com/user-attachments/assets/d0c8f92a-a644-46b0-a517-d197756cd028)
Caption: Table 3 includes the current, voltage on the power supply, and the voltage read by the DMM. 

The results for the sixth step of the procedure that involved the oscilloscope and function generator are listed below in the table:
 
![image](https://github.com/user-attachments/assets/079b0fbd-25cf-4a46-bd19-c2499865e8c1)
Caption: Table four shows the four different ways to find the amplitude and frequency of the function generator output, using multiple methods. The DMM reads the output voltage in RMS. The formula for RMS voltage is RMS = Vpeak/sqrt(2). 



# Discussion
**Q1** 
- **a.** *What is the value of your delay now?*
 - Changing our delay time we managed to get a rapid blink that seemed to be illuminated at 13ms.

- **b.** *What field may this "persistence of vision" play a greater role in?*
 - this "POV" has a greater role in film and animation as they rely on this POV to create an illusion of smooth motion by displaying many images (frames per second) in a quick succession.

**Q2**
-**a.** *What is the difference between analog and a digital signal*
 - The true difference between the two is that analog is an infinite number of values within a range and is great for real world processes such as temperature, sound and light. meanwhile digital signals are discrete, meaning they represent information using finite sets of values such as 0s and 1s. Digital signals are mostly used in computers and communication systems.

-**b.** *In your lab report, list a few examples of real-world examples that can be described by an analog signal. Likewise, what are the two states which can be conveyed by a digital signal?*
 - the most common real-world examples of analog signals include; temperature, sound, and light intensity. analog signals can vary the temp changes, the sound and volume changes as well as the brightness change that smoothly varies over time. the two states of digital signals, however, are on (1) which represents a high voltage/ active state. Finally the second state is off (0) which represents a low voltage or an inactive state.

-**c.** *What happens to the Serial Monitor Refresh rate as you move the potentiometer to control the LED blinking time?*
-- Moving the potentiometer did not affect the serial monitor's refresh rate, as this rate is determined by the speed at which the microcontroller executes the code. Adjusting the potentiometer only changed the reported value, not the frequency at which it was displayed.

**Q3** 
- *Does the LED turn on immediately after blocking the light? What about when you remove the object blocking the light, does the LED turn off immediately? Why?*
 - The LED switches off/on after the light is blocked or unblocked. The reason for the slight delay occurs due to the code running the main loop a set number of times a second. Although the LED responded quickly there was still a brief bit of lag.

**Q4** 
- *Connect the oscilloscope to the LED pin and observe and record what happens to the signal and the LED brightness when you turn the knob of the potentiometer.*
 - Depending on which way you turn the potentiometer, as you increase the LED's brightness you increase the width of the PWM signal. This is due to the code taking the resistance outputted by the potentiometer and converting it to a percentage so that it can chart it to the duty cycle of the PWM wave. what we see is the time-averaged brightness of the LED, which in turn, corresponds to the encoded resistance percentage from the potentiometer.

# Conclusion
Summarize what your aim was, what you did and what were the most important results. If you have any ideas or feedback about the lab you can propose them here (no complaints).

In summary, this lab was used to compare real measurements to the mathematical expected values of multiple components we will be using this semester. We had to test multiple resistors and capacitors, and compare their real values to the expected values and see if they fell in the range of tolerance, in which around 50% of the resistors and capacitors we tested did. For the D.C. power supply readings, we were checking to see if the power that was being supplied to the system was the same amount the DMM was reading. In our findings, the D.C. Power Supply and DMM were reading very similar numbers, and the values were able to be accepted. For the last section of the lab, we were testing multiple methods of reading an oscilloscope, using user measurements and also measurements directly from the oscilloscope and the DMM. In our findings, the values between all four of the methods were similar, but the best method in our opinion was the measurement option on the oscilloscope and the DMM (even though the DMM read the voltage in RMS). These options knocked out user error as much as possible compared to the other methods. For the last question that mentions changing the amplitude and frequency to see how they affect the wave, the two properties are inversely related. Increasing amplitude makes the peaks of the sine wave larger and increasing the frequency makes the period shorter.  

This lab does a very good job of teaching us the importance of measuring the real resistance, capacitance, voltage, and other values of electrical components. This lab shows that the values that are expected are not always the values that are being put out. In addition, this lab  teaches us multiple ways to measure amplitude and frequency, and will be a good tool going forward to be able to estimate and then check our estimates.  
