# Laboratory Report for Lab 5 of BAE305 Spring 2024
# Lab 5 – The Brain: Microcontrollers
* By: Noah Gallegos, Kyler Kromer
Submitted: 2/3/2025

# Summary
 The purpose of this lab was to work with Microcontrollers. the one used in this lab was from the Arduino Uno and we utilized basic Arduino IDE code. This involved constructing simple circuits, such as an LED circuit that used the Blink code to make a physical LED flash. Additionally, a potentiometer was incorporated, allowing the Serial Monitor in Arduino to read analog input and control the LED's blink rate. Finally, the potentiometer was replaced with a photoresistor, enabling the LED to turn on in low light conditions. By combining the Blink and Analog Read codes, the circuit was modified so that the LED blinks faster in the brighter environments and turns off when it gets darker. We used an O-scope to observe how the actual signal is being affected.

# Materials
List materials used in the lab (not the testing equipment, but that used to build the lab project)
330 Ohm resistor, RedBoard, Photoresistor, LED, 10K Ohm potentiometer, momentary button, 10k Ohm resistor.

# Assembly Procedures
Provide basic summary of steps performed in lab (**Do not copy and paste from lab assignment.**) The important part here is to provide detail that you had to develop in the lab which will be more important in later labs.
You must include Schematics, Engineering Drawings, and Programming if appropriate in this section.


1. The first step of lab is to screw the RedBoard onto the breadboard base. A picture below shows this setup. 

<img width="565" alt="image" src="https://github.com/user-attachments/assets/f9482f0c-3b66-49a7-af73-78a53c67302c" />
Figure 1: Shows how the RedBoard should look screwed onto the base. 

2. Connect the RedBoard to the computer and start the Arduino IDE on the computer by connecting a usbc cord from the RedBoard to the computer. 

3. Select the board Arduino UNO (Tools>Board>Arduino Uno) and the correct COM port (Tools>Port>COM?).

4. Open the blink program (File>Examples>Basics>Blink) and download it to the Arduino by having it plugged in. The code is shown and explained below: 

  https://www.arduino.cc/en/Tutorial/BuiltInExamples/Blink
*/

// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(1000);                      // wait for a second
  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  delay(1000);                      // wait for a second
}

The void setup initializes the chosen pin as the output for the LED. Then, the void loop runs a program that turns on the LED when the digital write is HIGH and waits a certain amount of time (delay(1000)) before turning the LED off when the digital write is LOW. 

5. Connect a 330 Ohm resistor and an LED in series to pin 13 in the RedBoard. A picture below shows this connection along with a schematic for the circuit: 

 <img width="565" alt="image" src="https://github.com/user-attachments/assets/be74921b-307e-406a-895d-542b9ad7f2d2" />

Figure 2: The 330 Ohm resistor and LED connected in series. 

<img width="407" alt="image" src="https://github.com/user-attachments/assets/4226f9c1-d9e4-4590-8327-d4ff654bc121" />

Figure 3: The schematic for the Blink LED


Part 2-Controlling an LED with a potentiometer 

6. Build the circuit shown in the photo and schematic below. The variable resistance pin should be connected to A0. 

<img width="406" alt="image" src="https://github.com/user-attachments/assets/15afee2f-6605-44d3-8aaa-efb73f1f67e2" />

Figure 4: Schematic for the Part 2-Controlling an LED with a potentiometer. NOTE: This potentiometer is to be added to the already made circuit from step 5. This is why the schematic only shows the potentiometer connection. 

<img width="619" alt="image" src="https://github.com/user-attachments/assets/619d392e-edb1-4928-8028-85b4e222596e" />

Figure 5: Shows the physical build of the step 6 circuit. 


7. Open the sample program Analog Read Serial (Examples>Basics>AnalogReadSerial) and run it on the Arduino. The code is shown below: 

