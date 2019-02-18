# Problem Definition:
Design a paper cutting machine which is safe to use(i.e shockproof and must not have any sharp edges exposed).It should automatically intake the paper,also accept,display the measurements(in cm), and cuts only one paper at a time.An interactive system should be made such that it cuts desired patterns[square and rectangle] only on A4(210 x 297 mm) size paper.The machine should be portable and the cost should not exceed Rs.4000 and the machine should run atleast for 3 hours.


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
Function|Mean1|Mean2|Mean3|Mean4|
|-|-|-|-|-|
1.`Feeding`|![](https://www.kmtwaterjet.com/Slitting-Table.jpg)Conveyor belt |![](https://www.blogdot.tv/wp-content/uploads/2018/06/an-automated-paper-cutter.png)Motor driven roller mechanism|Manual placing|-|
2.``Sensing``|![](https://egbc-images.s3-eu-west-1.amazonaws.com/content/w620/279318.jpg)UV sensor|![](https://www.researchgate.net/profile/Predrag_Jankovic/publication/270464309/figure/fig1/AS:393405441036289@1470806574646/Abrasive-water-jet-cutting-head.png)High pressure sensor|![](https://d3b8hk1o42ev08.cloudfront.net/wp-content/uploads/2018/07/ir-sensor.jpg)IR sensor|![](https://5.imimg.com/data5/BA/OB/MY-2512599/inductive-proximity-sensor-ac-type-500x500.jpg)Proximity sensor|
3.``Cutting``|![](https://sc01.alicdn.com/kf/HTB13FNiGXXXXXahaXXXq6xXFXXX1/221388655/HTB13FNiGXXXXXahaXXXq6xXFXXX1.jpg)Air pressure cutter|![](https://thumbs.dreamstime.com/z/office-paper-cutter-knife-blades-isolated-white-60588467.jpg)Blades|![](https://images-na.ssl-images-amazon.com/images/I/41TNROab8TL._SX342_.jpg)Lasers|![](https://www.machine-solution.com/Shared/images/guillotinepapercuttersbanner.jpg)Gullitone paper cutting mechanisum.|
4.`Interacting`|![](http://www.nskelectronics.com/imagebrowser/p161_0_5.png)Voice Interaction|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTfGVDDprZSqaKtPqnvSnzU8K8ix3TRK0ARt50La5h3vypuP4UenA)Touch Panel|![](https://www.rhydolabz.com/images/29/DIS2905.jpg)OLED display|![](https://i5.walmartimages.com/asr/211691d6-e224-437e-8a73-5f901316027d_1.2e06255fd914e22a6b1806b582e5102f.jpeg?odnHeight=450&odnWidth=450&odnBg=FFFFFF)Buttons and switches|




## Design Idea 1

![image](https://user-images.githubusercontent.com/46986395/52911282-7b605d80-3256-11e9-83f6-1b10af0e8f89.png)
                                    

## Design Idea 2
![design2](https://user-images.githubusercontent.com/46929651/52738293-58cf0a00-2ff4-11e9-9b2b-2a48dbfc4667.JPG)

## Design Idea 3
![design3](https://user-images.githubusercontent.com/46929651/52738410-9d5aa580-2ff4-11e9-8bbc-02893f75c8d6.JPG)

## Design Idea 4

![design 4](https://user-images.githubusercontent.com/46929651/52742006-ca12bb00-2ffc-11e9-8d04-e1a6ed500099.JPG)




