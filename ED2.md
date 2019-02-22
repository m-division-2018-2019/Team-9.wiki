Task 2.1 Problem definition:
         We want a device that converts speech to braille language which makes the best use of google assistant and the device should also have increased output rate it should be have most efficient code to achieve proper linear motion with high rate of accuracy.The device has some constraints like the gap between columns and the line gap needed between braille first two dots to next two dot rows and the speed of line slider,increased speed of writer head,characters per line,characters stored in memory.The functions performed by this device are recognize the characters,recognize the voice store it and convert it to braille,it recheck the recognized text,break speech into tokens,recognize space,punch accurate letters. 
Task 2.2 List the inputs,outputs of the system and represent black box model

![](https://github.com/m-division-2018-2019/Team-9/blob/master/Screenshot%20(7).png?raw=true)

column1|column2
-------|--------
input |output
power supply|notification
voice command|voice converted to braille
code|speech to braille

Task 2.3 List the functions of the system 
* Store features and compare with input features.
* Move up and down to punch letters.
* Recognize letters.
* Recognize voice and convert it into braille.
* Recheck that recognized text is correct or not.* 
* Break text into tokens.
* Machine should recognize edge of page and space.
* Recognized voice should be stored.
* Punch letters accurately.

![](https://github.com/m-division-2018-2019/Team-9/blob/master/Screenshot%20(8).png?raw=true)

2.3.2 Write the glass box representation of the system in terms of functional blocks (requirements in the system with respect to user action)

![](https://github.com/m-division-2018-2019/Team-9/blob/master/Screenshot%20(9).png?raw=true)



2.4.Complete the morphological chart by exploring the other alternative means of achieving the functions

column 1|column 2|column 3|column 4|
--------|--------|--------|---------
Function|Mean 1|Mean 2|Mean 3
Recognize voice|google assistant|Evernote|Dragon dictation
convert text to braille|microprocessor|translator
punch in braille format|needle|pen|stylus

Design idea 1
![](https://github.com/m-division-2018-2019/Team-9/blob/master/20190221_201327.jpg)

Design idea 2
![](https://github.com/m-division-2018-2019/Team-9/blob/master/20190221_201310.jpg)

Design idea 3
![](https://github.com/m-division-2018-2019/Team-9/blob/master/IMG-20190222-WA0006.jpg)

Design idea 4
![](https://github.com/m-division-2018-2019/Team-9/blob/master/IMG-20190222-WA0008.jpg)