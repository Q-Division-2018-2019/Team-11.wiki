# Separating unit
### 3D model
![stand](https://user-images.githubusercontent.com/46898482/57205764-75b91f00-6fde-11e9-824d-2899d3b306ed.png)
### Fabrication Plan:
|      Two wires are taken on the arms and connected to current sensor circuit to check current through fallen resistor on them.One arm is connected to servo,after sensing the current arduino sends signal to move servo attached arm thus resistor fall down.|
***
### Interaction:
|    There is interaction between storage box and this system as resistors fall due to the roller rotation.
Also the conducting arms have interaction with resistors and arduino to rotate Storage unit servo motor. |
***

###  Bill of materials
|sl.no|Name of the consumable|Quantity|description|
|-----|----------------------|------------------|-----------|
|1|Foam sheet|10mm (5*20)|holds conducting strips|
|2|servo SG90|1|moves the conducting strips according to the requirement|
|3|current sensor(acs712)|1|sense the current flowing through resistors|
|4|L clamp(1 inch)|1|To hold stand on the base|
|5|acrylic sheet (10*1) 0.5mm| 2 pieces|conducting arms|
|6|M3(45mm) nut and bolts|2 pices|for support|
|7|M5(15mm) nut and bolts|4 pices|for support|
### Subsystem photo
![sprint 1](https://user-images.githubusercontent.com/46948794/57193699-ca678600-6f5b-11e9-97d9-328fb84eb419.jpg)

### Testing program

`#include<Servo.h>`
`Servo r1;`

`int pos=0;`

`void setup()`
`{`
  `// put your setup code here, to run once:`

`r1.attach(9);`

`r1.write(0);`
`}`


`void loop() `

`{`

  `// put your main code here, to run repeatedly:`

`for(pos=0;pos<=160;pos++)`

`{`

  `r1.write(pos);`

  `delay(10);`

`}`

`for(pos=160;pos>=0;pos--)`

`{`

  `r1.write(pos);`

  `delay(10);`

`}`

`}`
