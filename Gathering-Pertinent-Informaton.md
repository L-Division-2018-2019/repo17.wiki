## NEED STATEMENT : Paper cutting machine
****PROBLEM DEFINITION-Design a paper cutting machine which mainly works on the command given by the customer. This automaton should cut the paper of 210X297(A4 sheet)length,breadth and thickness upto 0.06mm . It should receive only one paper at a time. When the paper is received it should be capable of sensing it and cut the paper according to the measurement and geometry.****
## INTRODUCTION:
 We beginners want to make and explore  automatic paper cutting machine so called paper cutting robot. Scissors are used for simple paper cutting, but it becomes troublesome when it comes to complex paper cuttings, and when there are many paper to cut. So this problem can be resolved by making a robot which can cut papers according to our need. Hence there is a need to develop a machine which uses micro controller such as arduino. It is a open source prototyping platform enabling users to create interactive electronic objects that can sense and control both physically and digitally.[1]  
  
## Solutions

### 1.Early 1900's  Guillotine Paper Cutter
![](http://www.briarpress.org/?q=system/files/Screen%20shot%202012-01-08%20at%202.38.03%20PM.png)
                            fig.1

**In 1990's the technology was not so upgraded.We know that gulliotines were used to behead a criminal in medieval period  in some kingdoms.The same type of mechanism is used here, a sharp and strong blade is used to cut the paper.now also they are used in several government offices,stationaries etc,they are favourable for large stack of papers and for a clean cut.**[2]
## 2.2000's Semi Automatic Paper Cutting Machine

![](https://4.imimg.com/data4/CU/LE/MY-4048145/semi-automatic-paper-cutting-machine-500x500.jpg)
                                     fig 2

**Here we propose the design and fabrication of a fully automated paper cutter based on geneva mechanism. Our proposed system cuts paper pieces of equal lengths based on geneva mechanism. System uses a 12V motor in order to drive the entire system. We use a shaft which is directly connected to the motor. This shaft has a connecting rod which is connected to a scissor in order to drive the cutting mechanism for cutting paper. This motor shaft is connected to a sprocket which is in turn connected by a chain to another sprocket. This sprocket is now connected to a genava mechanism wheel. This wheel is used to drive paper feed into the cutter mechanism. Here we use geneva mechanism driven by another connecting z shape rod. This mechanism ensures paper feed of equal length inserted at proper time intervals. System uses a supporting frame that maintains proper coordination between feed and cutting mechanism.**

## 3.Paper Cutting Guillotine

![](https://worksafe.govt.nz/assets/Topic/Machinery/manufacturing-paper-cutting-guillotines-figure-1.png)
                            
                                       fig.3

**Paper cutting guillotines are used to cut stacks of paper or cardboard.This one is same as the 1st one but it is motor driven. Guillotines have a clamp that secures the paper in a stack, and a back gauge to control the position of the cut by positioning the stack. Similar to the action of scissors, the blade shears the paper, starting at one side of the stack.**
**Because the stack of paper is usually a few centimetres high, safety systems on the operator’s side of the guillotine will not necessarily isolate the clamp and blade hazards. However, other safety precautions can be put in place.**[4]
## 4.Die Cutting Machine (Manual)[3]

![](https://www.smarthome.guide/wp-content/uploads/2018/08/Brother-ScanNCut2-Home-and-Hobby-Cutting-Machine-min.jpg)

                                 fig.4

**This is a Scan and Cut home and hobby cutting machine.A die cutting machine usually employs a small blade to cut out elements from card stock or a number of other common materials. Die cut machines are used to cut out letters, shapes, numbers, and even custom designs. These cutouts are then used for a number of projects from crafts to  party decorations, scrapbook and everything in between.**

**Businesses and teachers will even use them as an aid to construct bulletin boards and create supplies for school room activities for example.**

**Some die cut machines can cut a variety of materials. While one model may only be able to handle paper, a different model may be able to cut materials such as fabric, felt, foam, rubber, and paper.**[4]

## 5.Mini Laser paper Cutter

![](https://hackadaycom.files.wordpress.com/2014/03/lasercutter.jpg?w=800&h=349)

                        fig.5

**This a laser based paper cutting machine.Its movement is along two axes x and y.for the movement they are using CDROM mechanism.It is using Arduino Duemilanove + GRBL (0.8c) + 100mW blue/ violet lazer with external battery power supply (5V)**
**it can cut papers,carve on wood..etc .CDROM has two stepper motor one to move along x axis and another along y.**[5]


## DIY projects

### 1.Arduino based paper cutting machine
https://www.youtube.com/results?search_query=+diy+paper+cutting+machine


### 2.Mini Lazer Paper cutter
https://www.instructables.com/id/Homework-Writing-Machine/

### 3.Automatic Paper Cutting Machine Using Geneva Mechanism.
https://www.youtube.com/watch?v=r3qf05HkfT8


##  Components and sub-components used

![capture](https://user-images.githubusercontent.com/46929651/51988442-b0388a80-24ca-11e9-8924-f79bb77e83c6.PNG)

                                             Table 1


## Direct solutions available for the need statement -
The direct solution for this problem of paper is ARDUINO DEVICE that cuts the paper to the length automatically.
A user simply inputs the length of paper and the number of strips needed via a series of buttons and a tiny OLED display, and the automated machine does the rest.
Aurdino Device: It is a micro controller that accepts the codes given by the user and performs according to the user's requirements. It has two ports input port and output port, input port is connected to the devices like laptop or mobile phones and output port is connected to the machine or robot that cuts the paper.
This machine also works with the help of bluetooth connection.
When the code is written and compiled, the user can input the required option(measurement or geometry) to be performed. The processing is followed, the output is performed by the output port. 
![](https://blog.arduino.cc/wp-content/uploads/2018/06/Screen-Shot-2018-06-14-at-11.47.17-AM.png)

                              fig.5 
 Hence when paper is fed to the machine, machine receives input via input port or bluetooth and output port signals, the machine cuts the paper accordingly to the input.[6]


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

          