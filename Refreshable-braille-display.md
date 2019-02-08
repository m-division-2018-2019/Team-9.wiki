**# Refreshable Braille Display**

![](https://cdn.instructables.com/FVP/6JL3/J8QGET9D/FVP6JL3J8QGET9D.LARGE.jpg?auto=webp&width=634&crop=3:2)

 A mechanical braille embosser cost over a 1000$USD and an electric goes from 3000$ up to 5000$. This isn’t, by any means, a finish product. This  machine is an open source project, and there is  tremendous potential to improve its design. OpenBraille will reduce the cost of these printers and it will allow anyone with a visual imparity to read and write.  Because it’s harder to build a precise machine out of 3D printed parts, I we chose a different system. Instead of impacting and applying all the energy in a single hit, OpenBraille uses a physical encoder and a roller. This way, the embossing is gradually done and the parts can be easily printed.

OpenBraille uses widely available parts on the market. Most of the components are originally used for 3D printers. The brain of the embosser is an arduino mega with a RAMPS board. The following parts are needed for the build:

|Components/Parts Used|Cost|Link|Mechnaisms/Working|
|---------------------|----|----|------------------|
|Arduino Mega|22,19 $ 1x 22,19 $|www.instructables.com|The ATmega2560 on the Mega 2560 comes preprogrammed with a bootloader that allows you to upload new code to it without the use of an external hardware programmer. |
|RAMPS Board|9,95 $ 1x 9,95 $|www.instructables.com|a number of Arduino expansion boards can be added to the system as long as the main RAMPS board is kept to the top of the stack.|
|Stepper Drivers|4,49 $ 3x 13,47 $|www.instructables.com|A stepper drive is the driver circuit that controls how the stepper motor operates. Stepper drives work by sending current through various phases in pulses to the stepper motor. |
|End Stops|1,49 $ 2x 2,98 $|www.instructables.com|We can hook up a board using a 3 power cable|
|Servo Motors|4,07 $ 1x 4,07 $|www.instructables.com|The servo circuitry is built right inside the motor unit and has a positionable shaft, which usually is fitted with a gear (as shown below). The motor is controlled with an electric signal which determines the amount of movement of the shaft.|
|Steppers|15,95 $ 2x 31,90 $|www.instructables.com|They are typically digitally controlled as part of an open loop system for use in holding or positioning applications.
|Clamps|1,99 $ 4x 7,96 $|www.instructables.com|A clamping circuit (also known as a clamper) will bind the upper or lower extreme of a waveform to a fixed DC voltage level. These circuits are also known as DC voltage restorers. Clampers can be constructed in both positive and negative polarities.|
|Lead screw Rods|13,53 $ 2x 27,06 $|www.instructables.com|
|Pillow Block|2,99 $ 4x 11,96 $|www.instructables.com|Pillow block bearing mounts attach to the outside of a channel and can be used as simple hinges. ... Actobotics is a robotics building system based around extruded aluminum channels, gears, precision shafts, and ball bearings.|
|Linear Bearings|3,99 $ 4x 15,96 $|www.instructables.com|It is called a linear circuit because the output of such a circuit is a linear function of its inputs. ... Linear circuits are important because they can amplify and process electronic signals without distortion.|
|Coupler|6,19 $ 2x 12,38 $|www.instructables.com|Coupling (electronics) ... Coupling is also the transfer of electrical energy from one circuit segment to another. For example, energy is transferred from a power source to an electrical load by means of conductive coupling, which may be either resistive or hard-wire.|
|Screws|9,99 $ 1x 9,99 $|www.instructables.com|
|Power Supply|-|www.instructables.com|

**Printing the Parts**

![](https://cdn.instructables.com/FCE/Y01L/J8QGEY72/FCEY01LJ8QGEY72.LARGE.jpg?auto=webp&crop=3:2)

**Building the Frame**
![](https://cdn.instructables.com/FYY/168X/J8QGEYKH/FYY168XJ8QGEYKH.LARGE.jpg?auto=webp&width=830&crop=3:2)

__
A little bit of wood working. It should really be an enclosed casing for security but on the mean time it’s only a frame. It’s basically a plywood board put together to support the parts. 

**Machining the Pins**

![](https://cdn.instructables.com/FLZ/DZLW/J8QGEZNJ/FLZDZLWJ8QGEZNJ.LARGE.jpg?auto=webp&width=400)First of all, the head of the nail has to be cut. The other end of the nail has to be grinded round, this is what will emboss the dots, so, make it pretty.

Then, we have to make a hole on the nut. Use a punch to guide the hole. Then, use the dremmel to finish the hole.

Finally, with a soldering station, add a drop of thin on the nut so to fix the pin on it.

**Assembling the Encoder**

![](https://cdn.instructables.com/FJG/1MTN/J8QGEZS7/FJG1MTNJ8QGEZS7.LARGE.jpg?auto=webp&width=800)

The 3d printed parts have to be cleaned for them to fit nicely. The holes for the pins are smaller. Therefore, by using a dremmel with a bit of the size of the pins the holes will be perfect.

**Building the Roller**

![](https://cdn.instructables.com/FIQ/AGWX/J8QGF06Q/FIQAGWXJ8QGF06Q.LARGE.jpg?auto=webp&width=800)

The roller can now be mounted in the bearing support with two M3 screws.

**Screwing the Rods**

![](https://cdn.instructables.com/FMP/05H8/J8QGF0DU/FMP05H8J8QGF0DU.LARGE.jpg?auto=webp&width=800&crop=3:2)

There are 4 rods. Two linear rods for the bearings and two lead screws rods. All the rods have to be in the same plane. For that, there are four spacers that go underneath the lead screws brackets.All the rods have to be parallel. For the linear rods to be parallel use the Calibration_spacer and the Endstop_holder. For the lead screws to be parallel to the linear rods use the roller assembly and the encoder assemble. Places the assemblies on the far right and screw the brackets into the board. Place the assemblies on the far left and screw the rest of the brackets. The lead screw should be free to turn.

**Adding the Steppers**

![](https://cdn.instructables.com/FLF/7XHT/J8QGOGAB/FLF7XHTJ8QGOGAB.LARGE.jpg?auto=webp&width=800)

 Screw the support into the stepper and insert the coupler into the shaft. Make sure its straight and screw the support into the board.

**Mounting the Z axis and Power Supply**

![](https://cdn.instructables.com/FL3/ILQL/J8QGPB2W/FL3ILQLJ8QGPB2W.LARGE.jpg?auto=webp&width=800)

**Connecting the Electronics**

![](https://cdn.instructables.com/FFI/08NT/J8QGOH94/FFI08NTJ8QGOH94.LARGE.jpg?auto=webp&width=900)

First, we need to place the stepper drivers in the ramps board (big red board in the pictures). There is place for 5 drivers, we will only use the first 3, as labeled in the board insert the drivers for the X, Y and Z(only one). The drivers (small red in the pictures) have to be inserted the right way, so look at the pictures before inserting the pins in the headers. Now the ramps board can be added to the arduino (blue board in the pictures).

**Getting the Software**

https://github.com/carloscamposalcocer/OpenBraille


