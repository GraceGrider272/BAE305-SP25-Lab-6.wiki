#  Lab 6 - Moving with Purpose: Sensing and Mobility   
### Lab Members: Katelyn Grider - Logen Dykes 
### Submission: 3/9/26
***

# Introduction:

This laboratory exercise introduced the use of sensors and actuators in an Arduino-based robotic system. The objective of the lad was to learn how an ultrasonic sensor can measure distance and how a motor driver can control the motion of two motors. The experiment also demonstrated how sensor data can guide robot behavior and prevent collisions. 

In the first part of the lab, an HC-SR04 ultrasonic sensor was connected to the RedBoard and programmed to measure distance and transmit the values through serial communication. The sensor was tested using a ruler to evaluate its resolution and precision. In the second part, a motor driver and two motors were connected and programmed to move the robot forward, backward, left, and right at different speeds using serial commands. The integration of the distance sensor with the motor control code to stop the robot when an object was closer than 10 cm was completed after the scheduled lab period and verified to function correctly. 

# Methods/Test:

## Hardware Setup

The experiment was performed using a RedBoard microcontroller from the SparkFun Inventor's Kit, an HC-SR04 ultrasonic distance sensor, a TB6612FNG motor driver, and two DC motors. The RedBoard was connected to a computer running the Arduino IDE for programming and serial communication. 

In part 1, the ultrasonic sensor was connected to the RedBoard following the wiring diagram provided in the lab manual. The sensor includes four pins: VCC, GND, Trig, and Echo. The Trig and Echo pins were connected to digital pins on the RedBoard to allow the Arduino to trigger the ultrasonic pulse and measure the return signal used to calculate distance.

<figure> 

