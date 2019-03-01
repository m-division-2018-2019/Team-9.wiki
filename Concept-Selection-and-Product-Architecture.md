# Conceptual Design

Below are the identified and prioritized objectives

1.Use of Standard Parts

2.Portable

3.Maximum Punching Speed

4.Punching Method

5.Cost


Assign Weightage for the stated Objectives

|Objectives|Weightage|
|----------|---------|
|Use of Standard Parts|10|
|Portable|9|
|Maximum Punching Speed|8|
|Punching Method|7|
|Cost|6|


## PUGH Chart

|Objectives|Weightage|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4|
|----------|---------|-------------|-------------|-------------|-------------|
|Use of Standard Parts|10|++(20)|+(10)|Datum|-(10)|
|Portable|9|+(9)|+(18)|Datum|+(9)|
|Maximum Punching Speed|8|-(8)|--(-16)|Datum|-(-8)|
|Punching Method|7|+++(21)|+(7)|Datum|++(14)|
|Cost|6|+(6)|+(12)|Datum|-(-6)|
|+Score||56|47|0|23|
|-Score||-8|-16|0|-24|
|Total||48|31|0|-1|

The Best Concept is Design Idea 1



### Justifications:

|Design Idea No.|Objective|Score given|Justification|
|---------------|---------|-----------|-------------|
|1|Use of Standard Parts|20|This design consists of parts like arduino mega,stepper motor,servo motor etc|
| |Portable|9|This device is lightweight and can fit on a work table|
| |Maximum Punching Speed|-8|It punches at average speed|
| |Punching Method|21|This device employs the standard punching method|
| |Cost|6|The budget is economical and practical|
|2|Use of Standard Parts|10|This design consists of parts like arduino mega,stepper motor,servo motor etc|
| |Portable|18|It occupies the least space of all the designs|
| |Maximum Punching Speed|-16|It punches at average speed|
| |Punching Method|7|The braille letters are punched using pins|
| |Cost|12|It is the most economical solution|
|3|Use of Standard Parts|0|This device proposes some standard and some non-standard materials|
| |Portable|0|It is heavy and occupies considerable space|
| |Maximum Punching Speed|0|Has a standard punching speed|
| |Punching Method|0|It punches using pins|
| |Cost|0|The device is expensive|
|4|Use of Standard Parts|-10|It uses a lot of parts uncommon in braille generators|
| |Portable|+9|The device occupies little space|
| |Maximum Punching Speed|-8|The punching speed is relatively low|
| |Punching Method|+14|The punching method is unique and original|
| |Cost|-6|The components are extremely expensive|



**Function tree**
![](https://github.com/m-division-2018-2019/Team-9/blob/master/Screenshot%20(8).png)


Function|Sub function
--------|------------
Recognize voice|Breaking the whole speech into individual sound
Recognize voice|The recorded speech is analysed
Recognize text|Break text to tokens 
Recognize text|Recognize page end and space
Recognize text|Convert text to ASCII values
Convert text to braille|Processing
Convert text to braille|Translating
Convert text to braille|Storing braille characters
Punch in braille format|Checking accuracy
Punch in braille format|Taking new line when needed
Punch in braille format|Spacing between dots


**Clustring of the system**

![](https://github.com/m-division-2018-2019/Team-9/blob/master/Screenshot%20(13).png)


sl.no.|subsystems
------|-------
1|x-axis writing machine
2|y-axis of writing machine
3|z-axis (needle movement)
4|base elements


x-axis writing machine|y-axis of writing machine|z-axis (needle movement)|base elements
----------------------|-------------------------|------------------------|-------------
Energy interaction|0|0|0
Data interaction|1|0|0
Material interaction|0|0|0
Spatial interaction|1|0|1

Explanation-The x-axis of the writing machine will have data interaction with y-axis of writing machine for its movement.
The x-axis of writing machine will have spatial interaction with y-axis writing machine and base elements.



y-axis of writing machine|x-axis writing machine|z-axis (needle movement)|base elements
-------------------------|----------------------|------------------------|-------------
Energy interaction|0|1|0
Data interaction|1|1|0
Material interaction|0|0|0
Spatial interaction|1|1|1

Explanation-The y-axis of writing machine will have energy interaction with needle for its up and down movement of needle
or for punching of braille characters.The y-axis of writing machine will have data interaction with x-axis of writing machine and needle.The y-axis of writing machine is having spatial interaction with x-axis of writing machine,needle 
and base elements



z-axis (needle movement)|x-axis of writing machine|y-axis of writing machine|base elements
------------------------|-------------------------|-------------------------|------------
Energy interaction|0|0|0
Data interaction|0|0|0
Material interaction|0|0|0
Spatial interaction|0|1|1

Explanation-Needle is having spatial interaction with y-axis of writing machine  and base elements like paper, card sheet etc



base elements|x-axis of writing machine|y-axis writing machine|z-axis (needle movement)
-------------|-------------------------|----------------------|-----------------------
Energy interaction|0|0|0
Data interaction|0|0|0
Material interaction|0|0|0
Spatial interaction|1|1|1

Explanation-Base elements are having spatial interaction with x-axis of writing machine and y-axis of writing machine 
for its support and it has spatial interaction with needle for punching of braille characters.