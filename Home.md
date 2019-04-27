# 305 Project File
 Lukas Banhidy, Jordan McKinney, Audley Smith, & Stephen Woolums

# Summary

We had two individual ideas that were combined into one project. The project consisted of modifying a custom built electric bicycle by adding an automatic headlight and a battery monitoring system. We added a photo sensor onto the bicycle to detect when low-light conditions are present. The photo sensor sends data to the Arduino and if the reading is low enough the Aurduino automatically turns on the headlight. We also added a battery monitoring system to the bicycle so that we are able to determine the charge state of the battery. This required using the Arduino to read changes in battery voltage and compare those voltages to a table to determine the current percentage of remaining battery life. The Arduino then prints the value while also changing the color of the LED to correspond with a charge state of high, medium, or low. 

# Design Description

The following is the code we used to program our Arduino.

[[Click Here|https://github.com/AudleySmith2/Code/wiki]]

We used this code as well as the circuits described below to build our project.

# Materials

The materials we used in this project were one breadboard, one Arduino, one relay, one 12V battery, one headlight, one color changing LED, one computer, two 10 kohm resistors, one 5 kohm resitor, one 330 ohm resistor, and a mess of wires.

# Circuit Design

## Headlight
The Arduino is connected to the computer through the USB port. From the 5V pin on the Arduino a wire is connected to the red (+) bus on the bread board, and from the GND pin a wire is connected to the blue (-) bus on the breadboard. The red bus on the breadboard is connected to A1, where it is in line with the photoresistor. The photoresistor begins at B1 and ends at B4. The Arduino is connected to the photoresistor from pin A0 to the breadboard at A4. Also connected to the 4 bus on the breadboard is a 10 kohm resistor at the C4 pin. The resistor stretches to the C9 pin, and is connected to the ground bus through a wire at D9. The relay is also connected to ground from the GND pins. The VOC pin goes to the red (+) bus, and the K1 and K2 pins connect to the red and black wires of the headlight respectively. 

## Battery Monitor
On the other side of the breadboard we have our battery monitoring circuit laid out. A voltage divider is set up with one 10 kohm resistor (voltage side) and one 5 kohm resistor (ground side). Connected to the output of the voltage divider is A1 on the Arduino. The battery positive and ground wires are connected to the breadboard red (+) and blue (-) buses respectively. The LED is wired as follows: first leg to DC pin 2 on Arduino, second leg to 330 ohm resistor which goes to ground, third leg to DC pin 3 on Arduino, fourth leg to DC pin 4 on Arduino. 

The pictures below show the circuit described above.

![](https://github.com/jordanmckinney/BAE-305-Project/blob/master/CD91AB69-2B1A-459B-9A35-E0124F76EE33.jpeg)
 
![](https://github.com/jordanmckinney/BAE-305-Project/blob/master/19BC081E-D4CF-4128-9E5E-97BB65E7C73C.jpeg)

![](https://github.com/jordanmckinney/BAE-305-Project/blob/master/FA0E858F-530D-4543-9750-DF16D342B45B.jpeg)

![](https://github.com/jordanmckinney/BAE-305-Project/blob/master/43D68DCF-8AFA-44B6-BBF1-CBE2053CC856.jpeg)

# Testing Description

## Headlight
We performed tests using the photoresistor to get the values of different shades of light. Using these results we were able to determine at what value we wanted the headlight to automatically turn on. A table of the different values we found is shown below.

![](https://github.com/jordanmckinney/BAE-305-Project/blob/master/table.PNG)

## Battery Monitor
The most time consuming testing we performed was related to the battery's state of charge description. We modeled our testing after other battery state of charge graphs and tables similar to the one below. 
 
![](https://github.com/jordanmckinney/BAE-305-Project/blob/master/SOCGraph.jpeg)

We took readings at different levels of chargedness, recorded their values, and found what would be considered to be high, low, and medium for the battery we used. We measured both the voltage outputs at the voltage divider and the battery itself. We did this in order to calibrate the Arduino to output the correct percentage, since it reads from the voltage divider. The following table has the voltage divider values on the left and the actual battery values on the right. The graph shows the percentage of the battery life as it corresponds to an actual numerical value of the battery's voltage.

![](https://github.com/jordanmckinney/BAE-305-Project/blob/master/chart1.png)

![](https://github.com/jordanmckinney/BAE-305-Project/blob/master/table.png)

# Decision Discussion

We tried to use three different colored LEDs and quickly discovered that they were not made for 12V, as they blew up. We settled on a color changing LED paired with a 330 ohm resistor. The next decision we had to make was whether or not to use a relay, which we decided to use. It was a struggle figuring out how to use the relay, but once we did it worked perfectly. One improvement that could have been made was the use of the voltage divider. On the surface it did the job, but how it allowed the voltage to flow was not ideal. We ended up having a few grounding issues with the voltage divider and in the end did not get it to work exactly how we wanted. The major issue we had was the type of wires that came with our Arduino were not the best suited to fit our circuits' needs. 

# Test Results Discussion

The system we built is able to detect low-light conditions and power on a headlight. It is also able to read the state of charge of a battery, print the value on a screen, and light an LED with a color corresponding to the percentage of charge left. This system was designed to fit onto an electric bicycle, to be used for personal use. Below are pictures of the LED, the red light is showing "low" battery percentage, the blue light is showing "medium" battery percentage, the green light is showing "high" battery percentage. The red or low corresponds to a percentage of 30-0, the blue or medium corresponds to a percentage of 60-30, and the green corresponds to a percentage of 100-60.
The design works well doing what it was designed to do, that being said it would not work well under different conditions. For example, a larger battery, a different headlight, or extremely rough conditions. 

![](https://github.com/jordanmckinney/BAE-305-Project/blob/master/LEDRed.jpeg)

![](https://github.com/jordanmckinney/BAE-305-Project/blob/master/LEDGreen.jpeg)

![](https://github.com/jordanmckinney/BAE-305-Project/blob/master/LEDBlue.jpeg)

# Test Results 

The test results of the tests we performed are shown in the tables and graphs below. 

State of Charge determination testing:
![](https://github.com/jordanmckinney/BAE-305-Project/blob/master/chart1.png)


![](https://github.com/jordanmckinney/BAE-305-Project/blob/master/table.png)

Photoresistor value needed to turn on the headlight test:

![](https://github.com/jordanmckinney/BAE-305-Project/blob/master/table.PNG)
