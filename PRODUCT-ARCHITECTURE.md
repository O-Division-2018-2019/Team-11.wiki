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
|Total||-6|-4|||16|


## Assign weightage for the stated objective

### Justifications

|Design Idea No.|Objective|Score given|Justification|
|---------------|---------|-----------|-------------|
|1|Quality of work| ||||
| |Time maintainance||||
| |Quality||||
| |Compact||||
| |Portable||||
|2|Quality of Work||||
| |Time maintainance||||
| |Quality||||
| |Compact||||
| |Portable||||
|3|Quality of work||||
| |Time maintainance||||
| |Quality||||
| |Compact||||
| |Portable||||
|4|Quality of work||||
| |Time maintainance||||
| |Quality||||
| |Compact||||
| |Portable||||

## Identified list of sub systems
|sl.no| Sub system |
|-----|------------|
|1|Coin Operation|
|2|Shoe polishing|
|3|Notification|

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
