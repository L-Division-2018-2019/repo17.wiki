## BUILDING PHASE
### _**Subsystem Name**_ : Base and Roller Mechanism with ir sensor detection
## Fabrication Plan 
* IR sensor is used to detect the paper is placed before the roller. Roller with two rods are fixed at one end of the wooden base. Roller is clamped horizontally by wooden holders at the sides of base.  DC motor is attached to one rod of the roller helps in the intake of  the paper.
## Interaction aspect details
* There is interaction between IR sensor and DC motor. When the IR sensor detects the Paper, then DC motor starts which rotate one rod of the roller.
## Program

void setup()
 {

  Serial.begin(9600);

  pinMode(10,INPUT);  //IR sensor

  pinMode(11,OUTPUT);  //DC motor

  pinMode(12,OUTPUT);  //DC motor

}

void loop() 

{

if(digitalRead(10)==HIGH)

{
  digitalWrite(11,HIGH);

  digitalWrite(12,LOW);

}

else

{

  digitalWrite(11,HIGH);

  digitalWrite(12,HIGH);

}

    delay(1000);

}

## Built Subsystem
![image](https://user-images.githubusercontent.com/46986395/56867487-9cea6d80-699a-11e9-926e-60c6f05fb387.png)

Roller Mechanism

# TESTING PHASE

## Functionality test report

When IR sensor detects the paper then DC motor starts. One rod of the roller rotates in anticlockwise direction and paper is fed inside the roller and when paper completely moves IR sensor do not detect the paper DC motor stops.
