# Sprint 2: Polishing 

## Building Phase
  Building phase of sprint2 involves the polishing of the shoe in all the sides.Polishing is performed by 3 dc motors and one servo motor.A shoe is placed in between 3 dc motors which are connected to rods with brushes and a servo motor with another brush is placed at the top.

## Fabrication Plan 
  The dc motors are arranged in such a manner that the (rod+brush)arrangement will clean all the sides of the  shoe and servo is attached to the brush at the top and is programmed. All the circuit components are placed at the bottom of entire setup with the help of two-way tape  and insulating tape.

## Program

#include<Servo.h>

Servo s1;

void setup()

{

 pinMode(6,OUTPUT);

 pinMode(7,OUTPUT);

 pinMode(8,OUTPUT);

 pinMode(9,OUTPUT);

 pinMode(10,OUTPUT);

 pinMode(11,OUTPUT);

 s1.attach(13);

   Serial.begin(9600);

}


void loop() 

{


  digitalWrite(6,HIGH);

  digitalWrite(7,LOW);

  digitalWrite(8,HIGH);

  digitalWrite(9,LOW);

  digitalWrite(10,HIGH);

  digitalWrite(11,LOW);

  delay(500);


  digitalWrite(7,HIGH);

  digitalWrite(6,LOW);

  digitalWrite(9,HIGH);

  digitalWrite(8,LOW);

  digitalWrite(11,HIGH);

  digitalWrite(10,LOW);

  delay(500);
  
  s1.write(0);

  delay(30);

  s1.write(70);

   delay(30);

  s1.write(0);

   delay(30);

  s1.write(70);

   delay(30);

  s1.write(0);

   delay(30);

  s1.write(70);

  delay(100);

}

## Interaction Aspect Details
As explained in the sprint 1,there is data interaction between the ultrasonic sensor and the polishing process(motion of 3 dc motors and one servo motor)

## Functionality Test Report
After the shoe is sensed by the ultrasonic sensor ,the motion of dc motors begins along with the servo motor.
It was submitted on 4 April 2019.