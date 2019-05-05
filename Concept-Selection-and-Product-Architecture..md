### Weights assigned to prioritized objectives 
|Sl.no|Objective|weightage|
|-----|---------|---------|
|1|compact|9|
|2|user friendly|8|
|3|automatic|7|
|4|attractive|6|
|5|portable|5| 

### PUGH Chart

|objectives|weightage|Design 1|Design 2|Design 3|Design 4|
|----------|---------|--------|--------|--------|--------|
|portable|5|+|Datum|-|-|
|compact|9|0|Datum|+|++|
|attractive|6|-|Datum|-|0|
|automatic|7|0|Datum|0|0|
|User friendly|8|++|Datum|+|+|
|+score||21|0|17|26|
|-score||-6|0|-11|-5|
|Total||15|0|6|21|

### Justification of PUGH chart

|Design no|objective|Score given|Justification|
|---------|---------|-----------|-------------|
|1|portable|5|More number of actuators which are heavy and are not used and the hole system can be taken on a board.|
||compact|0|The compact ability rank can be same as for design 2 as both are made up of similar components. |
||attractive|-6|It is less attractive as the system has normal vibrating box mechanism.|
||automatic|0|This is as automatic as design 2 as both runs automatic throughout the process.|
||User friendly|16|This is more user friendly as it can store more unsorted resistors then design 2.|
|2|portable|Datum||	
||compact|Datum||	
||attractive|Datum||	
||automatic|Datum||	
||User friendly|Datum||	
|3|portable|-5|As the system has conveyor with stands ,it is less portable.|
||compact|9|The components of the systems are compactly arranged.|
||attractive|-6|The system is less attractive as compared to design 2.|
||automatic|0|This system ranks same as design 2 in showing automatic nature as both system don’t require any manual effort throughout the process.|
||User friendly|8|This is more user friendly then design 2 as conveyor mechanism is easy to work and to know about it.| 
|4|portable|-5|This system is less portable as compared to design 2 .As this system contains more number of heavy actuators in it.|
||compact|18|This system is more compact as it’s components are tightly arranged.|
||attractive|0|Both the spring mechanism in design 2 and roller separator in design 4 are unique and ranks same in attractive nature.| 
||automatic|0|This system is as automatic as design 2 as both runs automatically throughout the process.|
||User friendly|8|This is more user friendly as this can sort more resistors at a time due to its heavy capacity storing unsorted resistors.|

***

***

### Selected design

![selected design](https://user-images.githubusercontent.com/46898482/52861211-ca739900-3157-11e9-9d82-5e5bdc978b37.jpg)

***

***

### Clustering of sub-functions and functions in to sub system in glass box/function tree

![clustering of subfunctions](https://user-images.githubusercontent.com/46898482/57191827-5d49f580-6f47-11e9-8002-5858dea8e273.png)

### Identified list of subsystems.

***
1. Storing unit.
1. Resistance identification unit.
1. Separating unit
1. Display and indication Unit.


***

### Functional tree Vs Component hierarchy
![fn tree vs component hierarchy](https://user-images.githubusercontent.com/46898482/57191545-a8163e00-6f44-11e9-9497-1e20f51d9e79.png)
***
***


### System interaction details table.

**Storing unit** 

| |Resistance identification unit|Separating unit|Display and indication|
|-|------------------------------|---------------|----------------------|
|Energy interaction|0|0|0|
|Data interaction|0|0|0|
|Material interaction|1|0|0|
|Spatial interaction|1|0|0|

Resistance identification unit-->(material)The resistor is moved from storing box to holding conducting strips.

Resistance identification unit-->(spatial)The resistor is placed exactly on the conducting strips from storing box.



***

**Resistance identification unit**

| |Storing unit|Separating unit|Display and indication|
|-|----------------------|---------------|------------|
|Energy interaction|0|0|0|
|Data interaction|0|1|0|
|Material interaction|1|0|0|
|Spatial interaction|1|0|0|

Separating unit-->(Data)the value of resistance is transferred. 

Storing unit-->(Material)The resistor is moved from conducting strip holdings to cups.

Storing unit-->(spatial)moved resistor is made to fall exactly in cups which is controlled by motor.




***

**Separating unit**

| |Storing unit|Resistance identification unit|Display and indication|
|-|------------------------------|---------------|----------------------|
|Energy interaction|0|0|0|
|Data interaction|0|0|1|
|Material interaction|1|0|0|
|Spatial interaction|0|0|0|

Storing unit(material)-->resistor is transferred from conducting strips to storing box after sorting.  

Display and indication-->(Data)Current reading is transferred from conducting strips to display.  



***

**Display and indication**

| |Storing unit|Resistance identification unit|Separating unit|
|-|------------------------------|---------------|----------------------|
|Energy interaction|0|0|0|
|Data interaction|0|0|0|
|Material interaction|0|0|0|
|Spatial interaction|0|0|0|

***