![sound sensor ](https://github.com/user-attachments/assets/64c72ea8-86b7-43b3-8ed4-c9442e6445f2)
*Figure 1: Wired RedBoard circuit showing the Ultrasonic Sensor*
 

In part 2, the connections for the ultrasonic sensors were moved to digital pins 7 and 6. The motor driver (TB6612FNG) was then connected between the RedBoard and two DC motors. The motor driver allows the Arduino to control both the speed and direction of the motors using PWM signals and directional control pins. Each motor was connected to a channel on the motor driver, allowing independent control of the robot's left and right wheels. 

### Part 1 - Ultrasonic Distance Measurement 

The Arduino IDE was used to program the RedBoard to measure distance using the HC-SR04 ultrasonic sensor. The program generated a short trigger pulse that caused the sensor to emit an ultrasonic sound wave. The time required for the echo signal to return was measured using the pulseIn() function. The distance was then calculated using the speed-of-sound relationship. 

The calculated distance values were printed to the Serial Monitor to observe the sensor output in real time. A ruler was used to place an object at known distances from the sensor in order to evaluate the sensor's resolution and precision. 

Here is the base for Part 1:


```cpp
/* 

 * HC-SR04 example sketch 

 * 

 * https://create.arduino.cc/projecthub/Isaac100/getting-started-with-the-hc-sr04-ultrasonic-sensor-036380 

 * 

 * by Isaac100 

 */ 

 

const int trigPin = 11; 

const int echoPin = 12; 

 

float duration, distance; 

 

void setup() { 

  pinMode(trigPin, OUTPUT); 

  pinMode(echoPin, INPUT); 

  Serial.begin(9600); 

} 

 

void loop() { 

  digitalWrite(trigPin, LOW); 

  delayMicroseconds(2); 

  digitalWrite(trigPin, HIGH); 

  delayMicroseconds(10); 

  digitalWrite(trigPin, LOW); 

 

  duration = pulseIn(echoPin, HIGH); 

  distance = (duration*.0343)/2; 

  Serial.print("Distance: "); 

  Serial.println(distance); 

  delay(100); 

} 

```


*Base code for Part 1: Credit to Arduino Project Hub for the code*

### Part 2 - Motor Control 
 
The RedBoard was connected to the motor driver and two motors as shown in the lab manual wiring diagram. The base motor control code provided by SparkFun was first uploaded to verify that both motors were wired correctly and could move in both directions: 


```cpp
/*
  SparkFun Inventor’s Kit
  Circuit 5B - Remote Control Robot

  Control a two wheeled robot by sending direction commands through the serial monitor.
  This sketch was adapted from one of the activities in the SparkFun Guide to Arduino.
  Check out the rest of the book at
  https://www.sparkfun.com/products/14326

  This sketch was written by SparkFun Electronics, with lots of help from the Arduino community.
  This code is completely free for any use.

  View circuit diagram and instructions at: https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40
  Download drawings and code at: https://github.com/sparkfun/SIK-Guide-Code
*/


//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor

//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

int switchPin = 7;             //switch to turn the robot on and off

const int driveTime = 20;      //this is the number of milliseconds that it takes the robot to drive 1 inch
                               //it is set so that if you tell the robot to drive forward 25 units, the robot drives about 25 inches

const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree
                               //it is set so that if you tell the robot to turn right 90 units, the robot turns about 90 degrees

                               //Note: these numbers will vary a little bit based on how you mount your motors, the friction of the
                               //surface that your driving on, and fluctuations in the power to the motors.
                               //You can change the driveTime and turnTime to make them more accurate

String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
String distance;               //the distance to travel in each direction

/********************************************************************************/
void setup()
{
  pinMode(switchPin, INPUT_PULLUP);   //set this as a pullup to sense whether the switch is flipped

  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  Serial.begin(9600);           //begin serial communication with the computer

  //prompt the user to enter a command
  Serial.println("Enter a direction followed by a distance.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left");
  Serial.println("Example command: f 50");
}

/********************************************************************************/
void loop()
{
  if (digitalRead(7) == LOW)
  {                                                     //if the switch is in the ON position
    if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
    {
      botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
      distance = Serial.readStringUntil(' ');           //read the characters in the command until you reach the second space

      //print the command that was just received in the serial monitor
      Serial.print(botDirection);
      Serial.print(" ");
      Serial.println(distance.toInt());

      if (botDirection == "f")                         //if the entered direction is forward
      {
        rightMotor(200);                                //drive the right wheel forward
        leftMotor(200);                                 //drive the left wheel forward
        delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "b")                    //if the entered direction is backward
      {
        rightMotor(-200);                               //drive the right wheel forward
        leftMotor(-200);                                //drive the left wheel forward
        delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "r")                     //if the entered direction is right
      {
        rightMotor(-200);                               //drive the right wheel forward
        leftMotor(255);                                 //drive the left wheel forward
        delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "l")                   //if the entered direction is left
      {
        rightMotor(255);                                //drive the right wheel forward
        leftMotor(-200);                                //drive the left wheel forward
        delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
    }
  }
  else
  {
    rightMotor(0);                                  //turn the right motor off
    leftMotor(0);                                   //turn the left motor off
  }
}
/********************************************************************************/
void rightMotor(int motorSpeed)                       //function for driving the right motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(AIN1, HIGH);                         //set pin 1 to high
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMA, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

/********************************************************************************/
void leftMotor(int motorSpeed)                        //function for driving the left motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(BIN1, HIGH);                         //set pin 1 to high
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMB, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

```
*Base code for Part 2: Credit to SparkFun Inventor's Kit Experiment Guide - v4.0 for the code*

After verifying the wiring, the code was modified to allow commands to be sent through the Serial Monitor to control the robot’s movement. The commands allowed the robot to move forward, backward, left, or right. These speeds were achieved by applying different PWM values to the motor driver's speed control pins. 


The program was tested by sending commands via the serial interface and observing the resulting motor motion. 


## Collision Avoidance Programming

The final step of the lab required integrating the ultrasonic sensor code with the motor control program so that the motors would automatically stop when an object was detected within 10 cm of the robot. After the scheduled lab session, the distance-sensing code was successfully integrated into the motor-control algorithm. The program continuously monitors the distance measured by the ultrasonic sensor and automatically stops the motors when an object is detected closer than 10 cm. This functionality was tested after implementation to confirm that the robot stops when approaching an obstacle and resumes operation when new commands are entered through the serial interface. 

# Results 

## Part 1: Ultrasonic Sensor Distance Measurement 

The ultrasonic sensor was successfully programmed to measure and transmit distance values through the Arduino serial monitor. When tested with a ruler, the sensor consistently reported distances close to the actual distance between the sensor and the object. 

<figure>

![measure distance](https://github.com/user-attachments/assets/25040178-b714-47c1-8737-54cd663efd79)
*Figure 2: Example measurement of a stationary object with a ruler*

During testing, the sensor demonstrated the ability to detect small changes in position. To evaluate the sensor's precision, an object was first placed 9.14 cm from the sensor. The object was then moved 1 cm, and the measured distance increased to 10.17 cm. These results confirmed that the sensor could detect small changes in distance. 

Figure 3 shows a sample of the distance measurements recorded in the Arduino serial monitor during testing. Even when the object remained stationary, the measured distance values fluctuated slightly between 4.24 and 4.34 cm, corresponding to a variation of 0.10 cm (1 mm). These fluctuations occur because the measurement depends on the timing of sound waves, which can be slightly affected by environmental conditions and signal noise. 

<figure>

![measure values ](https://github.com/user-attachments/assets/d6abbd78-abb9-43fb-a66e-763df36ebef3)
*Figure 3: Serial monitor output showing repeated ultrasonic distance measurements* 

## Part 2: Motor Driver and Motor Movement 

After connecting the TB6612FNG motor driver and two DC motors, the base motor control program was uploaded to the RedBoard to verify the wiring configuration. Both motors received the control signals correctly and rotated in both forward and reverse directions. The base code was slightly modified because we did not use a switch, as in the original code. 

The modified code can be seen here: 


```cpp
/* 

  SparkFun Inventor’s Kit 

  Circuit 5B - Remote Control Robot 

 

  Control a two wheeled robot by sending direction commands through the serial monitor. 

  This sketch was adapted from one of the activities in the SparkFun Guide to Arduino. 

  Check out the rest of the book at 

  https://www.sparkfun.com/products/14326 

 

  This sketch was written by SparkFun Electronics, with lots of help from the Arduino community. 

  This code is completely free for any use. 

 

  View circuit diagram and instructions at: https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40 

  Download drawings and code at: https://github.com/sparkfun/SIK-Guide-Code 

*/ 

 

 

//the right motor will be controlled by the motor A pins on the motor driver 

const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor 

const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor 

const int PWMA = 11;            //speed control pin on the motor driver for the right motor 

 

//the left motor will be controlled by the motor B pins on the motor driver 

const int PWMB = 10;           //speed control pin on the motor driver for the left motor 

const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor 

const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor 

 

 

 

const int driveTime = 20;      //this is the number of milliseconds that it takes the robot to drive 1 inch 

                               //it is set so that if you tell the robot to drive forward 25 units, the robot drives about 25 inches 

 

const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree 

                               //it is set so that if you tell the robot to turn right 90 units, the robot turns about 90 degrees 

 

                               //Note: these numbers will vary a little bit based on how you mount your motors, the friction of the 

                               //surface that your driving on, and fluctuations in the power to the motors. 

                               //You can change the driveTime and turnTime to make them more accurate 

 

String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in) 

String distance;               //the distance to travel in each direction 

 

/********************************************************************************/ 

void setup() 

{ 

   

 

  //set the motor control pins as outputs 

  pinMode(AIN1, OUTPUT); 

  pinMode(AIN2, OUTPUT); 

  pinMode(PWMA, OUTPUT); 

 

  pinMode(BIN1, OUTPUT); 

  pinMode(BIN2, OUTPUT); 

  pinMode(PWMB, OUTPUT); 

 

  Serial.begin(9600);           //begin serial communication with the computer 

 

  //prompt the user to enter a command 

  Serial.println("Enter a direction followed by a distance."); 

  Serial.println("f = forward, b = backward, r = turn right, l = turn left"); 

  Serial.println("Example command: f 50"); 

} 

 

/********************************************************************************/ 

void loop() 

{ 

  if (true) 

  {                                                     //if the switch is in the ON position 

    if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard 

    { 

      botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space 

      distance = Serial.readStringUntil(' ');           //read the characters in the command until you reach the second space 

 

      //print the command that was just received in the serial monitor 

      Serial.print(botDirection); 

      Serial.print(" "); 

      Serial.println(distance.toInt()); 

 

      if (botDirection == "f")                         //if the entered direction is forward 

      { 

        rightMotor(200);                                //drive the right wheel forward 

        leftMotor(200);                                 //drive the left wheel forward 

        delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance 

        rightMotor(0);                                  //turn the right motor off 

        leftMotor(0);                                   //turn the left motor off 

      } 

      else if (botDirection == "b")                    //if the entered direction is backward 

      { 

        rightMotor(-200);                               //drive the right wheel forward 

        leftMotor(-200);                                //drive the left wheel forward 

        delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance 

        rightMotor(0);                                  //turn the right motor off 

        leftMotor(0);                                   //turn the left motor off 

      } 

      else if (botDirection == "r")                     //if the entered direction is right 

      { 

        rightMotor(-200);                               //drive the right wheel forward 

        leftMotor(255);                                 //drive the left wheel forward 

        delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance 

        rightMotor(0);                                  //turn the right motor off 

        leftMotor(0);                                   //turn the left motor off 

      } 

      else if (botDirection == "l")                   //if the entered direction is left 

      { 

        rightMotor(255);                                //drive the right wheel forward 

        leftMotor(-200);                                //drive the left wheel forward 

        delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance 

        rightMotor(0);                                  //turn the right motor off 

        leftMotor(0);                                   //turn the left motor off 

      } 

    } 

  } 

  else 

  { 

    rightMotor(0);                                  //turn the right motor off 

    leftMotor(0);                                   //turn the left motor off 

  } 

} 

/********************************************************************************/ 

void rightMotor(int motorSpeed)                       //function for driving the right motor 

{ 

  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed) 

  { 

    digitalWrite(AIN1, HIGH);                         //set pin 1 to high 

    digitalWrite(AIN2, LOW);                          //set pin 2 to low 

  } 

  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed) 

  { 

    digitalWrite(AIN1, LOW);                          //set pin 1 to low 

    digitalWrite(AIN2, HIGH);                         //set pin 2 to high 

  } 

  else                                                //if the motor should stop 

  { 

    digitalWrite(AIN1, LOW);                          //set pin 1 to low 

    digitalWrite(AIN2, LOW);                          //set pin 2 to low 

  } 

  analogWrite(PWMA, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed 

} 

 

/********************************************************************************/ 

void leftMotor(int motorSpeed)                        //function for driving the left motor 

{ 

  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed) 

  { 

    digitalWrite(BIN1, HIGH);                         //set pin 1 to high 

    digitalWrite(BIN2, LOW);                          //set pin 2 to low 

  } 

  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed) 

  { 

    digitalWrite(BIN1, LOW);                          //set pin 1 to low 

    digitalWrite(BIN2, HIGH);                         //set pin 2 to high 

  } 

  else                                                //if the motor should stop 

  { 

    digitalWrite(BIN1, LOW);                          //set pin 1 to low 

    digitalWrite(BIN2, LOW);                          //set pin 2 to low 

  } 

  analogWrite(PWMB, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed 

} 
```

*Modified Part 2 Code: Deleted references to the switch*

After that, we modified the program to allow the motors to operate at three speeds: slow, medium, and fast, each implemented with a different PWM value. The robot was also tested for directional movement. Commands sent through the serial monitor successfully caused the robot to move in four different directions: forward, backwards, right, and left. During testing, the motors successfully responded to serial commands that controlled both the robot's direction and speed. 

Through experimentation, it was determined that the minimum speed value required for the motors to begin moving forward was 30. Speed values below this threshold were insufficient to overcome the mechanical resistance and friction of the motors. 

The modified code can be seen here:


```cpp
/* 

  SparkFun Inventor’s Kit 

  Circuit 5B - Remote Control Robot 

 

  Control a two wheeled robot by sending direction commands through the serial monitor. 

  This sketch was adapted from one of the activities in the SparkFun Guide to Arduino. 

  Check out the rest of the book at 

  https://www.sparkfun.com/products/14326 

 

  This sketch was written by SparkFun Electronics, with lots of help from the Arduino community. 

  This code is completely free for any use. 

 

  View circuit diagram and instructions at: https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40 

  Download drawings and code at: https://github.com/sparkfun/SIK-Guide-Code 

*/ 

 

 

//the right motor will be controlled by the motor A pins on the motor driver 

const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor 

const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor 

const int PWMA = 11;            //speed control pin on the motor driver for the right motor 

 

//the left motor will be controlled by the motor B pins on the motor driver 

const int PWMB = 10;           //speed control pin on the motor driver for the left motor 

const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor 

const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor 

 

 

 

const int driveTime = 20;      //this is the number of milliseconds that it takes the robot to drive 1 inch 

                               //it is set so that if you tell the robot to drive forward 25 units, the robot drives about 25 inches 

 

const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree 

                               //it is set so that if you tell the robot to turn right 90 units, the robot turns about 90 degrees 

 

                               //Note: these numbers will vary a little bit based on how you mount your motors, the friction of the 

                               //surface that your driving on, and fluctuations in the power to the motors. 

                               //You can change the driveTime and turnTime to make them more accurate 

 

String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in) 

String speed;               //the distance to travel in each direction 

const int fastSpeed = 255; 

const int mediumSpeed = 150; 

const int slowSpeed = 50; 

/********************************************************************************/ 

void setup() 

{ 

   

 

  //set the motor control pins as outputs 

  pinMode(AIN1, OUTPUT); 

  pinMode(AIN2, OUTPUT); 

  pinMode(PWMA, OUTPUT); 

 

  pinMode(BIN1, OUTPUT); 

  pinMode(BIN2, OUTPUT); 

  pinMode(PWMB, OUTPUT); 

 

  Serial.begin(9600);           //begin serial communication with the computer 

 

  //prompt the user to enter a command 

  Serial.println("Enter a direction followed by a speed."); 

  Serial.println("f = forward, b = backward, r = turn right, l = turn left, fast, medium, slow"); 

  Serial.println("Example command: f f"); 

} 

 

/********************************************************************************/ 

void loop() 

{ 

  if (true)                                             //circuit turns on 

  {                                                      

    if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard 

    { 

      botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space 

      speed = Serial.readStringUntil(' ');            //read the characters in the command until you reach the second space 

 

      //print the command that was just received in the serial monitor 

      Serial.print(botDirection); 

      Serial.print(" "); 

      Serial.println(speed); 

 

      int motorSpeed; 

 

 

      if (speed == "f") {motorSpeed = fastSpeed;}                        //if the entered direction is forward 

      else if (speed == "m") {motorSpeed = mediumSpeed;} 

      else if (speed == "s") {motorSpeed = slowSpeed;} 

    Serial.println(motorSpeed); 

      if (botDirection == "f") 

     

      { 

        rightMotor(motorSpeed);                                //drive the right wheel forward 

        leftMotor(motorSpeed);                                 //drive the left wheel forward 

        

      } 

      else if ((botDirection == "b")) 

      { 

         rightMotor(-motorSpeed);                                //drive the right wheel forward 

        leftMotor(-motorSpeed);                                 //drive the left wheel forward 

      } 

      else if (botDirection == "r")                     //if the entered direction is right 

      { 

         rightMotor(motorSpeed);                                //drive the right wheel forward 

        leftMotor(motorSpeed);                                 //drive the left wheel forward 

      } 

      else if (botDirection == "l")                   //if the entered direction is left 

      { 

         rightMotor(motorSpeed);                                //drive the right wheel forward 

        leftMotor(motorSpeed);                                 //drive the left wheel forward 

      } 

    } 

  } 

  else 

  { 

    rightMotor(0);                                  //turn the right motor off 

    leftMotor(0);                                   //turn the left motor off 

  } 

} 

/********************************************************************************/ 

void rightMotor(int motorSpeed)                       //function for driving the right motor 

{ 

  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed) 

  { 

    digitalWrite(AIN1, HIGH);                         //set pin 1 to high 

    digitalWrite(AIN2, LOW);                          //set pin 2 to low 

  } 

  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed) 

  { 

    digitalWrite(AIN1, LOW);                          //set pin 1 to low 

    digitalWrite(AIN2, HIGH);                         //set pin 2 to high 

  } 

  else                                                //if the motor should stop 

  { 

    digitalWrite(AIN1, LOW);                          //set pin 1 to low 

    digitalWrite(AIN2, LOW);                          //set pin 2 to low 

  } 

  analogWrite(PWMA, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed 

} 

 

/********************************************************************************/ 

void leftMotor(int motorSpeed)                        //function for driving the left motor 

{ 

  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed) 

  { 

    digitalWrite(BIN1, HIGH);                         //set pin 1 to high 

    digitalWrite(BIN2, LOW);                          //set pin 2 to low 

  } 

  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed) 

  { 

    digitalWrite(BIN1, LOW);                          //set pin 1 to low 

    digitalWrite(BIN2, HIGH);                         //set pin 2 to high 

  } 

  else                                                //if the motor should stop 

  { 

    digitalWrite(BIN1, LOW);                          //set pin 1 to low 

    digitalWrite(BIN2, LOW);                          //set pin 2 to low 

  } 

  analogWrite(PWMB, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed 

} 
```

*Modified Part 2 Code: Speed and Directional settings added*

## Collision Avoidance Functionality

After integrating the ultrasonic sensor code into the motor control program, the robot used distance measurements to prevent collisions. The program continuously monitored the measured distance and automatically stopped the motors when an object was detected within 10 cm of the robot. 

Testing showed that the robot successfully stopped when approaching an obstacle placed in front of the sensor. This demonstrated that the sensor data could be effectively used as input to control the robot’s motion and to create a basic obstacle-avoidance behavior. 

The modified code can be seen here:

```cpp
/* 

  Modified Remote Control Robot with: 

  - 3 selectable speeds (slow, medium, fast) 

  - Serial direction control (f, b, r, l) 

  - HC-SR04 distance sensor 

  - Automatic stop if obstacle < 10 cm 

*/ 

 

// ================= MOTOR PINS ================= 

 

// Right motor (Motor A) 

const int AIN1 = 13; 

const int AIN2 = 12; 

const int PWMA = 11; 

 

// Left motor (Motor B) 

const int BIN1 = 8; 

const int BIN2 = 9; 

const int PWMB = 10; 

 

// ================= DISTANCE SENSOR PINS ================= 

 

const int trigPin = 6; 

const int echoPin = 7; 

 

float duration; 

float distance; 

 

// ================= SPEED VALUES ================= 

 

// These values allow for adjustable speeds 

const int slowSpeed   = 80; 

const int mediumSpeed = 150; 

const int fastSpeed   = 255; 

 

// ================= SETUP ================= 

 

void setup() 

{ 

  // Motor pins as outputs 

  pinMode(AIN1, OUTPUT); 

  pinMode(AIN2, OUTPUT); 

  pinMode(PWMA, OUTPUT); 

 

  pinMode(BIN1, OUTPUT); 

  pinMode(BIN2, OUTPUT); 

  pinMode(PWMB, OUTPUT); 

 

  // Distance sensor setup 

  pinMode(trigPin, OUTPUT); 

  pinMode(echoPin, INPUT); 

 

  Serial.begin(9600); 

 

  // Prompt user to input direction and speed 

  Serial.println("Enter direction and speed:"); 

  Serial.println("f = forward, b = backward, r = right, l = left"); 

  Serial.println("s = slow, m = medium, f = fast"); 

  Serial.println("Example: f m"); 

} 

 

// ================= LOOP ================= 

 

void loop() 

{ 

  // Check distance first 

  distance = getDistance(); 

 

  if (distance < 10) 

  { 

    stopMotors(); 

    Serial.println("Obstacle detected! Motors stopped."); 

    delay(200); 

    return; // Skip rest of loop 

  } 

 

  // Check for serial command 

  if (Serial.available() > 0) 

  { 

    String direction = Serial.readStringUntil(' '); 

    String speedInput = Serial.readStringUntil('\n'); 

 

    int selectedSpeed = 0; 

 

    // Determine speed 

    if (speedInput == "s") 

      selectedSpeed = slowSpeed; 

    else if (speedInput == "m") 

      selectedSpeed = mediumSpeed; 

    else if (speedInput == "f") 

      selectedSpeed = fastSpeed; 

 

    // Direction control 

    if (direction == "f") 

    { 

      rightMotor(selectedSpeed); 

      leftMotor(selectedSpeed); 

    } 

    else if (direction == "b") 

    { 

      rightMotor(-selectedSpeed); 

      leftMotor(-selectedSpeed); 

    } 

    else if (direction == "r") 

    { 

      rightMotor(-selectedSpeed); 

      leftMotor(selectedSpeed); 

    } 

    else if (direction == "l") 

    { 

      rightMotor(selectedSpeed); 

      leftMotor(-selectedSpeed); 

    } 

  } 

} 

 

// ================= DISTANCE FUNCTION ================= 

 

  // Makes sure object is within 10 cm of sensor 

float getDistance() 

{ 

  digitalWrite(trigPin, LOW); 

  delayMicroseconds(2); 

 

  digitalWrite(trigPin, HIGH); 

  delayMicroseconds(10); 

  digitalWrite(trigPin, LOW); 

 

  duration = pulseIn(echoPin, HIGH); 

  float cm = (duration * 0.0343) / 2; 

 

  Serial.print("Distance: "); 

  Serial.println(cm); 

 

  return cm; 

} 

 

// ================= MOTOR FUNCTIONS ================= 

 

  // Turns on right and left motors when speed input is selected 

void rightMotor(int motorSpeed) 

{ 

  if (motorSpeed > 0) 

  { 

    digitalWrite(AIN1, HIGH); 

    digitalWrite(AIN2, LOW); 

  } 

  else if (motorSpeed < 0) 

  { 

    digitalWrite(AIN1, LOW); 

    digitalWrite(AIN2, HIGH); 

  } 

  else 

  { 

    digitalWrite(AIN1, LOW); 

    digitalWrite(AIN2, LOW); 

  } 

 

  analogWrite(PWMA, abs(motorSpeed)); 

} 

 

void leftMotor(int motorSpeed) 

{ 

  if (motorSpeed > 0) 

  { 

    digitalWrite(BIN1, HIGH); 

    digitalWrite(BIN2, LOW); 

  } 

  else if (motorSpeed < 0) 

  { 

    digitalWrite(BIN1, LOW); 

    digitalWrite(BIN2, HIGH); 

  } 

  else 

  { 

    digitalWrite(BIN1, LOW); 

    digitalWrite(BIN2, LOW); 

  } 

 

  analogWrite(PWMB, abs(motorSpeed)); 

} 

 

// ================= STOP FUNCTION ================= 

 

  // Stops motors 

void stopMotors() 

{ 

  rightMotor(0); 

  leftMotor(0); 

} 

 
```


*Modified Part 2 Code: Distance measurement control added. Credit to ChatGPT for help in creating this code*

# Discussion

The results of this experiment demonstrate how sensor measurements can be integrated with actuator control to create a simple robotic system capable of responding to its surroundings. The ultrasonic sensor successfully measured distances and transmitted the values through serial communication. Testing showed that the sensing system had a resolution of 0.1 cm, allowing it to detect small changes in object position. However, minor oscillations of about +/- 0.1 cm were observed even when the object remained stationary. These fluctuations are expected because ultrasonic sensors rely on the travel time of sound waves, which can be affected by signal noise and environmental conditions. 

Testing of the motor driver and DC motors showed that the motors could be controlled in multiple directions and at different speeds using PWM signals. During experimentation, it was determined that the minimum speed required for the motors to begin moving forward was 30, since lower PWM values were not sufficient to overcome mechanical resistance. After integrating the ultrasonic sensor code with the motor control program, the robot stopped automatically when an object was detected within 10 cm, demonstrating basic collision-avoidance behavior. This experiment highlights how combining sensors with control algorithms allows robotic systems to interact with a respond to their environment. 

# Conclusion 

This laboratory exercise demonstrated how sensors, actuators, and control algorithms can be integrated to create a simple robotic system capable of responding to its environment. Using the RedBoard microcontroller and HC-SR04 ultrasonic sensor, the device was programmed to measure distance and transmit data, during which minor fluctuations in readings were observed due to the nature of ultrasonic sensing. The experiment also demonstrated that a motor driver can be persuaded to control the direction and speed of DC motors using PWM signals. 

By modifying the provided motor control program, the robot could move forward, backward, left, and right at multiple speeds. Testing showed that a minimum PWM value of 10 was required for the motors to overcome mechanical resistance and begin moving. After integrating the ultrasonic sensor with the motor control algorithm, the robot automatically stopped when an object was detected within 10 cm, demonstrating basic collision-avoidance behavior. Overall, this lab provided practical experience with sensor feedback, motor control, and embedded programming concepts that are fundamental to robotic and autonomous systems. 