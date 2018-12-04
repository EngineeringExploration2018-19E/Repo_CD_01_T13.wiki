
/*
 Stepper Motor Control - one revolution

 This program drives a unipolar or bipolar stepper motor.
 The motor is attached to digital pins 8 - 11 of the Arduino.

 The motor should revolve one revolution in one direction, then
 one revolution in the other direction.


 Created 11 Mar. 2007
 Modified 30 Nov. 2009
 by Tom Igoe

 */

#include <Stepper.h>


#include <Servo.h>


const int penServoPin = 13;



const int stepsPerRevolution = 200;  // change this to fit the number of steps per revolution
// for your motor



// initialize the stepper library on pins 8 through 11:


Servo penServo;


Stepper myStepper(stepsPerRevolution, 8, 9, 10, 11);


Stepper mystepper(stepsPerRevolution, 2, 3, 4, 5);


const int penUp = 40;


const int penDown = 40;


void setup() {


   penServo.attach(13);


  // set the speed at 60 rpm:


  myStepper.setSpeed(60);


  // initialize the serial port:


  Serial.begin(9600);


  // set the speed at 60 rpm:


  mystepper.setSpeed(50);


  // initialize the serial port:


  Serial.begin(9600);


}


void loop() {


  // step one revolution  in one direction:


 Serial.println("clockwise");


 myStepper.step(stepsPerRevolution);


 delay(1000);


   //penServo.write(penUp);


 
 //Serial.println("clockwise");


 mystepper.step(stepsPerRevolution);


 delay(700);


 //penServo.write(penDown);



  // step one revolution in the other direction:


  //Serial.println("counterclockwise");


   //mystepper.step(-stepsPerRevolution);



  //delay(700);


   // step one revolution in the other direction:


  Serial.println("counterclockwise");


  myStepper.step(-stepsPerRevolution);


  delay(50);


  // step one revolution  in one direction:


}