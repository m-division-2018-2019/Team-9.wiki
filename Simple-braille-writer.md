Introduction
    The fascinating triangle of conversion technologies arise between text,speech and braille.These are enabling technologies that allow speech to be converted into text as might happen in the creation of a letter,that allows text to
be converted into speech as might happen in the reading of a book for enjoyment and then,the additional steps taking text
into braille for the braille user.The every day application of these technologies in making information and computers
accessible to the visually impaired is an important  assistive technology area.

   The spectral analysis of speech is an important theoretical and practical component of this introductory material.Then this is followed by sections that examine the three technologies,speech-to-text,text-to-speech and braille conversion in detail.These sections describe the technological principles used and the equipment and applications that follow.The section on braille conversion  has additional material on more specialized braille application like braille refreshable dispalys,reading machines and access to telecommunication devices.


column 1|column 2|column 3
--------|--------|--------
component|mechanism|link
Arduino nano|Nano V 3 based on ATmega328 microcontrollers has a small size and can be used together with model boards for solderless wiring . It has the similar structure with arduino uno but different in size and with additional analog in A6,A7. To reduce the size ,components are mounted on both sides of the PCB|www.instructables.com
A4988 stepper driver|A4988 is a complete microstepping motor driver with built in translator for easy operation this product in full,half,one fourth,one eighth and one sixth step operate bipolar stepper motors output drive capacityof upto 35v and 2A. A4988 includes a fixed off time current regulator the regulator in show or mixed decay modes. A4988 convertor is the key to the easy implementation . As long as the step input inputting one pulse drives the motor one microstep. There are no phase sequence tables,high frequency control lines,or complex interfaces to program A4988 interface is very suitable for complex microprocessor is unavailable |www.instructables.com
Bluetooth serial transceiver module|  Bluetooth module board Series with led indicator light , use 150mA and 3.3V regulation chip.with VCC.GND.TXD.RXD foot for the Bluetooth .with "Re-search" button (on/off/wake foot for it , external MCU outinput "high level"can control module to re-search).|www.instructables.com
CD drive stepper motor slider linear guide micro|A stepper drive is the driver circuit that controls how the stepper motor operates .stepper drives work by sending current through various phases in pulses to the stepper motor|www.electricaltechnology.org
2 piece 360-degree rotation servo motor| Servo motors receives a control signal that represents a desired output position of the servo shaft and apply power to its DC motor until its shaft turns the that position.It uses the position sensing device to figure out the rotational position of the shaft ,so it knows which way the motor must turn to move the shaft to the instructed position .The shaft commonly does not rotate freely around similar to a DC motor ,however rather can just turn 200 degrees|www.elporocus.com
1 piece 180-degree servo motor|servo motors are self contained electric devices that rotate or push parts of a machine with great precision.These motors run on electricity from a battery with high rpm and they can rotate about 180 degree|



 


# Step 1: Part 1 : Creating Liner Motion for Writer
![](https://cdn.instructables.com/F7D/ASO7/JHKU0I23/F7DASO7JHKU0I23.LARGE.jpg)
![](https://cdn.instructables.com/F53/JY4I/JHKU0I5K/F53JY4IJHKU0I5K.LARGE.jpg)
We need to and fro motion to write the stuff in the paper. There is plenty of videos are out there to create such mechanical motion using different methods. But by using stepper motor we can do it very easily with high accuracy.

So to avoid mechanical stuff creation I used stepper motor which is coming with a slider, you can build it your own, if you are interested building your own then you can follow this link.

Once the mechanical part is done we have to follow steps to do the electrical configuration

Follow the image do the circuit configuration.
Make sure to put
Pin 6: Enable
Pin 5: Step
Pin 4: Direction
Upload the code of basicMove2 in your Arduino nano and open the serial monitor and use "f" for forwarding and " "b" backward and test your circuit. check are you able to achieve proper linear motion or not with accuracy.
You can use series of fbfbffbbfffbbb like command too.

# Part 2 : Writer Head (Up and Down Motion)
![](https://cdn.instructables.com/FCE/JWNT/JHKU0IBC/FCEJWNTJHKU0IBC.LARGE.jpg)
![](https://cdn.instructables.com/F8J/R066/JHKU0IE5/F8JR066JHKU0IE5.LARGE.jpg)
There are different ways of doing up and down motion. You can do it by using a solenoid actuator. But here I'm using a simple pen for it with help of a servo motor.

Take any simple ball pen having a removable refill.
Create a hole in the top after pushing the refill inside, make sure your hole should go through both sides of pen and refill.
Create another hole in the refill and attach a string to it.
Put the refill back, and create a hole in pen below the refile hole make sure to do it at least 2-3 cm lower than the refile.
Now tie an elastic rubber on top through pen and refile.
Use the 180 degrees Servo motor, and set it to 0 degrees and attach the string to the nob.
Now when the nob rotates anti-clockwise 180, the refill will be pulled out and when it will move back to 0 degrees because of the elastic band on the top it will move back inside.
Attach the signal pin to pin number 8 in Arduino nano.
Upload the code of basicMove2 in your Arduino nano and open the serial monitor and use "n" and test your circuit.
You can use series of nnnnnnnnn command too, and check if it is working or not.
Increase decrease rotation angle to get desire motion.


# Part 3: Paper Roller
![](https://cdn.instructables.com/F6W/ZMZ1/JHKU0I3C/F6WZMZ1JHKU0I3C.LARGE.jpg)
![](https://cdn.instructables.com/FSU/38B6/JHKU0I3O/FSU38B6JHKU0I3O.LARGE.jpg)
Now the paper roller, it is the most interesting and challenging part.

Remove the injection syringe rubber.
Cut the plastic gear to circle.
Put it in the rubber and apply some glue.
Attach it the servo and secure it with glue.
Create another one like above.
Attach the signal pin to pin number 9 and 10 in Arduino nano.
Upload the code of basicMove2 in your Arduino nano and open serial monitor and use "p" and test your circuit.
You can use series of pppppppppp command too, and check if it is working or not.
Increase decrease rotation angle to get desired speed.
Try to adjust the speed by changing the potentiometer which is present inside the servo.
Make the rotation in same direction and speed (this is the most important and tedious work).

# Part 4 : Bluetooth Module Integration 
![](https://cdn.instructables.com/FOL/CMJJ/JHKU0I24/FOLCMJJJHKU0I24.LARGE.jpg)
This part is the easiest part.

Do the above circuit configuration and it is done.
It will help you to send voice command using the Arduino Voice Control.
You can search for "Arduino Bluetooth module hc-05" in google you will get cool examples.


# Part 5 : Assemble All
![](https://cdn.instructables.com/FM4/WMWR/JHKU0I59/FM4WMWRJHKU0I59.LARGE.jpg)
https://cdn.instructables.com/FFE/G0QI/JHKU2OCZ/FFEG0QIJHKU2OCZ.LARGE.jpg
![](https://cdn.instructables.com/FFE/G0QI/JHKU2OCZ/FFEG0QIJHKU2OCZ.LARGE.jpg)
Clean the sheet.
Using double tape, add servos motor as shown in the figure.
Attach extra plastic piece on the linear slider and place it on top of two servos.
Make sure to put it parallel with the paper roller.
Now attach the pen head, make sure it should not touch the surface and on servo rotation it should punch a hole on the tape.
Attach the pin Arduino nano.
Upload the code of basicMove2 in your Arduino nano.
Open serial monitor and check all the commands
f for forwarding
b for back
p for paper rolling
n for moving pen to up and down.
Once all the function verified now it is ready to for printing Braille.

# Part 6: Make the Circuit Compact
![](https://cdn.instructables.com/FPA/1FEG/JHUTPWXL/FPA1FEGJHUTPWXL.LARGE.jpg)
Step 8: Lets Print Braille
Open Brallie.ino file, open the serial monitor of Arduino IDE.
Put the paper under the rolling paper motor.
Send some space i.e (" ") in the command and click enter.
Paper will slide inside.
Do it till it crosses the writer's head.
Then you can send your command in the monitor, the actual text.
Open you Bluetooth app and connect to Bluetooth and send voice command.
flip the paper to see the braille language.
I tried few words like hi, hello and welcome you can see the sample output paper.
You can change below parameters in the code to get the results specific to you.
Gap between braille columns : int steps = 30;
Line gap between braille first two dots to next two dots rows : int paperLine = 250;
Speed of linear slider : int stepperDelay = 500;
Speed of writer head : int servodelay = 500;
Number of character per line : int n = 10;




