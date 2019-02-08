# Designers:
1.Rashmi Mohan Arkasali  
2.Shreya C Hosagoudar  
3.Shreyas Nagathan  
4.Sumant Hebbar

# Clients
Exploration Team

# Users
Visually impaired people
****
|Questions such as|This question helps the designer to|
|-----|----|
|1.How to make device for visually impaired people easy to use,efficient,better and advanced?|Establish client's objectives|
|2.How much can it cost?|
|3.How to familiarize the visually impaired people with electronic devices of the modern world?|
|4.In what ways to increase the literacy of the braille script amongst the legally blind?|
|5.What measures are to be taken to increase access on text which is not readily available in electronic form-manuals,brochures,receipts,class handouts and more?|
|6.What can we do to increase competition and innovation and lower prices in the braille technology market?|
|7.How can the device help to increase both likelihood of being employed and an overall higher earning potential for the blind and visually impaired?|
|1.What is the maximum weight that the device can be?|Identify constraints|
|2.In what duration do you want the product?|
|3.What shape and materials can the device be made of?|
|4.What can be the size of the device?|
|5.How the machine can be made within the budget of 6000?|  |
|6.How can we make the device rechargeable?|
|7.How can we make use of solar panel and batteries in the device which is used to generate a portion of the total power in order to reduce the dependency on other power sources and as well as lower the bill?|
|Establish functions?|
|2.Where can we store features and how can we compare them with features of input?|
|3.How can we allot the signal to the object in the database corresponding to the input made to flow through pins?|
|4.How can the machine recognize the characters?|
|5.How can the machine capture the text ,store it ,convert into digital image?|
|6.How can the machine made to take variations in contrast ,colours and intensity of light into account?|
|7.What algorithm may be used to convert ASCII(from text) to Braille language?|
|8.How can the machine made to recheck that recognized text is correctly recognized or no?|
|9.How can the text be broken into tokens?|
|10.How can the machine filter ,enhance and break into segments the digital image generated?|
|11.How can the edges recognize edges of page and spaces or gaps?|
|12.Where can the recognized image be made to store?|
|13.What can be used to pop as output and how can it be linked to the digital image through software interface?|
|14.How can the data be transmitted without wires from image to processing system and then to machine?|
|15.How can the processing take place and what device can be used?|
|16.How can the code burned to the development board?|
|17.How we supply power to machine and how can the voltage be regulated.|
|18.How can we make use of servo motor to have to have rotational motion.|
|19.How can we make use of stepper motor to create linear motion for writer.|




|Observation and from Lit.Survey|Requirements|
|----|----|
|1.The Braille generator should be easily carried by the people.|The device should be portable|
|2.A child starts identifying alphabets,numbers and colours beginning from 3 years|The device is most suitable from the age of 3|
|3.Based on the cost of competing products in the market|Cost of the device should lie in the range of Rs 5,000 to Rs 6000|
|4.Child has tendency to take the attractive and colorful things to mouth|Material used should be non toxic and should not have sharp edges|
|5.Power saving|Materials such as solar panel and batteries can be used|

**1.1 List of design objectives**
a.Device must be made safe(use of non toxic material,no sharp edges).
b.Device must be affordable(less initial cost,low maintenance).
c.Device should be user friendly for all age group.
d.Device should be portable.


**1.2 Prioritize the identified design objectives**


|Goals    |Safety    |Affordable        |portable  |user friendly|Score  |
|---------|----------|------------------|----------------|--------|------|
|Safety   |***       |1                 |1               |1       |3     |
|Affordable|0        |***               |0               |1       |1     |
|Portable|0          |1                 |***             |1       |2     |
|User friendly|0     |0                 |0               |***     |0     |


The objectives in order of decreasing value of importance and the list is
1.Safety
2.Affordable
3.Portable
4.User friendly

Based on the information gathered through interaction with client,initial survey and completing phase 
1.1 the problem definition is formulated as follows

**"Design a device for visually impaired which should be safe,affordable and child friendly".**

1.3 Identify constraints
1.Cost of the device should not exceed Rs 12000/-
2.It should fit in a child's hand.

**Revised Problem Definition:"Design a device for the visually impaired from the age of 3 which should be safe,affordable and child friendly".Cost of the device should not exceed Rs 6000/- and its size equal to a child's hand."**

**1.4 Establish functions**
1.Create a portable,inexpensive and accessible device that could scan text and convert it to braille in real time.

2.Store features and compare them with features of input using Databases and PyTesseract.

3.Allot the signal and directed output to the corresponding object in the database using PyTesseract which is is an optical Character Recognizing tool for python.

4.Machine recognize the characters using PyTesseract and converts into ASCII.

5.Machine captures the text ,store it ,convert into digital image using camera(MAG-PI compatible with Raspberry PI MC interfaced) ,Database systems and Raspberry PI Microcontroller respectively.

6.Machine made to take variations in contrast ,colours and intensity of light into account using PI Tesseract.

7.Algorithm may be used to convert ASCII(from text) to Braille language is fed into microcontroller.

8.Machine made to recheck that recognized text is correctly recognized or no using algorithmic application of graph theory fed in PyTesseract.

9.Text to be broken into tokens using PyTesseract OCR.

10.Machine filters ,enhances and breaks into segments the digital image generated using interface system having MAG-PI camera and Raspberry PI microcontroller.

11.Machine recognizes edges of page and spaces or gaps using edge detection methods.

12.Recognized image be made to store in database systems.

13.GPIO pins with push button switches(6 in no.) can be used to pop as output and can  be linked to the digital image through software interface with the help of microcontroller.

14.Data can be transmitted without wires from image to processing system and then to machine through Trans-reciever(radio frequency module).

15.Processing can take place with help of microcontroller.

16.The code burned to the development board using boot loader flashing tool.

17.DC Battery can be used to supply power to machine and regulated using some voltage regulator IC's.

18.Hyperterminal used to display text if we want to in PC.

Revised Problem Definition:"Design an attractive and interactive device for the visually handicapped that can provide learning platform for written text literature as well as connectable to mobile devices and computer.Material used should be nontoxic and lightweight.The size should not exceed the size of a child's hand and the cost should not exceed Rs 6000/- 

