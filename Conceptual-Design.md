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




# Glass Box representation 

![g](https://user-images.githubusercontent.com/46929651/52658153-61561080-2f20-11e9-9a8f-5a63418a15d1.JPG)


       Table Morphological Chart
Function|Mean1|Mean2|Mean3|Mean4
-|-|-|-|-
