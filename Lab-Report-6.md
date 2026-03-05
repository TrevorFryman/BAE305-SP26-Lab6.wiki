# Laboratory Report 6 - Moving with Purpose: Sensing and Mobility
* Trevor Fryman
* Cole Crumbaker

Date Submitted: March 5th, 2026

# Introduction
This lab will introduce the concept of robots that can detect obstacles and respond to them. In this lab, we will learn how to use an ultrasonic sensor to measure distance, use a motor driver to control two seperate motors, and combine sensing and motion to create a collision avoidance robot. With the guidance code and our own generated script, we were able to accomplish this. 
## Task
* Become familiar with using an ultrasonic sensor.
* Understand the use of the Motor Driver.
* Program an algorithm to control two motors.
* Develop a program to prevent your robot from colliding with an object.
## Material
* SparkFun Inventor's Kit
>* RedBoard
>* Ultrasonic sensor (HC-SR04)
>* Two Motors
>* Motor Driver

# Methods

## Equipment
* A computer running Arduino IDE

## Part 1 - Learn to Listen
1. Connect the HC-SR04 as shown in Figure 1.
<img width="411" height="176" alt="image" src="https://github.com/user-attachments/assets/0ef69fe0-46f7-4109-b272-5fb68ba11c64" />

> Figure 1: Ultrasonic Sensor to the RedBoard

2. Connect the RedBoard to a computer running Arduino IDE.
3. Using the provided code, read the distance from the sensor using the __Serial Monitor__ feature on Arduino IDE
* Code and instructions: https://projecthub.arduino.cc/Isaac100/getting-started-with-the-hc-sr04-ultrasonic-sensor-7cabe1
* Understand that the values being sent from the RedBoard to the Computeris a form of serial communications.
4. Measure the distance the sensor is reading to test your algorithm.
a. What is the resolution of this sensing system?
b. How precise is it?
>* Move the object in front of the sensor by a millimeter at a time to test this.

## Part 2 - Move it
1. Move the HC-SR04 connections on the RedBoard to pins 7 and 6. 
2. Connect the RedBoard, the Motor Driver, and the Motors as shown in Figure 2.
>* Note that there is a switch in the figure. The switch will not be included in the circuit.
>* Also, the motors are pictured in the same location as the the ultrasonic sensor from part one. The motor driver and motors' location on the bread board is not important. But the wiring is. 
>* Make sure all the connections on the RedBoard are in the correct pins.
<img width="817" height="624" alt="image" src="https://github.com/user-attachments/assets/fbcd500c-edb0-4b0d-a6fc-2cea28de30f0" />

> Figure 2: Motor Driver and Motors circuit layout

3. Using the provided code to test the wiring of the motors to make sure they are connected correctly.
* Code: https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40/circuit-5b-remote-controlled-robot
4. Using the code from __step 3__, modify it so that commands can be sent from your computer to the RedBoard via the serial port.
* Move the motors at three different speeds (slow, medium, fast).
* **Question:** What is the minimum speed number for the motors to move forward?
5. Test the program you have modified. 
>* Your robot should be able to turn right, left, and go backwards at any speed.
6. Combine your sensor code with the motor control and modify it so that when the distance is less than 10cm, the motors stop.
>* Demonstrate your code to the instructor.


# Results


<img width="450" height="600" alt="image" src="https://github.com/user-attachments/assets/401841d2-e967-41a8-a3ad-d51ffe027fe4" />

Image 1: Built Circuit Corresponding with Figure 1


<img width="450" height="600" alt="image" src="https://github.com/user-attachments/assets/3144ce0b-bdfa-47e5-a5a0-ee7f1a49f76c" />

Image 2: Built Circuit Corresponding with Figure 2

## **Code 1** - Code for the ultrasonic sensor to display a distance. Code comes from the provided link in __Part 1__.
````cpp
const int trigPin = 11; // Pin that the trig is connected to
const int echoPin = 12; // Pin that the echo is connected to
float duration, distance; // Duration: Length of soundwave, Distance: How far object is

