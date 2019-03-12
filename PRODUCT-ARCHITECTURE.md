## Below are the identified and prioritised Objective
1.Quality of work

2.Time maintainance

3.Compact

4.Portable

5.Durable


## Assign weightage for the stated objective

|Objectives|Weightage|
|----------|---------|
|Quality of work|9|
|Time maintainance|8|
|Compact|6|
|Portable|5|
|Durable|3|

## PUGH Chart

|Objectives|Weightage|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4|
|----------|---------|-------------|-------------|-------------|-------------|
|Quality of work|9|+|-|Datum|++|
|Time Maintainance|8|-|++|Datum|+|
|Compact|6|0|-|Datum|-|
|Portable|5|--|0|Datum|--|
|Durable|3|+|--|Datum|++|
|+ Score||12|16||32|
|- Score||18|20||16|
|Total||-6|-4||16|


## Assign weightage for the stated objective

### Justifications

|Design Idea No.|Objective|Score given|Justification|
|---------------|---------|-----------|-------------|
|1|Quality of work|+|Liquid polish is used which sprays on the shoe and makes the shoe shine more|
| |Time maintainance|-|As it polishes only three sides and not the backside of the shoe, it will take some more time to polish the backside of the shoe|
| |Compact|0|The dimensions of the machine is similar to that of the datum|
| |Portable|--|It is not portable due to the weight of the machine|
| |Durable|+|Due to the use of long bristled big brushes and handle to hold the brushes|
|2|Quality of Work|-|Use of gears in the machine makes the quality of the work less|
| |Time maintainance|++|Brushes are long bristled and also rotating of the brushes faster reduces the time for polishing|
| |Compact|-|The machine is not compact due to |
| |Portable|0|The dimensions and weight of the machine are similar to the datum|
| |Durable|--|The gears in the gear train may not sustain for longer time when it starts to rotate|
|3|Quality of work|Datum||
| |Time maintainance|Datum||
| |Compact|Datum||
| |Portable|Datum||
| |Durable|Datum||
|4|Quality of work|++|The machine polishes all sides of the shoe in the machine and it also has sensors to sense the shoe in the machine|
| |Time maintainance|+|The use of high rpm actuator and also use of rack and pinion gear, the polishing of the shoe become faster|
| |Compact|-|The machine is not compact as it requires a strong, large basement to place all the components in the correct position|
| |Portable|--|The machine's dimensions are bit large and also due the weight of the big basement the machine is not portable|
| |Durable|++|Use of strong basement and long brushes makes it more durable|

## Identified list of sub systems
|Sl.no| Sub system |
|-----|------------|
|1|Coin Operation|
|2|Shoe polishing|
|3|Notification|


![shrusti](https://user-images.githubusercontent.com/47131073/53893240-cef2e980-4053-11e9-916d-a7c3dde0dcff.jpg)


### Interaction of Sub System 1:
|         |Sub System 2|Sub System 3|
|---------|------------|------------|
|Energy Interaction|NO|NO|
|Data Interaction|YES|NO|
|Material Interaction|NO|NO|
|Spatial Interaction|YES|NO|

Explanation:
There is data and spacial interaction from sub system 1 to sub system 2 as the data is sent from the coin sensor to start the polishing process, coin operation and polishing are connected spatially through cables and actuators.

There is no interaction from sub system 1 to sub system 3.   


### Interaction of Sub System 2:
|         |Sub System 1|Sub System 3|
|---------|------------|------------|
|Energy Interaction|NO|NO|
|Data Interaction|NO|YES|
|Material Interaction|NO|NO|
|Spatial Interaction|YES|NO|

Explanation:

There is only spatial interaction from sub system 2 to sub system 1 as they connected through cables and actuators and no other interactions possible.

There is data interaction from sub system 2 to sub system 3 as actuator stops working which indicates the end of polishing, the LED bulb glows.

### Interaction of Sub System 3:
|         |Sub System 1|Sub System 2|
|---------|------------|------------|
|Energy Interaction|NO|NO|
|Data Interaction|NO|NO|
|Material Interaction|NO|NO|
|Spatial Interaction|NO|NO|

Explanation:

There is no kind of interaction from sub system 3 to sub system 1 and sub system 3 to sub system 2.

Bill of materials

|sl.no|Part name|Material with which the part is made up of|description about the part|quantity required|Fabrication|
|-----|---------|------------------------------------------|--------------------------|-----------------------------|
|1|Coin|Alloy of cu and Fe|Rs.5 of specified 
