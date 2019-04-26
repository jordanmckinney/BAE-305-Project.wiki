# 305 Project File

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
The Arduino is connected to the computer through the USB port. From the 5V pin on the Arduino a wire is connected to the red (+) bus on the bread board, and from the GND pin a wire is connected to the blue (-) bus on the breadboard. The red bus on the breadboard is connected to A1, where it is in line with the photoresistor. The photoresistor begins at B1 and ends at B4. The Arduino is connected to the photoresistor from pin A0 to the breadboard at A4. Also connected to the 4 bus on the breadboard is a 10 kohm resistor at the C4 pin. The resistor stretches to the C9 pin, and is connected to the ground bus through a wire at D9. The relay is also connected ot ground from the top right pin. The center pin goes to the Arduino, and the pin on the left of the relay goes to the red wire of the headlight. 

![](https://github.com/jordanmckinney/BAE-305-Project/blob/master/FA0E858F-530D-4543-9750-DF16D342B45B.jpeg)

![](https://github.com/jordanmckinney/BAE-305-Project/blob/master/4064BC41-DC64-4B9D-9D52-D953AD5ADE04.jpeg)

![](https://github.com/jordanmckinney/BAE-305-Project/blob/master/43D68DCF-8AFA-44B6-BBF1-CBE2053CC856.jpeg)



Add in relay

## Battery Monitor
On the other side of the breadboard we have our battery monitoring circuit laid out. A voltage divider is set up with one 10 kohm resistor (voltage side) and one 5 kohm resistor (ground side). Connected to the output of the voltage divider is A1 on the breadboard, which is also connected to the Arduino at pin .  

![](https://github.com/jordanmckinney/BAE-305-Project/blob/master/17a62d3868a14f7f8e38ea9729668de1.jpeg)
 
![](https://github.com/jordanmckinney/BAE-305-Project/blob/master/ada64d54fcac4f71a7ad7121271da6dd.jpeg)

Other side of breadboard:
Arduino to A1, A1 to middle of v divider
red side to 10kohm to 5kohm to ground
LED to 330 ohm 
![](https://github.com/jordanmckinney/BAE-305-Project/blob/master/LEDBlue.jpeg)
![](https://github.com/jordanmckinney/BAE-305-Project/blob/master/LEDGreen.jpeg)
![](https://github.com/jordanmckinney/BAE-305-Project/blob/master/LEDRed.jpeg)



# Testing Description
Could another test engineer replicate your tests?
### Headlight
We performed tests using the photoresistor to get the values of different shades of light. Using these results we were able to determine at what value we wanted the headlight to automatically turn on. A table of the different values we found is shown below.

![](https://github.com/jordanmckinney/BAE-305-Project/blob/master/table.PNG)

### Battery Monitor
The most time consuming testing we performed was related to the battery's state of charge description. We modeled our testing after other battery state of charge graphs and tables similar to the one below. 
 
![](https://github.com/jordanmckinney/BAE-305-Project/blob/master/SOCGraph.jpeg)

We took readings at different levels of 


# Decision Discussion
 Could competent engineer build on top of your design with modifications to provide different capabilities?

We tried to use three different colored LEDs and quickly discovered that they were not made for 12V, as they blew up. We settled on a color changing LED paired with a 330 ohm resistor. The next decision we had to make was whether or not to use a relay, which we decided to use. It was a struggle figuring out how to use the relay, but once we did it worked perfectly. One improvement that could have been made was the use of the voltage divider. On the surface it did the job, but how it allowed the voltage to flow was not ideal. We ended up having a few grounding issues with the voltage divider and in the end did not get it to work exactly how we wanted. The major issue we had was the type of wires that came with our Arduino were not the best suited to fit our circuits' needs. 

# Test Results Discussion
Are the capabilities of the system described? Where would this design work? How well does it work? What are its limitations? What can it not do?


# Testing Results
Were the test results described correctly? Were the proper tests performed to measure system capabilities?
