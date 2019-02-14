# Problem Definition:
Design a paper cutting machine which is safe to use(i.e shockproof and must not have any sharp edges exposed).It should automatically intake the paper,also accept,display the measurements(in cm) of only square and rectangle, and cuts only one paper at a time.An interactive system should be made such that it cuts desired patterns only on A4(210 x 297 mm) size paper.The machine should be portable and the cost should not exceed Rs.4000 and the machine should run atleast for 3 hours.


## List of Functions 
1. Feeding of paper
1. Interacting
1. Cutting
1. Dispensing

# Black Box Model

![blk](https://user-images.githubusercontent.com/46929651/52657383-8ea1bf00-2f1e-11e9-9e08-d25ff4195212.JPG)

                 

## Table.1 User Interaction-System Behavior 



****1.Intake of paper****

|steps|User actions|System actions|
|-----|------------|--------------|
|1|placing the paper|-------------|
|2|-----------------|Sensing of paper|
|3|-----------------|Feeding of paper|

****2.Interacting****


|Steps|User actions|System actions|
|-----|------------|--------------|
|1|--|Ask for pattern and dimensions|
|2|Enter the pattern and dimensions|
|3|--|Accept the input|-|
|4|--|Display the dimensions and pattern|


****3.Cutting****

|Steps|User actions|System actions|
|-----|------------|--------------|
|1|--|Cuts the paper according to the dimensions given by user|

4.Dispensing

|Steps|User action|System actions|
|-----|-----------|--------------|
|1|--|Dispense the processed paper|



## Funtion Tree


![new](https://user-images.githubusercontent.com/46929651/52761913-580d9680-303b-11e9-985c-91af9fcb18a4.JPG)





# Glass Box representation 

![new2](https://user-images.githubusercontent.com/46929651/52762063-f568ca80-303b-11e9-8222-3dbfa1f7509d.JPG)





       Table Morphological Chart
Function|Mean1|Mean2|Mean3|Mean4
-|-|-|-|-
1.`Intaking`|![](https://cdn.bestadvisor.com/reviews/86/e4/86e43d4e290873a65407792e54b8a78a.jpg)Manually feeding one paper|Pick and feed rollers![fig 1. pick and feed rollers](https://origin2images-rainbowresource.netdna-ssl.com/products/004684.jpg)|![](https://www.kmtwaterjet.com/Slitting-Table.jpg)Conveyor belt |![](https://www.blogdot.tv/wp-content/uploads/2018/06/an-automated-paper-cutter.png)Motor driven roller mechanism|
2.``Sensing``|![](https://egbc-images.s3-eu-west-1.amazonaws.com/content/w620/279318.jpg)UV sensor|![](https://www.researchgate.net/profile/Predrag_Jankovic/publication/270464309/figure/fig1/AS:393405441036289@1470806574646/Abrasive-water-jet-cutting-head.png)High pressure sensor|![](https://d3b8hk1o42ev08.cloudfront.net/wp-content/uploads/2018/07/ir-sensor.jpg)IR sensor|![](https://5.imimg.com/data5/BA/OB/MY-2512599/inductive-proximity-sensor-ac-type-500x500.jpg)Proximity sensor|
3.``Cutting``|![](http://upnewsy.com/includes/content/this-guy-uses-a-hydraulic-press-to-fold-a-piece-of-paper-7-0.jpg)hydraulic press |![](https://thumbs.dreamstime.com/z/office-paper-cutter-knife-blades-isolated-white-60588467.jpg)Blades|![](https://sc01.alicdn.com/kf/HTB1gjynHXXXXXanXVXXq6xXFXXXU/222546708/HTB1gjynHXXXXXanXVXXq6xXFXXXU.jpg_.webp)Lasers|![](https://www.vichor.com/waterjet-cutting-machines/wp-content/uploads/sites/3/2014/10/Paper-Cutting-141028.jpg)Water jet cutting head
4.`Interacting`|![](http://www.nskelectronics.com/imagebrowser/p161_0_5.png)Voice Interaction|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTfGVDDprZSqaKtPqnvSnzU8K8ix3TRK0ARt50La5h3vypuP4UenA)Touch Panel|![](https://www.rhydolabz.com/images/29/DIS2905.jpg)OLED display|![](https://i5.walmartimages.com/asr/211691d6-e224-437e-8a73-5f901316027d_1.2e06255fd914e22a6b1806b582e5102f.jpeg?odnHeight=450&odnWidth=450&odnBg=FFFFFF)Buttons and switches|




## Design 1
![design1](https://user-images.githubusercontent.com/46929651/52737733-10fbb300-2ff3-11e9-9664-a6feb2b61948.JPG)
                                    

## Design 2
![design2](https://user-images.githubusercontent.com/46929651/52738293-58cf0a00-2ff4-11e9-9b2b-2a48dbfc4667.JPG)

## Design 3
![design3](https://user-images.githubusercontent.com/46929651/52738410-9d5aa580-2ff4-11e9-8bbc-02893f75c8d6.JPG)

## Design 4

![design 4](https://user-images.githubusercontent.com/46929651/52742006-ca12bb00-2ffc-11e9-8d04-e1a6ed500099.JPG)




