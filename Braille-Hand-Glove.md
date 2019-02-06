![](https://www.bing.com/images/search?view=detailV2&ccid=a2Phys5Q&id=3531E0B255A46A3A65010BC1ED7D335C6B7DEDBE&thid=OIP.a2Phys5Q46oxnMaFjIUxQAHaGK&mediaurl=https%3a%2f%2fcdn.instructables.com%2fF39%2fIFWK%2fI5J57AD6%2fF39IFWKI5J57AD6.RECT2100.jpg&exph=575&expw=691&q=Braille+Hand+Glove&simid=608026338135705880&selectedIndex=0&ajaxhist=0)
![](https://www.bing.com/images/search?view=detailV2&ccid=a2Phys5Q&id=3531E0B255A46A3A65010BC1ED7D335C6B7DEDBE&thid=OIP.a2Phys5Q46oxnMaFjIUxQAHaGK&mediaurl=https%3A%2F%2Fcdn.instructables.com%2FF39%2FIFWK%2FI5J57AD6%2FF39IFWKI5J57AD6.RECT2100.jpg&exph=575&expw=691&q=Braille+Hand+Glove&simid=608026338135705880&selectedindex=0&ajaxhist=0&vt=0)
https://www.bing.com/images/search?view=detailV2&ccid=a2Phys5Q&id=3531E0B255A46A3A65010BC1ED7D335C6B7DEDBE&thid=OIP.a2Phys5Q46oxnMaFjIUxQAHaGK&mediaurl=https%3A%2F%2Fcdn.instructables.com%2FF39%2FIFWK%2FI5J57AD6%2FF39IFWKI5J57AD6.RECT2100.jpg&exph=575&expw=691&q=Braille+Hand+Glove&simid=608026338135705880&selectedindex=0&ajaxhist=0&vt=0
[Working Prototype](https://www.youtube.com/watch?v=YayaQAAZCz0&feature=youtu.be)
Step 1:List of Components
![](https://cdn.instructables.com/FWB/X67R/I5J574G3/FWBX67RI5J574G3.LARGE.jpg)
| Sl.No. | Components | Mechanism/Working Principle | 
| ------ | ---------- | --------------------------- | 
| 1 | Slot Sensors | Precise detection of pointer positions Standardised housing |
                     Certification to ATEX and IECEx
                     For the connection to intrinsically safe circuits thanks to NAMUR interface
                     Wide operating temperature range 
| 2 | Vibration motors | A mechanical device which generates vibrations with unbalanced force on its driveshaft |
| 3 | Vibration motor driver IC DRV1117 | Allows for constant vibratory force during operation |
| 4 | Comparator IC LM324 | Dvice that compares two voltages or currents and outputs digital signal indicating larger |
| 5 | AVR Micro controller development board (ATMEGA 8) | Control device which incorporates a microprocessor |
| 6 | CC 2500 Trans receiver (Radio Frequency module) | Consists of transmitter and reciever |
| 7 | 6 Potentiometers | |
| 8 | Woolen Gloves | |
| 9 | Power Supplies | |
Step 2:Mounting Vibratory Motors on the glove
A total of six vibration motors are used in the project. the vibration motors are placed on the five fingers and palm as shown in the figure.
Step 3:Mounting Slot Sensors on the glove
 https://cdn.instructables.com/F0H/A0HG/I5J577H5/F0HA0HGI5J577H5.LARGE.jpg
Place the slot sensors on the glove as shown in the figure.
The circuit for slot sensors is as shown in the figure.
Step 4:Connecting Vibration Motors to DRV117
All the vibration motors are connected to the vibration motor driver IC DRV1117 for voltage conversion.
Step 5: Connecting Slot Sensors to Comparator IC
The output of the slot sensors is analog hence to digitize the output we connect it to comparator IC LM324. We use 6 variable potentiometers in a voltage divider circuit.
Step 6: Atmega 8 Microcontroller Development Board
We use an atmega 8 development board for processing .
We developed an ASCII to braille conversion algorithm which we fed in the controller, vice versa we also developed a braille to ASCII conversion algorithm. Therefore effective two way communication can be established.
Step 7: CC 2500 Trans Receiver (Radio Frequency Module)
The CC 2500 Trans receiver module is used for transmitting data wirelessly from the PC to the hand glove and vice versa. This wireless module has a range of up to 100 meters. This makes the hand glove portable, comfortable to use and eliminates the use of unnecessary wires and cables for interfacing the hand glove to the PC. The module consists of two parts, one is the transmitter and the other is the receiver. Both the transmitter and the receiver can be interchanged. This module transmits characters in the form of its American Standard Code for Information Interchange (ASCII) values.
Step 8:Power Supplies
https://cdn.instructables.com/F1G/6TOL/I5J579ID/F1G6TOLI5J579ID.LARGE.jpg
Power supply used in the circuit is a 9V DC battery. The microcontroller development board requires an operating voltage of 3.3 Volts and other electronic circuits involving different ICs like the comparator IC and the motor driver IC require a voltage of about 5 Volts. Therefore, we have designed voltage regulator circuits using some passive components and special voltage regulator ICs.
Figure shows the circuit diagram of a 5 Volt voltage regulator circuit. The IC used here is the LM7805 5 Volts, 3 pin voltage regulator. This is a low power, low cost IC.
Step 9:Software Implementation
https://cdn.instructables.com/FTN/T3OH/I5J579OW/FTNT3OHI5J579OW.LARGE.jpg
The Integrated Development Environment (IDE) used for the proposed system is AVR Studio for compiling and running the code on the ATmega8 development board. The conversion code for converting Braille to text and vice versa is written in Embedded C. The boot loader flashing tool used for burning the code on the development board is HID boot flash as shown in Figure. The HyperTerminal used for displaying the text is the FLASH MAGIC terminal with the help of which the RF module can transmit the text data in the form of its American Standard Code for Information Interchange (ASCII) values. This terminal displays the text to be read/written using the hand glove. This HyperTerminal is linked with Graphical User Interface which enables the user to link the text read/written to the internet.
Figure shows the Graphical User Interface which is developed using MATLAB for reading as well as writing text online. This is linked to web pages and internet. The Graphical User Interface can also be made by using Code Composer Studio but using MATLAB is very easy and convenient.
Step 9:




