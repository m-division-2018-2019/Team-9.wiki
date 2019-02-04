    
![](https://cdn.instructables.com/FIA/BRUV/HZ13J40D/FIABRUVHZ13J40D.LARGE.jpg?auto=webp&width=933)

The automatic braille is a device to assist the visually impaired to "read" text messages,especially those text messages that are displayed at train stations.This system essentially is an english text to braille conversion with the use of a microcontroller and solenoids.
This project has 2 parts. The input part consist of standard lab issued keypad, that is used to enter english text in the form of ASCII code, the output part consist of 6 solenoids to protrude the ASCII equivalent character in braille. The algorithm "scroll" through the english text character by character and then turning on/off the solenoids to form the corresponding braille character.Skill level: Basic soldering and C++ programming skills.

Components/parts used|mechanism/working principle involved|link
-|-|-
1.PIC18F4550|The PIC18F is one of the families of pic microcontrollers and PIC18F4550 is its member.A microcontroller contains one or more CPUs along with memory and programmable input/output peripherals.Program memory in the form of ferroelectric RAM,NOR flash or OTP ROM is also often included on chip,as well as a small amount of RAM.|http://microcontrollerslab.com/introduction-pic18f4550-microcontroller/
2.Solenoids|A solenoid is a very simple component,that includes a coil of wire that is covered around a core made out of a metal.When a current is applied to the solenoid,it has the effect of assembling a consistent magnetic field.Electricity changes to magnetism then it changes to electricity and,therefore,these two forces are united into one.|https://www.elprocus.com/different-types-of-solenoid-working-applications/
3.Diode|A diode is a simple electrical device that allows the flow of current only in one direction.So it can be said to act somewhat like a switch.A specific arrangement of diodes can convert AC to pulsating DC,hence it is sometimes also called as a rectifier.It is derived from "di-ode " which means a device having two electrodes.The symbol of a p-n junction diode is shown below,the arrowhead points in the direction of conventional electric current flow.|https://electricalstudy.sarutech.com/diode-working-principle-and-types-of-diode/index.html
4.Resistors|The working of a resistor can be explained with the similarity of water flowing through a pipe.Consider a pipe through which water is allowed to flow.If the diameter of the pipe is reduced,the water flow will be reduced.If the force of the water is increased by increasing the pressure,then the energy will be dissipated as heat.|http://www.circuitstoday.com/working-of-resistors
5.keypad|Initially,all rows are set to 0(LOW) and all Columns are set to 1(HIGH).When a key press occurs the column pin will get contacted to the row pin and makes the entire column state to low.To identify the exact pin at the column,we need to scan each row by sending 1 (HIGH) and read the state at Column pins.The column which changes the state from 0(LOW) to 1(HIGH) then that is the location of the pressed key (Passes the HIGH signal from Row to Column pin).|https://www.factoryforward.com/4x4-matrix-keypad-principle-interfacing-arduino/
6.LCD|Liquid crystal display screen works on the principle of blocking light rather than emitting light.LCD's requires backlight as they do not emits light by them.We always use devices which are made up of LCD's displays which are replacing the use of cathode ray tube.|https://www.elprocus.com/ever-wondered-lcd-works/
7.Rainbow Ribbon Cables|Ribbon cables are usually seen for internal peripherals in computers,such as hard drives,CD drives and floppy drives.On some older computer systems (such as the BBC Micro and Apple II series) they were used for external connections as well.The ribbon-like shape interferes with computer cooling by disrupting airflow within the case and also makes the cables awkward to handle,especially when there are a lot of them;as a result,round cables have almost entirely replaced ribbon cables for external connections and are increasingly being used internally as well.|https://en.wikipedia.org/wiki/Ribbon_cable
8.12V DC Voltage Supply|Across the slip ring DC voltage is takes place.A dc generator is an electrical machine,which converts mechanical energy into direct current electricity.This energy conversion is based on the principle of production of dynamically induced EMF.All the generators work on a principle of dynamically induced e.m.f.|link
9.Current for the Solenoid Motors : 1.5A|The basic principle of the current transformer is the same as that of the power transformer.Whenever an alternating current flows through the primary winding,alternating magnetic flux is produced,which then induces alternating current in the secondary winding.|link

Skill level: Basic soldering and C++ programming skills.


# PIC18F4550
![](https://cdn-images-1.medium.com/max/1200/1*WKKNCMKqg6yEkowj28CHng.jpeg)

# 6 Solenoids to display 1 braille character (extendable with more solenoids to cover more braille characters)
![](https://cdn-shop.adafruit.com/1200x900/412-00.jpg)
# Diode
![](https://www.elprocus.com/wp-content/uploads/2017/06/Diode-Symbol.jpg)
# Resistors
![](https://upload.wikimedia.org/wikipedia/commons/thumb/7/75/Electronic-Axial-Lead-Resistors-Array.jpg/1200px-Electronic-Axial-Lead-Resistors-Array.jpg)
# Keypad
![](http://www.circuitbasics.com/wp-content/uploads/2017/05/Arduino-Keypad-Tutorial-3X4-and-4X4-Keypads.jpg)
# LCD
![](https://www.robomart.com/image/cache/catalog/RM2491/16x4-character-lcd-display-for-arduino-raspberry-pi-robotics-lcd-rm2491-by-robomart-2559-500x500.jpg)
# Rainbow Ribbon Cables
![](https://ae01.alicdn.com/kf/HTB1iC6mLpXXXXXmXVXXq6xXFXXXq/5meters-lot-ribbon-cable-26-WAY-Flat-Color-Rainbow-Ribbon-Cable-wire-Rainbow-Cable-26P-ribbon.jpg_640x640.jpg)
# 12V DC Voltage Supply
![](https://images-na.ssl-images-amazon.com/images/I/51ISIvwT7GL._SX355_.jpg)
# Current for the Solenoid Motors : 1.5A
![](https://i2.wp.com/www.miniphysics.com/wp-content/uploads/2012/07/solenoid-magnetic-field.jpg?ssl=1)

# Building the Circuit Board.
![](https://cdn.instructables.com/FYO/8YNT/HZ13J5TJ/FYO8YNTHZ13J5TJ.LARGE.jpg?auto=webp&crop=3:2)

# Connecting the PIC18 Micro Controller
![](https://cdn.instructables.com/FFA/PW8T/HZ13J612/FFAPW8THZ13J612.LARGE.jpg?auto=webp)

Port A (RA0-RA5) of the micro controller is connected to the solenoid motors.
Port B (RB0-RB7) of the micro controller is connected to the keypad.
Port D (RD0-RD7) of the micro controller is connected to the LCD.

# Solenoid Motors
![](https://cdn.instructables.com/F3T/HG57/HZ13J6CM/F3THG57HZ13J6CM.LARGE.jpg?auto=webp&width=522)

# Putting Everything Together
![](https://cdn.instructables.com/FQZ/OGML/HZ13J3UI/FQZOGMLHZ13J3UI.LARGE.jpg?auto=webp&width=800)

The rainbow ribbon cables are connected to micro controller, input and output devices. We used a 12V DC voltage supply to the solenoid motors.

Ball typed magnets are placed on top of the pistons of the solenoid motors as indicator. It is placed in such a way that the magnets will pop up and down in response to the message being typed. Ball shape has a nicer touch and feel.
The algo: user enter english text with ASCII equivalent into the system, character by character. The ASCII value is then used in the lookup table to perform 2 actions: turning on/off the respective solenoids, display as english text for normal user.