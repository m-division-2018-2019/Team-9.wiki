![](https://i.ytimg.com/vi/v1g8lJbK9u4/hqdefault.jpg)

Introduction
Louis Braille (4 January 1809 – 6 January 1852) was a French educator and an inventor of a system of
reading and writing for use by the visually impaired, his system remains known worldwide simply as
Braille.
Braille consists of a system of six or eight possible dot combinations that are arranged in a fixed
matrix, called a cell. Every dot can be set or cleared, giving 61 combinations in six-dot & 256
combinations in eight-dot Braille. All dots of a Braille page should fall on the intersections of an
orthogonal grid.
When texts are printed double-side (recto-verso), the grid of the verso text is shifted so that its dots fall
in between the recto dots. Braille has a low information density.
An average page of 25x 29 cm, can have 32 characters on a line & 27 lines in a page. A typical dot has
a diameter of 1.8 mm. This project presents a solution to such a problem, making learning process for an
unsighted person easy.
As all textbooks will not be available in Braille script as well as Audio recordings of all textbooks are
not available. We will take the image of content in the textbook and it will be reproduced as Braille script for persons who are blind.
1. C. SCOPE
The scope of this project can be as
follows:
Taking input as any font, size, character, then, comparing it with the features stored already in the
database. Latter part can be feature extraction, which will compare all the features of input with the
database and if the feature matches, then the corresponding object in database is the required output of the
system all these functions are performed by Pi Tesseract an optical Character Recognizer and then
according to the signal allotted to the object, signal will flow through particular GPIO pins and get popped
accordingly. Taking this to another level, this project can be implemented in various languages too. Here,
input will be in different language, suppose Hindi, Punjabi, or Gujarati etc. Now, according to the letters of
these languages, Buttons will be popped up. As Indian languages are phonetic in nature, implementing it
further for other languages will not be a big problem.
Coming up next is converting this project directly to speech. Some readers or researchers may believe
that converting directly to speech is better option for visually challenged people. We think that the pleasure
a person receives in reading a novel or a book cannot be compared to merely listening it.
2. A. SYSTEM SHEMATIC
Figure 7
Below Flowchart shows the block schematic of our project. It shows that the raw text is captured by the
camera. The camera then sends the Captured Image to the micro-Controller (Raspberry Pi) Which in turn
converts it into Braille Text.




2. B. BLOCK DIAGRAM 
 
 
 ![image](https://user-images.githubusercontent.com/47137918/52412002-83582900-2b03-11e9-939d-fb2d499a55b5.png)
 
Figure 8 Design Flow 

The blocks which perform Image Acquisition, enhancement, character segmentation, Edge detection, filtering etc and the comparison with the database to finally recognize the character optically is done by Pi Tesseract 
2. C. HOW OPTICAL CHARACTER RECOGNITION IS DONE? 
 
 
 
 ![image](https://user-images.githubusercontent.com/47137918/52412243-3032a600-2b04-11e9-8193-c6632b0ecfc8.png)
 
 
Figure 9 

Adaptive Thresholding It is a technique Used in Pi Tesseract, where in spatial and Luminous (i.e. the variations in the intensity of light) variations are taken into account 
Connected Component Analysis It is an algorithmic application of Graph theory where subsets of connected components (i.e. the components with very high correlation) are uniquely labelled based on a given heuristic (i.e. a set of parameters). 
Find Text Lines and Words It finds various break points and page ends and words in a line. 
Recognize Word Pass 1 Out of the 2 passes to recognize the word, first pass detects the word in context. And passes it further to pass 2. 
Recognize Word Pass 2 This Pass confirms that the word recognized in pass 1 is indeed correct. That is it is used for confirmation purpose. 
2. D. COMPONENTS AND SPECIFICATIONS 
|Sl.no.|Components|Function|Link|
|------|------|------|------|
|1|Camera|The camera used in this project is a high resolution camera that usually suits our need (MAG PI – Compatible with Raspberry Pi). A webcam will also work with our project, but for better quality and better results, we will be using high resolution camera. MAG-PI is the camera that we are using in our project.|<https://www.raspberrypi.org/products/camera-module-v2/>|
|2|Raspberry Pi|Raspberry Pi is a very widely used Micro-Controller , especially for Image Processing Purposes, As it makes the task very easy|<https://www.raspberrypi.org/>|
|3|Push Button Switches|These are used to pop up the Braille script that we are going to output. In all there are 6 such switches|<https://en.wikipedia.org/wiki/Push-button> 
3. SYSTEM DESIGN IN EAGLE Given below is circuit diagram of our system: 
 
 
 
 
 
 
 
 
 
 
Figure 10 Circuit diagram 
Text To Braille Converter 
http://www.iaeme.com/IJECET/index.asp       59 editor@iaeme.com 
The circuit diagram shown above is implemented on eagle and this is not final, we may change it further according to our needs. The above circuit diagram is drawn in Eagle software. This diagram only contains six puch button switches, which we will be using in our project. Basic connection between switches and Raspberry Pi is given. Connection table is given below 
Table 1 Connection Table 
SWITCH NO. GPIO PIN NO. SWITCH 1 GPIO2 SWITCH 2 GPIO3 SWITCH 3 GPIO4 SWITCH 4 GPIO10 SWITCH 5 GPIO9 SWITCH 6 GPIO11 
4. A. IMPLEMENTING THE SYSTEM Suppose input sentence is Example1:  “I AM READING A BOOK FROM MORNING.” Now this sentence will be broken down into tokens by Pi Tesseract OCR, which will be letters as given below: I,A,M,R,E,A,D,I,N,G,A,B,O,O,K,F,R,O,M,M,O,R,N,I,N,G Now in grade 1 braille, all these characters will be matched from the lookup table which will be a part of our Database. 
4. B. LOOK-UP TABLE Lookup tables are special table in which there are two columns, the first is for Braille and second is its representation in English alphabet. 
Table 2 Look-Up Table 
CHARACTER SIGNAL A 1 B 1,2 C 1,4 D 1,4,5 E 1,5 F 1,2,4 G 1,2,4,  5 H 1,2,5 I 2,4 J 2,4,5 K 1,3 L 1,2,3 M 1,3,4 N 1,3,4,  5 O 1,3,5 P 1,2,3, 
Kaustubh Bawdekar, Ankit Kumar and Rajkrishna Das 
http://www.iaeme.com/IJECET/index.asp           60 editor@iaeme.com 
CHARACTER SIGNAL  4 Q 1,2,3,  4,5 R 1,2,3,  5 S 2,3,4 T 2,3,4,  5 U 1,3,6 V 1,2,3,  6 W 2,4,5,  6 X 1,3,4,  6 Y 1,3,4,  5,6 Z 1,3,5,  6 Now, for grade 1 Braille the tokenized text will be matched with lookup table if any match exists, the corresponding signal will be sent according to values. 
4.C. TECHNIQUES INVOLVED IN THE PROCESSING OF THE IMAGE 
Image acquisition Acquiring the image in other terms is known as Image acquisition. We acquire our Image using Mag –Pi camera directly Interfaced with Raspberry Pi. 
Image Enhancement This is improvement of digital image quality. Contrast adjustment is made by histogram acquisition. And it also increases the visibility of the Image. 
Filtering The technique of median filtering is used in the filtering section. A median filter operates over a window by selecting the median intensity in the window in which it is supposed to operate. Median filter is an example of Non-linear filtering, it is often used to remove noise. . 
Edge Detection At first the edges in the image is determined with the help of edge detection methods, hence finding the boundaries. 
Character Segmentation Partition of image into several components. Segmentation is an important part of any image recognition system, one extracts the objects for further processing such as description or recognition of a character. 
 
 
Text To Braille Converter 
http://www.iaeme.com/IJECET/index.asp       61 editor@iaeme.com 
Character Recognition The captured feature extracted image is compared with the images early stored in the system for character recognition. 
Separation of words Here the letters obtained are separated to words. We set a threshold value for space, if value obtained is greater than threshold value it is considered as letter else space and thus separation of words takes place. 
5. CONCLUSION Thus we have successfully created a Low Cost Text to Braille Converter. We’ve also added an added functionality of Text to Audio to help the visually impaired in reading books, or listening to them directly.
