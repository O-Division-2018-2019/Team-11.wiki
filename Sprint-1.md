# Sprint 1:Sensing the shoe.

## Building Phase

Building phase of sprint 1 involves the sensing of the shoe. Sensing of shoe is done by ultrasonic sensor HC-SR04. This is placed at a certain distance and when the shoe is placed, the sensor detects the shoe and starts the polishing process i.e., Sprint 2.

## Fabrication Plan 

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

## Functionality Test Report




