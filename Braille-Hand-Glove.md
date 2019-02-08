![](https://cdn.instructables.com/F39/IFWK/I5J57AD6/F39IFWKI5J57AD6.RECT2100.jpg)
![](https://cdn.instructables.com/FOA/4JRI/I50XEDUU/FOA4JRII50XEDUU.MEDIUM.jpg)

# Basic Principle

The six dots forming the cell permit sixty three different patterns of dot arrangements. It is matched with alphabets, numbers and special symbols of the English language. The Braille glove contains six vibration motors. These are fixed in five fingers and center palm. The basic technique used in the hand glove based on retrieval value of English letter value from the user typed in the keyboard. It is converted into Braille value and activated the corresponding motors. So based on the position of vibration the blind person can understand the value of the letter. For example if the user can type the letter “r”. It is converted int Braille value as 1,2,3,5 and this value activates the corresponding motors in Braille hand glove. This conversion program in written in high tech C language and it is recorded in micro controller of the hand glove. Any blind person can wear this glove in right hand, and understand the English letters through vibration instead of touch the Braille sheet. Similarly the whole word or sentence is converted into Braille vibration and send to blind person. Based on this method the visible person and deaf and blind person can communicate effectively. 
 
# Design Concept

![image](https://user-images.githubusercontent.com/47137918/52457393-8690fa80-2b7f-11e9-8d4d-babdb4d92a95.png)

## Step 1:List of Components


![](https://cdn.instructables.com/FWB/X67R/I5J574G3/FWBX67RI5J574G3.LARGE.jpg)

Components|Mechanism/Working Principle|link
-|-|- 
Slot Sensors|Slot sensors, sometimes called optical fork sensors because of their "forked" shape, detect objects that pass between the two arms—one with the emitter, the other with the receiver. The fixed slot width provides reliable opposed-mode sensing of objects as small as 0.30 mm.|<https://www.bannerengineering.com/us/en/products/sensors/slot-sensors-and-part-sensing-arrays.html#all>
Vibration motors|A mechanical device which generates vibrations with unbalanced force on its driveshaft|www.vibratormotor.in/
Vibration motor driver IC DRV1117|Allows for constant vibratory force during operation|
Comparator IC LM324|Device that compares two voltages or currents and outputs digital signal indicating larger|<https://en.wikipedia.org/wiki/Comparator>
AVR Micro controller development board (ATMEGA 8)|Control device which incorporates a microprocessor|<https://en.wikipedia.org/wiki/Microcontroller>
CC 2500 Trans receiver (Radio Frequency module)|Consists of transmitter and reciever|<https://en.wikipedia.org/wiki/Transceiver>
6 Potentiometers|Three terminal device with sliding or rotating contact acting as voltage divider|<https://en.wikipedia.org/wiki/Potentiometer>
Woolen Gloves||
Power Supplies|Supplies power||

## Step 2:Mounting Vibratory Motors on the glove

A total of six vibration motors are used in the project. the vibration motors are placed on the five fingers and palm as shown in the figure.

## Step 3:Mounting Slot Sensors on the glove

![](https://cdn.instructables.com/F0H/A0HG/I5J577H5/F0HA0HGI5J577H5.LARGE.jpg)

![](https://cdn.instructables.com/FYF/SMTI/I5J577HU/FYFSMTII5J577HU.LARGE.jpg)

![](https://cdn.instructables.com/FCR/3ODZ/I5J577II/FCR3ODZI5J577II.LARGE.jpg)

Place the slot sensors on the glove as shown in the figure.
The circuit for slot sensors is as shown in the figure.

## Step 4:Connecting Vibration Motors to DRV117
All the vibration motors are connected to the vibration motor driver IC DRV1117 for voltage conversion.

## Step 5: Connecting Slot Sensors to Comparator IC
The output of the slot sensors is analog hence to digitize the output we connect it to comparator IC LM324. We use 6 variable potentiometers in a voltage divider circuit.

## Step 6: Atmega 8 Microcontroller Development Board
We use an atmega 8 development board for processing .
We developed an ASCII to braille conversion algorithm which we fed in the controller, vice versa we also developed a braille to ASCII conversion algorithm. Therefore effective two way communication can be established.

## Step 7: CC 2500 Trans Receiver (Radio Frequency Module)
The CC 2500 Trans receiver module is used for transmitting data wirelessly from the PC to the hand glove and vice versa. This wireless module has a range of up to 100 meters. This makes the hand glove portable, comfortable to use and eliminates the use of unnecessary wires and cables for interfacing the hand glove to the PC. The module consists of two parts, one is the transmitter and the other is the receiver. Both the transmitter and the receiver can be interchanged. This module transmits characters in the form of its American Standard Code for Information Interchange (ASCII) values.

## Step 8:Power Supplies

![](https://cdn.instructables.com/F1G/6TOL/I5J579ID/F1G6TOLI5J579ID.LARGE.jpg)

Power supply used in the circuit is a 9V DC battery. The microcontroller development board requires an operating voltage of 3.3 Volts and other electronic circuits involving different ICs like the comparator IC and the motor driver IC require a voltage of about 5 Volts. Therefore, we have designed voltage regulator circuits using some passive components and special voltage regulator ICs.
Figure shows the circuit diagram of a 5 Volt voltage regulator circuit. The IC used here is the LM7805 5 Volts, 3 pin voltage regulator. This is a low power, low cost IC.

## Step 9:Software Implementation

![](https://cdn.instructables.com/FTN/T3OH/I5J579OW/FTNT3OHI5J579OW.LARGE.jpg)

The Integrated Development Environment (IDE) used for the proposed system is AVR Studio for compiling and running the code on the ATmega8 development board. The conversion code for converting Braille to text and vice versa is written in Embedded C. The boot loader flashing tool used for burning the code on the development board is HID boot flash as shown in Figure. The HyperTerminal used for displaying the text is the FLASH MAGIC terminal with the help of which the RF module can transmit the text data in the form of its American Standard Code for Information Interchange (ASCII) values. This terminal displays the text to be read/written using the hand glove. This HyperTerminal is linked with Graphical User Interface which enables the user to link the text read/written to the internet.
Figure shows the Graphical User Interface which is developed using MATLAB for reading as well as writing text online. This is linked to web pages and internet. The Graphical User Interface can also be made by using Code Composer Studio but using MATLAB is very easy and convenient.




