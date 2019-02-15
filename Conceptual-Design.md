# Problem definition:

Design a resistor sorting machine which is portable, compact, attractive and automatic which can be easily carried from one place to another. It must be able to place in a minimum suitable dimension of space.
              The device must weigh less than 5 kg, must cost less than Rs.5000. The device must be attractive and must be covered with at least 3 colours. It should display the value of resistance of the different resistors. It should sort at least 10 resisters in one minute and it should sort at least 40 resisters at a time. The device must sort the resistors on their value of resistance. It should display the value of resistance of the resistor. It should indicate the process completion. It must be user friendly and eco-friendly. It should run on current supply.

## Black box:
![Black box](https://user-images.githubusercontent.com/46898482/52653626-51d1ca00-2f16-11e9-9f2c-0bab0ecd2e2d.png)

***


### List the functions of the system :
|Sl.no|Functions|
|---|-------------------------------------|
|1.|Storing of Resistor.
|2.|Sorting.
|3.|Displaying the values of resistance.
|4.|Counting number of each different resistors.
|5.|Indicating process completion.
|6.|Switching off automatically when machine is not in use for 10 minutes. 

***

### User Interaction-system behaviour:
![system user interaction](https://user-images.githubusercontent.com/46921060/52658641-9747c480-2f21-11e9-96dd-d27387077401.png)

***

### Use cases identified:

* Switching (on/off).
* Read resistance of resistor.
* Sort resistors.


|Steps| User actions| System actions|
|-----|-------------|---------------|
|**1.**|**Switching(on/off)**
|A.| Turn On| |
|B.||Supply power to all electronic components.|
|C.| Turn Off||
|D.|| Cuts power supply from all the electronic components.|
|**2.**|**Read resistance of resistor**
|A.|| Identify the value of resistance of resistor.|
|**3.**|**Sort resistors**
|A.|| Sort resistors on their value of resistance.|
|B.| Unload the containers containing different resistors.||


***
|Sl.No| Input| Output|
|-----|------|-------|
|1.|Resistors| Sorted resistors|
|2.|AC Power supply| Number of resistors in different containers| 
|3.||Value of resistance of different resistors|

***


## **Functional Tree:**
![Functional tree](https://user-images.githubusercontent.com/46898482/52653612-4e3e4300-2f16-11e9-8c06-547c5242264e.png)

***
## **Glass box:**
![Glass box](https://user-images.githubusercontent.com/46898482/52653630-55fde780-2f16-11e9-8596-1000f33ec1d4.png)

***
## Morphological Chart:
|Sl.no|Function	|Mean 1|	Mean 2	|Mean 3	|Mean 4 |
|-----|---------|------|--------|-------|-------|
| 1.| Storage (Before sorting)	|Manual input of resistors.	|Stored in a vibrating box.	|Tray which holds resistors.|Conveyor belt.
|2.|Reading the values of resistor	|Colour sensors.|	Arduino breadboard setup.|	Current sensors	|Using Ohm meter.
|3.|Sorting   resistors.|Oscillating model  at particular degree.|	Pick and place.	| Drop down(Rotation)	| Rotating arm.
|4.|Indication of process completion.|LED|Buzzer	|Displays|Bluetooth notification.
|5.| Storage. (After sorting)|Plastic Cups placed in order.|Containers on Wheel.|On different labelled sheet.|Box with compartments.

## CONCEPTS:
![concept.1](https://user-images.githubusercontent.com/46948794/52681115-c5002e00-2f60-11e9-9743-861e147bbe96.jpg)
                            
                                          "concept.1"
![concept 2](https://user-images.githubusercontent.com/46898482/52861309-17f00600-3158-11e9-96e3-1752864bbf84.jpg)

                                          "concept.2"

![concept 3](https://user-images.githubusercontent.com/46898482/52861266-f8f17400-3157-11e9-95bd-09b9c153ddfb.jpg)

                                          "concept.3"

![cocept 4](https://user-images.githubusercontent.com/46898482/52861211-ca739900-3157-11e9-9d82-5e5bdc978b37.jpg)

                                          "concept.4"
***
