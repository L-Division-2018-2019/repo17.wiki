
## Weights assigned to prioritized objectives 
Objectives|Weightage
-|-
Safety|10
Automatic|7
Portable|6
Fast|8
Cost|9
***

## Pugh chart
Objectives|Weightage|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4
-|-|-|-|-|-
Safety|10|-|D|-|0|
Automatic|7|0|D|+|--|
Portability|6|0|D|0|+|
Fast|8|+|D|+|-|
Cost|9|-|D|--|+|
+Score|40|8|D|15|15|
-Score|0|19|D|38|22||
Total|40|-11|D|-23|-7||

## The best concept selected is Design idea 2


## Justification of Pugh chart

### Design Idea 1

Sl no|Objective|Score Given|Justification|
-|-|-|-|
1|Safety|-10|It just works with help of DC motor and is shockproof, but there are sharp blades.
2|Automatic|0|It cuts paper when Dc motor is switched on, paper needs to be fed.
3|Portability|0|It is not easily portable.
4|Fast|8|It is bit slower compared to other design as shaft has to be first moved, then gears and later blades, which  cut the paper.
5|Cost|-9|It is expensive since it has parts like gears shafts and chain.


### Design Idea 2


Sl No|Objective|Score Given|Justification
-|-|-|-
1|Safety|D|It just works with help of DC motor and is shockproof, but there are sharp blades.
2|Automatic|D|It accepts the inputs from the user and cuts the paper according to the given inputs automatically.
3|Portability|D|It is portable.
4|Fast|D|It cuts the paper with good speed.
5|Cost|D|It is affordable since all parts are easily available with moderate cost.


### Design Idea 3


Sl no|Objective|Score Given|Justification
-|-|-|-
1|Safety|-10|Because of intense IR radiations which is not present in the datum.|
2|Automatic|7|As the whole system runs automatically with the help of technological and hardware system.|
3|Portability|0|It is same as that of the datum|. 
4|Fast|8|As it uses the IR radiations and does not involve any cutting mechanisum as such as blades|
5|Cost|-18|As the system involves the intense IR radiation and safety required is high when compared to that of datum|


### Design Idea 4


Sl no|Objective|Score Given|Justification
-|-|-|-
1|Safety|0|It uses sharp blade|
2|Automatic|-14|It cuts paper when Dc motor is switched on paper needs to be fed.|
3|Portability|6|It is portable|
4|Fast|-8|It is slow in process|
5|Cost|9|It is not so expensive as items are easily available|





## Clustering of subfunctions

### 1.Interaction
![flowchart1](https://user-images.githubusercontent.com/46929651/52914399-b1045580-32ed-11e9-9c49-1dad8cb185d1.JPG)


### 2.Cutting
![]([ ![image](https://user-images.githubusercontent.com/46986395/52969522-7fc76c00-3365-11e9-85c5-cfa080faa768.png) ](url))


### 3.Dispensing
![flowchart3](https://user-images.githubusercontent.com/46929651/52914402-b3ff4600-32ed-11e9-82b2-ce8c87109b61.JPG)

## Identified list of subsystems

1. Cutting
1. Interaction
1. Dispensing


## Interaction between subsystems

### Subsystem 1

|-|Subsystem 2|Subsystem 3|
|-|-----------|-----------|
|Energy Interaction|-|-|
|Data Interaction|yes|-|
|Material Interaction|-|-|
|Spatial Interaction|-|-|

### Subsystem 2

|-|Subsystem 1|Subsystem 3|
|-|-----------|-----------|
|Energy Interaction|-|-|
|Data Interaction|yes|yes|
|Material Interaction|-|-|
|Spatial Interaction|yes|-|

### Subsystem 3

|-|Subsystem 1|Subsystem 2|
|-|-----------|-----------|
|Energy Interaction|-|-|
|Data Interaction|-|yes|
|Material Interaction|yes|-|
|Spatial Interaction|yes|-|