/*
  AnalogReadSerial

  Reads an analog input on pin 0, prints the result to the Serial Monitor.
  Graphical representation is available using Serial Plotter (Tools > Serial Plotter menu).
  Attach the center pin of a potentiometer to pin A0, and the outside pins to +5V and ground.

  This example code is in the public domain.

  https://www.arduino.cc/en/Tutorial/BuiltInExamples/AnalogReadSerial
*/

// the setup routine runs once when you press reset:
void setup() {
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);

  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop routine runs over and over again forever:
void loop() {
  // read the input on analog pin 0:
  int sensorValue = analogRead(A0);
  // print out the value you read:
  Serial.println(sensorValue);
  delay(1);  // delay in between reads for stability

  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(sensorValue);                      // wait for a second
  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  delay(sensorValue); 
}

There are no declarations in this code, the void setup initializes the output pin for the LED and the serial connection is initialized at 9600 bits per second. The void loop reads the input on the Analog pin 0 and prints out this value. Then, the digital write turns the LED on when the voltage level is HIGH and off when the voltage level is LOW. The sensor value that is printed out is what the delay time is. The sensor value can be changed when the potentiometer is moved as this is the value that is being read since the potentiometer is connected to the analog pin 0. 


Part 3-Controlling an LED with a photoresistor

8. Use the same circuit built in Part 2, except switch the potentiometer out with a photoresistor in series with a 10k Ohm resistor. Connect the 5V pin to the photoresistor, ground to the resistor, an A0 to the node between the two. A picture below shows the physical build for the circuit: 


<img width="605" alt="image" src="https://github.com/user-attachments/assets/cba29e63-1100-480a-9e0d-ff4e1b25e615" />

Figure 6: Physical Build for Part 3 and step 8. 

9. Use the code shown below to run this program. 

/*
  Blink and Analog Read

  This program blinks the built-in LED while reading an analog input on pin A0
  and printing the result to the Serial Monitor.

  LED blinks every second, and analog readings are printed continuously.

  Based on:
  - Blink example (public domain)
  - AnalogReadSerial example (public domain)
*/

// the setup function runs once when you press reset or power the board
void setup() {
  pinMode(LED_BUILTIN, OUTPUT); // initialize built-in LED as an output
  Serial.begin(9600);           // initialize serial communication at 9600 baud
}

// the loop function runs over and over again forever
void loop() {
  // Blink the LED
                      // wait for half a second

 

  // Read the analog input on A0
  int sensorValue = analogRead(A0);
  Serial.println(sensorValue); // Print the value to the Serial Monitor

  delay(1); // Short delay for stability in analog readings

  if(sensorValue < 400){
  digitalWrite(LED_BUILTIN, HIGH);//run if true
}
else{ 
digitalWrite(LED_BUILTIN, LOW);//run if false
}

}

In this code, there are no variables declared. The void setup initializes the LED as the output and the serial connection at 9600 baud. The void loop stores the integer of the photoresistor value, and then prints out that value. There is then a slight delay before anything happens (this is technically not needed). Then, if the value from the photoresistor is less than 400, the LED turns on, otherwise the LED stays off. 

10. Place different objects in front of the photoresistor in order to find the minimum and maximum values this circuit can detect. 

Part 4- LED dimmer using PWM 

11. Use the circuit from part 2 with the potentiometer. For this part, you have to connect the LED to a pin that is PWM capable. We chose to connect the LED to pin 9 as it has PWM capabilities. The picture below shows the physical build of the circuit for part 4. 

<img width="599" alt="image" src="https://github.com/user-attachments/assets/73fb1f07-9ded-4f82-9348-b215a7b8f537" />

Figure 7: Shows the physical build for Part 4. 

12. Use the code below to run the program which will change the brightness of the LED: 

