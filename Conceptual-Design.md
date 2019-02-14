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

![blk](https://user-images.githubusercontent.com/46929651/52657383-8ea1bf00-2f1e-11e9-9e08-d25ff4195212.JPG)

                 


List of Functions 
1. Intake of A4 size paper
1. Interacting
1. Cutting
1. Dispensing


1.Intake of paper

|steps|User actions|System actions|
|-----|------------|--------------|
|1|placing the paper|-------------|
|2|-----------------|Sensing of paper|
|3|-----------------|Intake of paper|

2.Interacting


|Steps|User actions|System actions|
|-----|------------|--------------|
|1|--|Ask for pattern and dimensions|
|2|--|Accept the input|
|3|--|Display the dimensions and pattern|


3.Cutting

|Steps|User actions|System actions|
|-----|------------|--------------|
|1|--|Cuts the paper according to the dimensions given by user|

4.Dispensing

|Steps|User action|System actions|
|-----|-----------|--------------|
|1|--|Dispense the processed paper|



## Funtion Tree


![fun](https://user-images.githubusercontent.com/46929651/52737340-215f5e00-2ff2-11e9-89a9-5fb7f1e84e3c.JPG)





# Glass Box representation 

![g](https://user-images.githubusercontent.com/46929651/52658153-61561080-2f20-11e9-9a8f-5a63418a15d1.JPG)


       Table Morphological Chart
Function|Mean1|Mean2|Mean3|Mean4
-|-|-|-|-
1.`Intaking`|![](https://cdn.bestadvisor.com/reviews/86/e4/86e43d4e290873a65407792e54b8a78a.jpg)Manually feeding one paper|Pick and feed rollers![fig 1. pick and feed rollers](https://origin2images-rainbowresource.netdna-ssl.com/products/004684.jpg)|![](https://www.kmtwaterjet.com/Slitting-Table.jpg)Conveyor belt |![](https://www.blogdot.tv/wp-content/uploads/2018/06/an-automated-paper-cutter.png)Motor driven roller mechanism|
2.``Sensing``|![](https://egbc-images.s3-eu-west-1.amazonaws.com/content/w620/279318.jpg)UV sensor|![](https://www.researchgate.net/profile/Predrag_Jankovic/publication/270464309/figure/fig1/AS:393405441036289@1470806574646/Abrasive-water-jet-cutting-head.png)High pressure sensor|![](https://d3b8hk1o42ev08.cloudfront.net/wp-content/uploads/2018/07/ir-sensor.jpg)IR sensor|![](https://5.imimg.com/data5/BA/OB/MY-2512599/inductive-proximity-sensor-ac-type-500x500.jpg)Proximity sensor|
3.``Cutting``|![](https://images-na.ssl-images-amazon.com/images/I/71t7UGkz2IL._SL1500_.jpg)Pair of Scissors|![](https://thumbs.dreamstime.com/z/office-paper-cutter-knife-blades-isolated-white-60588467.jpg)Blades|![](https://sc01.alicdn.com/kf/HTB1gjynHXXXXXanXVXXq6xXFXXXU/222546708/HTB1gjynHXXXXXanXVXXq6xXFXXXU.jpg_.webp)Lasers|![](https://www.vichor.com/waterjet-cutting-machines/wp-content/uploads/sites/3/2014/10/Paper-Cutting-141028.jpg)Water jet cutting head
4.`Interacting`|![](http://www.nskelectronics.com/imagebrowser/p161_0_5.png)Voice Interaction|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTfGVDDprZSqaKtPqnvSnzU8K8ix3TRK0ARt50La5h3vypuP4UenA)Touch Panel|![](https://www.rhydolabz.com/images/29/DIS2905.jpg)OLED display|![](https://i5.walmartimages.com/asr/211691d6-e224-437e-8a73-5f901316027d_1.2e06255fd914e22a6b1806b582e5102f.jpeg?odnHeight=450&odnWidth=450&odnBg=FFFFFF)Buttons and switches|




## Design 1
![design1](https://user-images.githubusercontent.com/46929651/52737733-10fbb300-2ff3-11e9-9664-a6feb2b61948.JPG)

## Design 2
![design2](https://user-images.githubusercontent.com/46929651/52738293-58cf0a00-2ff4-11e9-9b2b-2a48dbfc4667.JPG)

## Design 3
![design3](https://user-images.githubusercontent.com/46929651/52738410-9d5aa580-2ff4-11e9-8bbc-02893f75c8d6.JPG)

## Design 4

![design 4](https://user-images.githubusercontent.com/46929651/52742006-ca12bb00-2ffc-11e9-8d04-e1a6ed500099.JPG)




