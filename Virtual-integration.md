### Image of assembly of entire system
![full system](https://user-images.githubusercontent.com/46948794/57193710-e703be00-6f5b-11e9-8e0b-d040908c5494.jpg)

### Final 3D model
![final](https://user-images.githubusercontent.com/46898482/57205767-7651b580-6fde-11e9-9d7e-de7008fff107.png)
### Flow chart of entire system
![full system flow chart](https://user-images.githubusercontent.com/46948794/57194569-0273c680-6f66-11e9-909a-a0ed2c9114c5.jpg)

### Circuit diagram of entire system
![full circuit diagram](https://user-images.githubusercontent.com/46898482/57192621-190f2300-6f50-11e9-8b60-5b19822f4962.png)

### Bill of materials of full system
|sl.no|Name of the consumable|Quantity|description|
|-----|----------------------|------------------|-----------|
|1|Foam sheet|10mm (5*20)|holds conducting strips|
|2|servo SG90|1|moves the conducting strips according to the requirement|
|3|current sensor(acs712)|1|sense the current flowing through resistors|
|4|L clamp(1 inch)|1|To hold stand on the base|
|5|acrylic sheet (10*1) 0.5mm| 2 pieces|conducting arms|
|6|M3(45mm) nut and bolts|2 pices|for support|
|7|M5(15mm) nut and bolts|4 pices|for support|
|8|servo MG995|1|revolves in 180 degree|
|9|pvc pipes(2.5 inch)|4 pieces(6.5 cm)|for storing resistors|
|10|Foam sheet|(10mm)12.5cm radius|base for storing unit|
|11|L clamp(0.5inch)|8|to attach cups to the base|
|12|M3(15mm) bolt|16|to attach cups to the base|
|13|M3(60mm) bolt|4|to attach servo to the base|
|14|M2(20mm) bolt|8|to attach servo cap to the base|
|15|stepper motor 28BYJ-48|1|for roller rotation|
|16|Foam sheet(10mm)|(27*17)|to make different components|
|17|M5(25mm) nut and bolts|12 pices|for support|
|18|L clamp(1 inch)|2|To hold stand on the base|
|19|L clamp(0.5 inch)|2|To  hold storage box on stand|
|20|nails|10 pieces|support|
|21|Bread Board|1 |for connections|
|22|Voltage Divider IC 7805|1|for supplying 5V to servo and current sensor |
|23|Male to Male Jumpers|15|connecting arduino and components|

### Final program
 
`#include<Servo.h>`

`Servo s1,s2;`

`int l,pos,sop;`

`float v,cur;`

`void setup() {`

`Serial.begin(9600);`

`s1.attach(5);`

`s2.attach(7);`

`pinMode(10,OUTPUT);`

`pinMode(11,OUTPUT);`

`pinMode(12,OUTPUT);`

`pinMode(13,OUTPUT);`

`s1.write(45);`

`s2.write(0);`

`}`

`void loop() {`

  `// put your main code here, to run repeatedly:`

`int i,j=0,k=0,m=0,n=0;`

`for(i=0;i<15;i++)`

`{`

`int l=analogRead(A0);`

`float v=l*(5.0/1023.0);`

`float cur=(v - 2.5)/0.185;`

`if(cur>-0.3)`

 `{`

 `k=1;`

 `}`

 `else if(cur>-0.64)`

 `{`

 `j++;`

 `}`

 `else if(cur<-0.74)`

 `{`

  `m++; `

 `}`

`}`

`if(j>6)`

`{`

  `cur=-0.7;`

`}`

`else if(m>3)`

`{`

  `cur=-1.5;`

`}`

`if(k==1)`

`{`

`digitalWrite(10,LOW);`

`digitalWrite(11,LOW);`

`digitalWrite(12,LOW);`

`digitalWrite(13,HIGH);`

`delay(5);`

`digitalWrite(10,LOW);`

`digitalWrite(11,LOW);`

`digitalWrite(12,HIGH);`

`digitalWrite(13,LOW);`

`delay(5);`

`digitalWrite(10,LOW);`

`digitalWrite(11,HIGH);`

`digitalWrite(12,LOW);`

`digitalWrite(13,LOW);`

`delay(5);`

`digitalWrite(10,HIGH);`

`digitalWrite(11,LOW);`

`digitalWrite(12,LOW);`

`digitalWrite(13,LOW);`

`delay(5);`

`}`

`else if(cur < -1.4)`

`{`

  `Serial.println("3 ohm");`

  `delay(1000);`

  `for(pos=1;pos<=76;pos++)`

  `{`

  `s2.write(pos);`

  `delay(10);`

  `}`

  `delay(2000);`

  `s1.write(0);`

  `delay(2000);`

  `for(pos=76;pos>=0;pos--)`

  `{`

  `s2.write(pos);`


  `delay(10);`

  `}`

  `delay(2000);`

  `s1.write(45);`

  `delay(2000);`

`}`

`else if(cur < -0.6)`

`{`
  `Serial.println("4.7 ohm");`

  `delay(1000);`

  `for(pos=1;pos<=161 ;pos++)`

  `{`

  `s2.write(pos);`

  `delay(10);`

  `}`

  `delay(2000);`

  `s1.write(0);`

  `delay(2000);`

  `for(pos=161;pos>=0;pos--)`

  `{`

  `s2.write(pos);`

  `delay(10);`

  `}`

  `delay(2000);`

  `s1.write(45);`

  `delay(2000);`

`}`

`}`