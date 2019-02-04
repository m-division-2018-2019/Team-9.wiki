# BRAILLE LANGUAGE ENABLED CELLPHONE
![](https://cdn.instructables.com/FJE/KSGN/I1VZ9VN8/FJEKSGNI1VZ9VN8.LARGE.jpg)

   The mobile phones today have changed human lives in many ways.# There is great need to extend various features
provided by cell phones for blind person. We strongly believe that these benefits will contribute at large and will
increase exponentially work efficiency for Visually Impaired People. Propose project is about a mobile cell phone design
which shall act as essential handled device for visually Impaired People that can be used for reading SMS effectively. The
main Objective behind this idea is to make the communicator as compact as possible so that it could be portable for VIP.
The cell phones will be user friendly and the VIP‟s won‟t feel hesitated while using this kind of cell phones.

  The proposed design would be the first of its kind as the new kind of display is being used which is made of Motor
Matrix that is only designed for the Visually Impaired People. Having such a communicator this sightless person can read
SMS with ease.
# WORKING DESCRIPTION

![](https://cdn.instructables.com/FG6/OBYF/I1VZBVZC/FG6OBYFI1VZBVZC.LARGE.jpg)

Mobile Cell-phones are already available in the market but they are not user friendly with the Visually Impaired
People. So it is basically a new kind of cell-phone for the Visually Impaired People which would be user friendly for
them. Keeping this in mind a special kind of display which would be a Matrix of Small Dc Motors is provided. Basically
Whatever Message received by the cell phone would be converted in the Braille language i.e. dot language and then it would
be given to the Dc motor Matrix and accordingly the Particular Motors would be in motion and the rest would be stationary.
By sensing these motors with their index finger the sightless person would easily understand the message.

![](https://cdn.instructables.com/FC3/3B6C/I1VZ9U78/FC33B6CI1VZ9U78.LARGE.jpg)
        
GSM module sends 8 bit ASCII Code to microcontroller. Microcontroller converts 8 Bit ASCII Code to Braille
language according to the look-up table which is stored in its memory and transfer it to latch IC through decoding
selection. Decoder will select 74373 latches IC at a time while disabling all other latch ICs. The selected Latch IC will
give input to Braille display. Above in video as an example the message “HIE” has been taken and it is shown that the same
message which is “HIE” is displayed on the output section in Braille Format.

![](https://cdn.instructables.com/FF6/4E3V/I1XEISJ7/FF64E3VI1XEISJ7.LARGE.jpg)

There is one innovative feature in our purpose system which we call braille phone locator,
Assume one condition if blind person forgot the location of mobile where they kept then this feature come in function,
he/she just need to press button of the circuit which we have provided to wear on wrist.
After pressing this button four bit binary code get generated which is uniquely coded and transmitted via RF frequency in
100 meters of range, cell phone is in build with RF receiver which can sense the signal and trigger an Alarm.......

Components/parts used|Mechanisms/Working principle identified|Link
-|-|-       
1.Small DC Motor|Working principle of a DC motor. A motor is an electrical machine which converts electrical energy into mechanical energy. The principle of working of a DC motor is that "whenever a current carrying conductor is placed in magnetic field, it experiences a mechanical force".|http://dept.ru.ac.bd/apee/sites/default/files/DC%20MotorsRU.pdf      
2.GSM module|It is use to provide serial data through 9-pin connector to serial to parallel converter(74164).It works on AT-commands which are given through laptop or computer.Full Type Approved Quad Band Embedded GSM Module (GSM 850/900 1800/1900) [7] with AT command [7] set and RS232 interface on CMOS level.This GSM wireless data module is the ready a solution for remote wireless applications, machine to machine or user to machine and remote data communications in all vertical market applications.|file:///C:/Users/MOHAN%20B%20ARKASALI/Downloads/GSMModule%20(1).pdf
3.LCD crystal display|Liquid crystal display screen works on the principle of blocking light rather than emitting light.LCD's requires back light as they do not emits light by them. We always use devices which are made up of LCD's display which are replacing the use of cathode ray tube.|https://components101.com/buzzer-pinout-working-datasheet
4.RF transmitter and receiver|RF signals travel in the transmitter and receiver even when there is an obstruction.RF transmitter receives serial data and transmits to the receiver through an antenna which is connected to the 4th pin of the transmitter.|https://www.engineersgarage.com/electronic-components/rf-module- transmitter-receiver
5.Receiver module|An RF transmitter receives serial data and transmits it wirelessly through RF through its antenna connected at pin4.The transmission occurs at the rate of 1Kbps-10Kbps.The transmitted data is received by an RF receiver operating at the same frequency as that of the transmitter.|https://www.engineersgarage.com/electronic-components/rf-module-transmitter-receiver
6.Buzzer|Working Principle of Magnetic Buzzers.The vibrating disk in a magnetic buzzer is attracted to the pole by the magnetic field.When an oscillating signal is moved through the coil,it produces a fluctuating magnetic field which vibrates the disk at a frequency equal to that of the drive signal.|https://components101.com/buzzer-pinout-working-datasheet
                      
# Small DC motor
![](https://www.elprocus.com/wp-content/uploads/2014/03/112.jpg)
# GSM Module
![](https://5.imimg.com/data5/GH/VG/MY-39950296/gsm-module-sim900a-modem-with-sma-antenna-500x500.jpg)
# LCD crystle display
![](https://images-na.ssl-images-amazon.com/images/I/41orT%2BII8xL._SX385_.jpg)
# RF transmitter and receiver
![](http://robotechshop.com/wp-content/uploads/2016/04/RF-Transmitter-Receiver-Pair.jpg)
# Receiver module
![](https://www.rfsolutions.co.uk/images/16-channel-smd-gps-receiver-module-p82-80_medium.jpg)
# Buzzer
![](https://cdn.shopify.com/s/files/1/2640/3158/products/Squishy-Circuits_Piezzo-Buzzer.jpg?v=1525723149)


#  PCB Designing 
![](https://cdn.instructables.com/FED/DM5M/I1WH6MOZ/FEDDM5MI1WH6MOZ.LARGE.jpg?auto=webp)

# Making of Braille Display.
![](https://cdn.instructables.com/FCF/TIES/I1XEIR0P/FCFTIESI1XEIR0P.LARGE.jpg)
Single braille character made up of six dots in arrangement of 3 x 2 format

To make braille display do following steps:
1. Take an thick acrylic sheet of 4 x 4 inch
2. Make six holes in combination of 3 x 2 to form one character where the diameter of the hole is slightly grater than our small dc vibrator motor
3.Now fix all motors in that holes and make connections on the braille display circuit board which we have made in circuit designing step
And then it is followed by Coding.

In this competiting world ,Braille language enabled cellphone is really helpful and advanced solution for visually impaired people.





