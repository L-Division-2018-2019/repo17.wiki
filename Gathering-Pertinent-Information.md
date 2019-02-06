## INTRODUCTION:
 We beginners want to make and explore  automatic paper cutting machine so called paper cutting robot. Scissors are used for simple paper cutting, but it becomes troublesome when it comes to complex paper cuttings, and when there are many paper to cut. So this problem can be resolved by making a robot which can cut papers according to our need. Hence there is a need to develop a machine which uses micro controller such as arduino. It is a open source prototyping platform enabling users to create interactive electronic objects that can sense and control both physically and digitally.[1]  


***
## Solutions

>## 1.Early 1900's  Guillotine Paper Cutter
![](https://media.bookbindersmuseum.org/media/2016/05/cutter-241x300.jpg)
                           
                    fig.1 Guillotine Paper Cutter[1]

**In 1990's the technology was not so upgraded.We know that gulliotines were used to behead a criminal in medieval period  in some kingdoms.The same type of mechanism is used here, a sharp and strong blade is used to cut the paper.now also they are used in several government offices,stationaries etc,they are favourable for large stack of papers and for a clean cut.**[2]
>## 2.2000's Semi Automatic Paper Cutting Machine

![](https://4.imimg.com/data4/CU/LE/MY-4048145/semi-automatic-paper-cutting-machine-500x500.jpg)
                                    
                    fig 2 Semi Automatic paper cutting Machine[2]

**Here we propose the design and fabrication of a fully automated paper cutter based on geneva mechanism. Our proposed system cuts paper pieces of equal lengths based on geneva mechanism. System uses a 12V motor in order to drive the entire system. We use a shaft which is directly connected to the motor. This shaft has a connecting rod which is connected to a scissor in order to drive the cutting mechanism for cutting paper. This motor shaft is connected to a sprocket which is in turn connected by a chain to another sprocket. This sprocket is now connected to a genava mechanism wheel. This wheel is used to drive paper feed into the cutter mechanism. Here we use geneva mechanism driven by another connecting z shape rod. This mechanism ensures paper feed of equal length inserted at proper time intervals. System uses a supporting frame that maintains proper coordination between feed and cutting mechanism.**

>## 3.Paper Cutting Guillotine

![](https://worksafe.govt.nz/assets/Topic/Machinery/manufacturing-paper-cutting-guillotines-figure-1.png)
                            
                                       fig.3 Paper cutting Guillotine[3]

**Paper cutting guillotines are used to cut stacks of paper or cardboard.This one is same as the 1st one but it is motor driven. Guillotines have a clamp that secures the paper in a stack, and a back gauge to control the position of the cut by positioning the stack. Similar to the action of scissors, the blade shears the paper, starting at one side of the stack.**
**Because the stack of paper is usually a few centimetres high, safety systems on the operator’s side of the guillotine will not necessarily isolate the clamp and blade hazards. However, other safety precautions can be put in place.**[4]

>## 4.Die Cutting Machine (Manual)[3]

![](https://www.smarthome.guide/wp-content/uploads/2018/08/cricut-explore-air-2-min.jpg)

                                 fig.4 Die Cutting Machine[4]

**This is a Scan and Cut home and hobby cutting machine.A die cutting machine usually employs a small blade to cut out elements from card stock or a number of other common materials. Die cut machines are used to cut out letters, shapes, numbers, and even custom designs. These cutouts are then used for a number of projects from crafts to  party decorations, scrapbook and everything in between.**

**Businesses and teachers will even use them as an aid to construct bulletin boards and create supplies for school room activities for example.**

**Some die cut machines can cut a variety of materials. While one model may only be able to handle paper, a different model may be able to cut materials such as fabric, felt, foam, rubber, and paper.**[4]

>## 5.Mini Laser paper Cutter

![](https://hackadaycom.files.wordpress.com/2014/03/lasercutter.jpg?w=800&h=349)

                        fig.5 Mini Laser Paper Cutter[5]

**This a laser based paper cutting machine.Its movement is along two axes x and y.for the movement they are using CDROM mechanism.It is using Arduino Duemilanove + GRBL (0.8c) + 100mW blue/ violet lazer with external battery power supply (5V)**
**it can cut papers,carve on wood..etc .CDROM has two stepper motor one to move along x axis and another along y.**[5]



***
## DIY projects

>### 1.Arduino based paper cutting machine
https://www.youtube.com/results?search_query=+diy+paper+cutting+machine


>### 2.Mini Lazer Paper cutter
https://www.instructables.com/id/Homework-Writing-Machine/

>### 3.Automatic Paper Cutting Machine Using Geneva Mechanism.
https://www.youtube.com/watch?v=r3qf05HkfT8



***
##  Components and sub-components used

|Sl.No|Components used Parts Used|Mechanism,working Principle Identified|Links|
|-----|--------------------------|--------------------------------------|-----|
|-|Mechanical or electrical|-|-|
|1|2Pcs Nema 17 stepper motor|Converting input pulses into Precise defined  positioning, and also producing torque and speed|[stepper motor](http://www.mosaic-industries.com/embedded-systems/microcontroller-projects/stepper-motors/specifications)|
|2|Aurdino Uno R3| Used to  write and upload computer code to the physical board.|[arduino]( https://learn.sparkfun.com/tuto rials/what-is-an-arduino/all )|
|3|Expansion Board A4988 Driver| Used to maintain speed, control stepper motors|[expansion board]( http://www.robotpark.com/A4 988-Driver-CNC-ShieldExpansion-Board-for-Arduino )|
|4|2 Pcs A4988 Stepper Motor Driver|This product is a breakout board for Allegro A4988 DMOS Microstepping Driver with Translator and Overcurrent Protection. This stepper motor driver lets you to operate bipolar stepper motors in full-, half-, quarter-, eighth-, and sixteenthstep modes, with an output drive capacity of up to 35 V and 2 A. |[stepper motor driver]( https://www.google.com/searc h?biw=1366&bih=657&ei=oT RMXLzfOI_d9QPtiJKYDA&q =what+is+2+Pcs+A4988+Step per+Motor+Driver&oq=what+ is+2+Pcs+A4988+Stepper+Mo tor+Driver&gs_l=psyab.3...1844.15024..15850...1.0. .5.560.3556.0j8j5j0j1j1......0.... 1j2..gwswiz.....6..0i71j35i39j0j0i22i30j 33i10._aXLUhlf0CY )|
|5|Mg90S Metal Gear Servo |It has High output power, with added  strength and durability|[gear servo](strength and durability.  https://engineering.tamu.edu/m edia/4247823/ds-servomg90s.pdf)|
|6|Benbox|It is a software, which controls the speed, It is used  to define rpm at which the given product has to be run. The software developed by its own team 'BENBOX'. After constantly upgrading the software features improved steadily. The software is mainly used to control the laser engraving machine of 'BENBOX'. After connected upper computer and lower computer, we can use the software for precise control|[benbox software]( file:///C:/Users/RACHNA/Do wnloads/BENBOX%20Softwa re%20Manual.pdf )|

                                             Table 1



***
## Direct solutions available for the need statement -
The direct solution for this problem of paper is ARDUINO DEVICE that cuts the paper to the length automatically.
A user simply inputs the length of paper and the number of strips needed via a series of buttons and a tiny OLED display, and the automated machine does the rest.
Aurdino Device: It is a micro controller that accepts the codes given by the user and performs according to the user's requirements. It has two ports input port and output port, input port is connected to the devices like laptop or mobile phones and output port is connected to the machine or robot that cuts the paper.
This machine also works with the help of bluetooth connection.
When the code is written and compiled, the user can input the required option(measurement or geometry) to be performed. The processing is followed, the output is performed by the output port. 
![](https://blog.arduino.cc/wp-content/uploads/2018/06/Screen-Shot-2018-06-14-at-11.47.17-AM.png)

                                         fig.6 Aurdino Device[6]
 Hence when paper is fed to the machine, machine receives input via input port or bluetooth and output port signals, the machine cuts the paper accordingly to the input.[6]



***
### Table 2 :Cost of the identified components

               
|Sl.NO|PRODUCT|COST ESTIMATION|
|-----|-------|---------------|
|1.|2Pcs Nema 17 stepper motor.|800|
|2.|Aurdino Uno R3|650|
|3.|Expansion Board A4988 Driver|750|
|4.|2 Pcs A4988 Stepper Motor Driver|700|
|5.|Mg90S Metal Gear Servo|760|
|6.|Benbox|FREE|
|7.|Laser|ESTIMATION NEEDED|
|8.|OLED DISPLAY|300|
|TOTAL||3960|

          