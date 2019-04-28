## BUILDING PHASE
### Subsystem Name : H-Bot[H shaped robot] Mechanism
               
## Fabrication Plan
Wooden stand is made on two sides of base. Slider of wood is made. Workpiece is made to which stepper motor is fixed. To the wooden stand aluminium channels are made in such a way that wheels of slider can move Y direction. Workpiece is placed on slider can move in X direction. Two Nema 17 stepper motors are used. Along the four edges of stand axles of pulley are fixed. At the two adjacent edges, driving pulleys are attached to two Nema 17 stepper motors . Slider is placed parallel to the roller and it has aluminium channel. Workpiece is perpendicular to slider whose wheels move on the channels of slider.There are four more pulleys at four edges of slider. Single Endless Pulley belt is connected to all the axles in a pulley system.At the bottom of the workpiece blade is fixed to stepper motor.

## Interaction aspect details
This mechanism involves two linear motions(Along X and Y directions). Linear motion of Workpiece is controlled by two driving pulleys.When both driving pulleys rotates in opposite directions at same velocity, workpiece moves in X direction.
When driving pulleys rotate in same direction at same velocity, workpiece moves in Y direction.
When one driving pulley is rotated then workpiece moves in diagonal path. As the workpiece moves the blade attached move in respective direction and cut the paper.

## Program

void setup()

 {

  Serial.begin(9600);

  pinMode(5,OUTPUT); //stepPin

  pinMode(4,OUTPUT);//dirPin

  pinMode(3,OUTPUT); //stepPin

  pinMode(2,OUTPUT);//dirPin

}

void loop() 

{

    char data;

    digitalWrite(4,LOW);


    digitalWrite(2,HIGH);

    for(int x = 0; x < 1200; x++)//Y direction

  {

    digitalWrite(5,HIGH); 

    delayMicroseconds(577); 

    digitalWrite(5,LOW); 

    delayMicroseconds(577); 

    digitalWrite(3,HIGH); 

    delayMicroseconds(577); 

    digitalWrite(3,LOW); 

    delayMicroseconds(577);   

    }
    delay(3000);

    digitalWrite(4,HIGH);

    digitalWrite(2,HIGH);//X direction;Workpiece 

    for(int x = 0; x < 1200; x++)

    {

     digitalWrite(3,HIGH); 

     delayMicroseconds(230); 

     digitalWrite(3,LOW); 

     delayMicroseconds(230);
 
    digitalWrite(5,HIGH); 

    delayMicroseconds(230); 

    digitalWrite(5,LOW); 

    delayMicroseconds(230); 

    }

    delay(3000);

    if(data=='T')

    {


    digitalWrite(2,LOW);

     for(int x = 0; x < 1200; x++)//one motor in opposite direction;diagonal

  {

    digitalWrite(3,LOW);

    delayMicroseconds(577); 

    digitalWrite(3,HIGH); 

    delayMicroseconds(577);   

    }

    }
    delay(3000);

    if(data=='R')

    {

      digitalWrite(4,HIGH);

      digitalWrite(2,LOW);

     for(int x = 0; x < 1200; x++)// Y direction

  {

    digitalWrite(5,HIGH); // x slider

    delayMicroseconds(577); 

    digitalWrite(5,LOW); 

    delayMicroseconds(577); 

    digitalWrite(3,HIGH); // y slider

    delayMicroseconds(577); 

    digitalWrite(3,LOW); 

    delayMicroseconds(577);   

    }

    delay(2000);

    digitalWrite(2,HIGH);//X direction

    for(int x = 0; x < 1200; x++)

    {

     digitalWrite(3,HIGH); 

     delayMicroseconds(577); 

     digitalWrite(3,LOW); 

     delayMicroseconds(577); 

    }

    delay(3000);

    }

    digitalWrite(4,HIGH);

    digitalWrite(2,LOW);

     for(int x = 0; x < 1200; x++)// x slider and y slider in reverse direction

  {

    digitalWrite(5,HIGH); // x slider

    delayMicroseconds(577); 

    digitalWrite(5,LOW); 

    delayMicroseconds(577); 

    digitalWrite(3,HIGH); // y slider

    delayMicroseconds(577); 

    digitalWrite(3,LOW); 

    delayMicroseconds(577);   

    }

}

## Built Subsystem photo

![image](https://user-images.githubusercontent.com/46986395/56867429-fd2cdf80-6999-11e9-89f9-c1f5f9c135de.png)   

![image](https://user-images.githubusercontent.com/46986395/56867594-b63fe980-699b-11e9-8764-c867ccc47dff.png)


H-bot Mechanism