/*
  AnalogReadSerial

  Reads an analog input on pin 0, prints the result to the Serial Monitor.
  Graphical representation is available using Serial Plotter (Tools > Serial Plotter menu).
  Attach the center pin of a potentiometer to pin A0, and the outside pins to +5V and ground.

  This example code is in the public domain.

  https://www.arduino.cc/en/Tutorial/BuiltInExamples/AnalogReadSerial
*/

// the setup routine runs once when you press reset:
void setup() {
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);

  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop routine runs over and over again forever:
void loop() {
  // read the input on analog pin 0:
  int sensorValue = analogRead(A0);
  // print out the value you read:
  Serial.println(sensorValue);
  delay(1);  // delay in between reads for stability

  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(sensorValue);                      // wait for a second
  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  delay(sensorValue); 
  int mappedValue = map(sensorValue, 0, 1023, 0, 250); 
  analogWrite(9, mappedValue); 
}


In this code, the declarations are none. The void setup initializes the LED as an output and initializes the serial connection at 9600 baud. The void loop reads the sensorValue from the pin 0, then prints out this value. There is then a 1 ms delay. Next, the LED is turned on and there is a delay before the LED is turned off. Next, the int mappedValue is the voltage from the potentiometer and then this value is used as the output for the LED with the analogWrite line. This allows the LED to become brighter or dimmer. 

13. Connect the oscilloscope to the LED pin and turn the knob off the potentiometer and see what happens to the signal on the o-scope and the LED brightness. 


# Test Equipment
1. Oscilloscope Tektronix TS2012
2. Computer to run Arduino 


   
# Test Results

Part 1 (steps 1-5): 

This program blinked the LED and then waited a delay time before turning this LED off. There was no portion of this code that was created by us. The website where the code was gathered from was https://docs.arduino.cc/built-in-examples/basics/Blink/. The latest edition was modified by Colby Newman on 8 Sept. 2016. 

Part 2 (steps 6-7)

This program allowed us to control the LED using a potentiometer. It gathered a value from the potentiometer and stored this value as an integer, and then used that value for the blinking time of the LED. The main portion of the code was found at the website https://docs.arduino.cc/built-in-examples/basics/AnalogReadSerial/. There was no name for credit. The portion we added was the part that turned on the LED and added the delay value based on the integer. This snippet is shown below: 

digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(sensorValue);                      // wait for a second
  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  delay(sensorValue); 

These modifications turned on the LED in line 1, then waited for a specific time read from the potentiometer, then turned off the LED. 

Part 3 (steps 8-11)

This program controls the LED based on the output from the photoresistor. In order to get readings, you must block the photoresistor with dark objects, we chose to use our black phone case to get the minimum and maximum readings. The min and max readings were 198 and 498. The source code was from the Arduino website and can be found at the same page as the code in Part 2 above. The portion of the code we added ourselves was: 

  if(sensorValue < 400){
  digitalWrite(LED_BUILTIN, HIGH);//run if true
}
else{ 
digitalWrite(LED_BUILTIN, LOW);//run if false
}

These code lines turn on the LED when the photoresistor is blocked by the case and reads a low value, and turns the LED off when there is nothing blocking the photoresistor. The hardest part in this code to figure out was what value to use in the if statement in order to turn the LED on only when the photoresistor was actually being blocked. 

Part 4 (steps 11-13)

The program from this part dimmed or brightened the LED using Pulse Width Modulation and was based on the input read from the potentiometer. We used the same source code from part 2 and part 3, but added a few lines that took the value from the potentiometer and used that integer to dim or brighten the LED. The code we wrote ourselves is below: 

  int mappedValue = map(sensorValue, 0, 1023, 0, 250); 
  analogWrite(9, mappedValue); 

This code stores an integer that is the sensor value, and shortens this voltage value from the scale of 0-1023 to a scale of 0-250, which is easier for the program to read. Then, we use the mappedValue integer and use that voltage value for the output to pin 9 which is the LED with PWM, and this dims or brightens the LED based on the voltage value that is stored based on turning the potentiometer. The hardest part of this code was integrating the code with the code from part 2 to make it all work. 