void setup() {
  pinMode(trigPin, OUTPUT); //set pin 11 as an output, computer to arduino
  pinMode(echoPin, INPUT);  //set pin 12 as an input. arduino to computer
  Serial.begin(9600); //begin serial communication with computer
}
void loop() { //print out distance from ultrasonic sensor
  digitalWrite(trigPin, LOW); //set pin 11 voltage to off
  delayMicroseconds(2); //wait to microseconds
  digitalWrite(trigPin, HIGH); //set pin 11 voltage to on
  delayMicroseconds(10); //wait 10 microseconds
  digitalWrite(trigPin, HIGH); //set pin 11 voltage to on
  duration = pulseIn(echoPin, HIGH); //create duration variable
  distance = (duration*.0343)/2; //convert duration into centimeters
  Serial.print("Distance: "); //arduino sends value to computer
  Serial.println(distance); //print value that the arduino recorded in cm
  delay(100); //wait 100 milliseconds
}
````

## **Code 2** - Code to control the motor speed. Modified from the provided link in __Part 2__ to test the motors' wiring.

````cpp

//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor

//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

const int driveTime = 20;      //this is the number of milliseconds that it takes the robot to drive 1 inch
const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree
String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
String distance;               //the distance to travel in each direction

/********************************************************************************/

void setup()
{
 //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT); //set right motor output to pin 13 on arduino 
  pinMode(AIN2, OUTPUT); //set right motor output to pin 12 on arduino 
  pinMode(PWMA, OUTPUT); //set right motor speed output to pin 11 on arduino 

  pinMode(BIN1, OUTPUT); //set left motor output to pin 10 on arduino 
  pinMode(BIN2, OUTPUT); //set left motor output to pin 9 on arduino 
  pinMode(PWMB, OUTPUT); //set left motor speed output to pin 8 on arduino 

  Serial.begin(9600);   //begin serial communication with the computer

  //prompt the user to enter a command
  Serial.println("Enter a direction followed by a distance."); //tell user order to enter command
  Serial.println("f = forward, b = backward, r = turn right, l = turn left"); //provide options for direction
  Serial.println("Example command: f 50"); //provide example of an input
}

