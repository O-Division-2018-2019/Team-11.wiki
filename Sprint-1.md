# Sprint 1:Sensing the shoe.

## Building Phase

Building phase of sprint 1 involves the sensing of the shoe. Sensing of shoe is done by ultrasonic sensor HC-SR04. This is placed at a certain distance and when the shoe is placed, the sensor detects the shoe and starts the polishing process i.e., Sprint 2.

## Fabrication Plan 

The ultrasonic sensor HC-SR04 is placed and programmed as below such that whenever an obstacle is detected, the polishing process starts. All other components are placed under the whole machine and attached to the base using the help two-way tape and insulating tape.

## Program

const int trigPin = 9;

const int echoPin = 10;

long duration;

int distance;

void setup()

{

pinMode(trigPin, OUTPUT); // Sets the trigPin as an Output

pinMode(echoPin, INPUT); // Sets the echoPin as an Input

Serial.begin(9600); // Starts the serial communication

}

void loop()

{

digitalWrite(trigPin, LOW);

delayMicroseconds(2);

digitalWrite(trigPin, HIGH);

delayMicroseconds(10);

digitalWrite(trigPin, LOW);

duration = pulseIn(echoPin, HIGH);

distance= duration*0.034/2;

Serial.print("Distance: ");

Serial.println(distance);

}

## Interaction Aspects Details

There is data interaction between the sensor and the polishing process, when the obstacle is detected by the ultrasonic sensor the polishing process starts.

## Functionality Test Report

When a shoe is placed, the ultrasonic sensor detects the shoe and the polishing process starts by the motion of the motor.
It was submitted on 4 April 2019.