We also had to connect the circuit to the oscilloscope and turn the knob. When turning the knob of the potentiometer, we noticed that the brightness of the LED increased, and also the PWM width on the oscilloscope increases. 



# Discussion
**Q1** 
- **a.** *What is the value of your delay now?*
 
Changing our delay time we managed to get a rapid blink that seemed to be illuminated at 13ms.

- **b.** *What field may this "persistence of vision" play a greater role in?*
  
this "POV" has a greater role in film and animation as they rely on this POV to create an illusion of smooth motion by displaying many images (frames per second) in a quick succession.

**Q2**
- **a.** *What is the difference between analog and a digital signal*
 
The true difference between the two is that analog is an infinite number of values within a range and is great for real world processes such as temperature, sound and light. meanwhile digital signals are discrete, meaning they represent information using finite sets of values such as 0s and 1s. Digital signals are mostly used in computers and communication systems.

- **b.** *In your lab report, list a few examples of real-world examples that can be described by an analog signal. Likewise, what are the two states which can be conveyed by a digital signal?*
  
The most common real-world examples of analog signals include; temperature, sound, and light intensity. analog signals can vary the temp changes, the sound and volume changes as well as the brightness change that smoothly varies over time. the two states of digital signals, however, are on (1) which represents a high voltage/ active state. Finally the second state is off (0) which represents a low voltage or an inactive state.

- **c.** *What happens to the Serial Monitor Refresh rate as you move the potentiometer to control the LED blinking time?*

Moving the potentiometer did not affect the serial monitor's refresh rate, as this rate is determined by the speed at which the microcontroller executes the code. Adjusting the potentiometer only changed the reported value, not the frequency at which it was displayed.

**Q3** 
- *Does the LED turn on immediately after blocking the light? What about when you remove the object blocking the light, does the LED turn off immediately? Why?*

 The LED switches off/on after the light is blocked or unblocked. The reason for the slight delay occurs due to the code running the main loop a set number of times a second. Although the LED responded quickly there was still a brief bit of lag.

**Q4** 
- *Connect the oscilloscope to the LED pin and observe and record what happens to the signal and the LED brightness when you turn the knob of the potentiometer.*
 
Depending on which way you turn the potentiometer, as you increase the LED's brightness you increase the width of the PWM signal. This is due to the code taking the resistance outputted by the potentiometer and converting it to a percentage so that it can chart it to the duty cycle of the PWM wave. what we see is the time-averaged brightness of the LED, which in turn, corresponds to the encoded resistance percentage from the potentiometer.

# Conclusion
The goal of this lab was to explore different ways to interact with the microcontroller which is located on our RedBoards found from the sparkfun's kit. We examined how the digital pins function as outputs and how the analog pins can read sensor values. we also came across the PWM pins and how they operated. we also learned how to use the Arduino IDE software and make use of the Arduino Uno.

We learned that digital pins can serve as both inputs and outputs, depending on how they are programmed. In this lab, we primarily used them as inputs, while all outputs were handled as analog signals, which were ready by the analog pins. Once we understood how to manage digital outputs and analog inputs in the Arduino IDE, we wrote programs that measured the resistance of either a potentiometer or a photoresistor. The resistance values were then used to control an LED through digital outputs.

Lastly, we explored PWM (Pulse Width Modulation) as a key bridge between digital and analog signals. By measuring how long a signal remains "High," we can approximate an analog output by averaging the signal over time. We applied this concept by using the potentiometer's resistance as an input to adjust the duty cycle of PWM signal, which controlled and LED's brightness. This demonstrated that while PWM is a digital signal, it can effectively simulate analog behavior to create varying level of brightness.

This lab does a very good job of introducing us to analog and digital signals and the bridge between them. It also allows us to do some very simple code to control LEDs and how to use code to turn the LED off and on based on values being read from a photoresistor or values from a potentiometer. 