/********************************************************************************/
void loop()
{
  if (true)
  {                                                     //set to always on
    if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
    {
      botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
      distance = Serial.readStringUntil(' ');           //read the characters in the command until you reach the second space
{                                                    
    if (Serial.available() > 0) //if the user has sent a command to the RedBoard
    {
      botDirection = Serial.readStringUntil(' '); //read the characters in the command until you reach the first space
      speed = Serial.readStringUntil(' '); //read the characters in the command until you reach the second space
      Serial.print(speed); //send input data to arduino for speed
      Serial.print(botDirection); //send input data to arduino for direction
      Serial.println(" "); //send output data from arduino to computer to display direction and speed
      
      if (speed == "low"){ //if speed input is "low" set x value to 50
        x = 50;
        Serial.println(x); //print value of speed
        Serial.println(speed);
     } else if (speed == "med"){ //if speed input is "med" set x value to 150
         x = 150;
         Serial.println(x); //print value of speed
        Serial.println(speed);
     } else if (speed == "high"){ //if speed input is "high" set x value to 213
        x = 213;
        Serial.println(x); //print value of speed
        Serial.println(speed);
      }
      
      if (botDirection == "f")  //if the entered direction is forward
      {
        rightMotor(x);   //drive the right wheel forward
        leftMotor(x);    //drive the left wheel forward    
      }
      else if (botDirection == "b")  //if the entered direction is backward
      {
        rightMotor(-x);   //drive the right wheel forward
        leftMotor(-x);    //drive the left wheel forward     
      }
      else if (botDirection == "r")  //if the entered direction is right
      {
        rightMotor(-x); //drive the right wheel forward
        leftMotor(x);   //drive the left wheel forward       
      }
      else if (botDirection == "l") //if the entered direction is left
      {
        rightMotor(x); //drive the right wheel forward
        leftMotor(-x); //drive the left wheel forward
      }
      else if (botDirection == "stop") //if user input is stop
      {
        rightMotor(0); //turn off motor
        leftMotor(0); //turn off motor
      }  
    }
  }
  
  else
  {
    rightMotor(0); //turn the right motor off if no user input
    leftMotor(0); //turn the left motor off if no user input
  }
}
/********************************************************************************/
void rightMotor(int motorSpeed)  //function for driving the right motor
{
  if (motorSpeed > 0)           //if the motor should drive forward (positive speed)
  {
    digitalWrite(AIN1, HIGH);   //set pin 13 voltage to on
    digitalWrite(AIN2, LOW);    //set pin 12 voltage to off
  }
  else if (motorSpeed < 0)     //if the motor should drive backward (negative speed)
  {
    digitalWrite(AIN1, LOW);    //set pin 13 voltage to off
    digitalWrite(AIN2, HIGH);   //set pin 12 voltage to on
  }
  else                       //if the motor should stop
  {
    digitalWrite(AIN1, LOW);  //set pin 13 voltage to off
    digitalWrite(AIN2, LOW);  //set pin 12 voltage to off
  }
  analogWrite(PWMA, abs(motorSpeed)); //now that the motor direction is set, drive it at the entered speed
}

/********************************************************************************/
void leftMotor(int motorSpeed) //function for driving the left motor
{
  if (motorSpeed > 0)        //if the motor should drive forward (positive speed)
  {
    digitalWrite(BIN1, HIGH); //set pin 8 voltage to on
    digitalWrite(BIN2, LOW);  //set pin 9 voltage to off
  }
  else if (motorSpeed < 0)   //if the motor should drive backward (negative speed)
  {
    digitalWrite(BIN1, LOW);  //set pin 8 voltage to off
    digitalWrite(BIN2, HIGH); //set pin 9 voltage to on
  }
  else                         //if the motor should stop
  {
    digitalWrite(BIN1, LOW);  //set pin 8 voltage to off
    digitalWrite(BIN2, LOW);  //set pin 9 voltage to off
  }
  analogWrite(PWMB, abs(motorSpeed));  //now that the motor direction is set, drive it at the entered speed
}
````
--------------------------------
## **Code 3** - Combanation of codes provided in __Part 1__ and __Part 2__. Used to stop the motors when the ultrasonic sensor detects a distance of 10cm or less.

````cpp

//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor
//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

const int driveTime = 20;      //this is the number of milliseconds that it takes the robot to drive 1 inch
const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree

String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
String speed;               //the speed to travel in each directionconst int speedlow = 30;

const int trigPin = 6; // Pin that the trig is connected to.
const int echoPin = 7; // Pin that the echo is connected to.
float duration, D; // Duration: Length of soundwave, D: How far object is.
// float creates inputs for later on.

/********************************************************************************/

void setup()
{
  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT); //set right motor output to pin 13 on arduino 
  pinMode(AIN2, OUTPUT); //set right motor output to pin 12 on arduino 
  pinMode(PWMA, OUTPUT); //set right motor speed output to pin 11 on arduino 

  pinMode(BIN1, OUTPUT); //set left motor output to pin 10 on arduino 
  pinMode(BIN2, OUTPUT); //set left motor output to pin 9 on arduino 
  pinMode(PWMB, OUTPUT); //set left motor speed output to pin 8 on arduino 

  pinMode(trigPin, OUTPUT); //set ultrasonic sensor trig output to pin 6
  pinMode(echoPin, INPUT); //set ultrasonic sensor echo input to pin 7

  Serial.begin(9600);   //begin serial communication with the computer

  
  //prompt the user to enter a command
  Serial.println("Enter a direction followed by a speed."); //print what to imput
  Serial.println("f = forward, b = backward, r = turn right, l = turn left"); //print options for directions
  Serial.println("low = low speed, med = medium speed, high = high speed"); //print options for speed
  Serial.println("Example command: f low "); //provide an example of an input
}

/********************************************************************************/
void loop()
{
  int x; //establish "x" as an integer

  digitalWrite(trigPin, LOW); //pin 6 voltage off
  delayMicroseconds(2); //wait 2 microseconds
  digitalWrite(trigPin, HIGH); //pin 6 voltage on
  delayMicroseconds(10); //wait 10 microseconds
  digitalWrite(trigPin, HIGH); //pin 6 voltage on
  duration = pulseIn(echoPin, HIGH); //establish variable "duration" from pin 7 received data
  D = (duration*.0343)/2; //calculate the distance in centimeters from input of pin 7
  delay(100); //wait 100 milliseconds
  // Serial.println(D); //used to see if distance is printed correctly
  if (D > 10) // if under 10 cm stop motors

  {                                                    
    if (Serial.available() > 0) //if the user has sent a command to the RedBoard
    {
      botDirection = Serial.readStringUntil(' '); //read the characters in the command until you reach the first space
      speed = Serial.readStringUntil(' '); //read the characters in the command until you reach the second space
      Serial.print(speed); //send input data to arduino for speed
      Serial.print(botDirection); //send input data to arduino for direction
      Serial.println(" "); //send output data from arduino to computer to display direction and speed
      
      if (speed == "low"){ //if speed input is "low" set x value to 50
        x = 50;
        Serial.println(x); //print value of speed
        Serial.println(speed);
     } else if (speed == "med"){ //if speed input is "med" set x value to 150
         x = 150;
         Serial.println(x); //print value of speed
        Serial.println(speed);
     } else if (speed == "high"){ //if speed input is "high" set x value to 213
        x = 213;
        Serial.println(x); //print value of speed
        Serial.println(speed);
      }
      
      if (botDirection == "f")  //if the entered direction is forward
      {
        rightMotor(x);   //drive the right wheel forward
        leftMotor(x);    //drive the left wheel forward    
      }
      else if (botDirection == "b")  //if the entered direction is backward
      {
        rightMotor(-x);   //drive the right wheel forward
        leftMotor(-x);    //drive the left wheel forward     
      }
      else if (botDirection == "r")  //if the entered direction is right
      {
        rightMotor(-x); //drive the right wheel forward
        leftMotor(x);   //drive the left wheel forward       
      }
      else if (botDirection == "l") //if the entered direction is left
      {
        rightMotor(x); //drive the right wheel forward
        leftMotor(-x); //drive the left wheel forward
      }
      else if (botDirection == "stop") //if user input is stop
      {
        rightMotor(0); //turn off motor
        leftMotor(0); //turn off motor
      }  
    }
  }
  
  else
  {
    rightMotor(0); //turn the right motor off if no user input
    leftMotor(0); //turn the left motor off if no user input
  }
}
/********************************************************************************/
void rightMotor(int motorSpeed)  //function for driving the right motor
{
  if (motorSpeed > 0)           //if the motor should drive forward (positive speed)
  {
    digitalWrite(AIN1, HIGH);   //set pin 13 voltage to on
    digitalWrite(AIN2, LOW);    //set pin 12 voltage to off
  }
  else if (motorSpeed < 0)     //if the motor should drive backward (negative speed)
  {
    digitalWrite(AIN1, LOW);    //set pin 13 voltage to off
    digitalWrite(AIN2, HIGH);   //set pin 12 voltage to on
  }
  else                       //if the motor should stop
  {
    digitalWrite(AIN1, LOW);  //set pin 13 voltage to off
    digitalWrite(AIN2, LOW);  //set pin 12 voltage to off
  }
  analogWrite(PWMA, abs(motorSpeed)); //now that the motor direction is set, drive it at the entered speed
}

/********************************************************************************/
void leftMotor(int motorSpeed) //function for driving the left motor
{
  if (motorSpeed > 0)        //if the motor should drive forward (positive speed)
  {
    digitalWrite(BIN1, HIGH); //set pin 8 voltage to on
    digitalWrite(BIN2, LOW);  //set pin 9 voltage to off
  }
  else if (motorSpeed < 0)   //if the motor should drive backward (negative speed)
  {
    digitalWrite(BIN1, LOW);  //set pin 8 voltage to off
    digitalWrite(BIN2, HIGH); //set pin 9 voltage to on
  }
  else                         //if the motor should stop
  {
    digitalWrite(BIN1, LOW);  //set pin 8 voltage to off
    digitalWrite(BIN2, LOW);  //set pin 9 voltage to off
  }
  analogWrite(PWMB, abs(motorSpeed));  //now that the motor direction is set, drive it at the entered speed
}
````

-------------------------------------------------
# Discussion
## Asked Questions
1. What is the resolution of this sensing system?

100 micrometers

2. Try to move your obstacle by a millimeter and determine qualitatively how precise it is.

We were able to reliably get a change in the sensing systems data in a movement of 2.5 millimeters.

## Discussion Questions

1. What is the minimum speed number for the motors to move forward? 

When testing the motors to find the minimum speed, we were able to get the motor to move at a speed value of 12. 

# Conclusion
In this lab, we explored the function of the ultrasonic sensor and its application to a moving system. With connecting the ultrasonic sensor to our circuit, we were able to get an input to sense distance, which we were then able to use to turn the motors off when a certain predetermined threshold is reached. We also were able to experiment with both speed and direction inputs to control the motors. Getting more familiar with the way that the code works was an important part of this lab. One thing we struggled with is getting the values to correctly save ass the right type. Utilizing the different input commands and data outputs was very helpful in completing the labs steps. 