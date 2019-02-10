# Problem Definition:
Designing an automatic and interactive paper cutting machine, which cuts the paper as per the user requirements and is capable of cutting desired patterns on that paper.This machine accepts A4 size paper and only one paper at a time.The machine is to be designed such that it is portable and cost shouldn't exceed Rs.4000.It should be able to run for atleast 3 hours.It has the functioning of intake of the paper, cutting the paper with precise measurement and desired pattern and being interactive with the clients. 

                         Table.1 List of inputs,outputs of the system.

**INPUTS**|**OUTPUTS**
-|-
1.One A4 size paper|1.Paper which is cut
2.Measurements|2.
3.Simple Pattern|3.
4.| |4.


# Black Box Model
                   INPUT                                             OUTPUT


               Electrical Energy-->                               -->Mechanical output
                                        PAPER      
                   A4 size paper-->     CUTTING                  -->Paper of desired measurement and pattern     
                                        MACHINE   
                       Commands -->                               -->Displayed data



# List of Functions 

1. >****Asking for the measurement and Pattern.****
1. >****Intaking the A4 size sheet.****
1. >****Cutting the Paper to the desired Length (Length given by the client).****
1. >****Cutting simple Patterns on A4 size paper.****
1. >****Interacting(Displaying the size and pattern).****

Paper Cutting Machine/Robot|                         
-|
***
Ineracting



***

# Glass Box representation of system in terms of functional blocks

> ## Function 1: Intaking:
* > ### Intaking the A4 size paper.

> ## Function 1: Cutting
* > ### Cutting the paper to the desired measurements.
* > ### Cutting the paper into simple, required patterns on A4 size paper.         

> ## Function 2: Interacting
* > ### Asking for the measurements.
* > ### Accepting the measurements and design patterns on A4 size paper.
* > ### Displaying the details of paper which is cut.

***

                             







                                            Table Morphological Chart
Function|Mean1|Mean2|Mean3|Mean4
-|-|-|-|-
1.`Intaking`|![](https://cdn.bestadvisor.com/reviews/86/e4/86e43d4e290873a65407792e54b8a78a.jpg)Manually feeding one paper|Pick and feed rollers![fig 1. pick and feed rollers](https://origin2images-rainbowresource.netdna-ssl.com/products/004684.jpg)|Paper rolls |![](https://www.blogdot.tv/wp-content/uploads/2018/06/an-automated-paper-cutter.png)Placing on cutter's base
2.``Sensing``|Optical Sensing|||-
3.``Cutting``|![](https://images-na.ssl-images-amazon.com/images/I/71t7UGkz2IL._SL1500_.jpg)Pair of Scissors|![](https://thumbs.dreamstime.com/z/office-paper-cutter-knife-blades-isolated-white-60588467.jpg)Blades|![](https://sc01.alicdn.com/kf/HTB1gjynHXXXXXanXVXXq6xXFXXXU/222546708/HTB1gjynHXXXXXanXVXXq6xXFXXXU.jpg_.webp)Lasers|![](https://5.imimg.com/data5/OS/RC/MY-172068/hand-towel-tissue-paper-dispenser-500x500.jpg)Dispensers
4.`Interacting`|[Motion Sensors](https://www.google.com/search?q=motion+sensers+for+paper+sensing&oq=motion+sensers+for+paper+sensing&aqs=chrome..69i57.12541j0j7&sourceid=chrome&ie=UTF-8)|Sound signals|![](https://www.rhydolabz.com/images/29/DIS2905.jpg)OLED display|![](https://i5.walmartimages.com/asr/211691d6-e224-437e-8a73-5f901316027d_1.2e06255fd914e22a6b1806b582e5102f.jpeg?odnHeight=450&odnWidth=450&odnBg=FFFFFF)Buttons and switches





