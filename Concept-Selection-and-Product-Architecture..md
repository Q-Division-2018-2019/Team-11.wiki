### Weights assigned to prioritized objectives 
|Sl.no|Objective|weightage|
|-----|---------|---------|
|1|portable|5| 
|2|compact|9|
|3|attractive|6|
|4|automatic|7|
|5|user friendly|8|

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
![selected concept](https://user-images.githubusercontent.com/46948794/52916660-5f1cf900-3308-11e9-8659-1163953f4b64.jpg)

### Identified list of subsystems.

***
1. Storing unit.
1. Resistance identification unit.
1. Separating unit
1. Display and indication Unit.


***

### Functional tree Vs Component hierarchy
![hierarchy](https://user-images.githubusercontent.com/46948794/52924489-0f175400-3353-11e9-90b4-1326cc707893.jpg)

***

### System interaction details table.

**Storing unit** 

| |Resistance identification unit|Separating unit|Display and indication|
|-|------------------------------|---------------|----------------------|
|Energy interaction|0|0|0|
|Data interaction|0|0|0|
|Material interaction|1|0|0|
|Spatial interaction|1|0|0|

**Resistance identification unit**

| |Storing unit|Separating unit|Display and indication|
|-|----------------------|---------------|------------|
|Energy interaction|0|0|0|
|Data interaction|0|1|0|
|Material interaction|1|0|0|
|Spatial interaction|1|0|0|

**Separating unit**

| |Storing unit|Resistance identification unit|Display and indication|
|-|------------------------------|---------------|----------------------|
|Energy interaction|0|0|0|
|Data interaction|0|0|1|
|Material interaction|1|0|0|
|Spatial interaction|0|0|0|

**Display and indication**

| |Storing unit|Resistance identification unit|Separating unit|
|-|------------------------------|---------------|----------------------|
|Energy interaction|0|0|0|
|Data interaction|0|0|0|
|Material interaction|0|0|0|
|Spatial interaction|0|0|0|

***
