#  Lab 6 - Moving with Purpose: Semsing and Mobility   
### Lab Members: Katelyn Grider - Logen Dykes 
### Submission: 3/9/26
***

# Introduction:

This laboratory exercise introduced the use of sensors and actuators in an Arduino-based robotic system. The objective of the lad was to learn how an ultrasonic sensor can measure distance and how a motor driver can control the motion of two motors. The experiment also demonstrated how sensor data can guide robot behavior and prevent collisions. 

In the first part of the lab, an HC-SR04 ultrasonic sensor was connected to the RedBoard and programmed to measure distance and transmit the values through serial communication. The sensor was tested using a ruler to evaluate its resolution and precision. In the second part, a motor driver and two motors were connected and programmed to move the robot forward, backward, left, and right at different speeds using serial commands. The integration of the distance sensor with the motor control code to stop the robot when an object was closer than 10 cm was planned but not completed during the lab session. 

# Methods/Test:

## Hardware Setup

The experiment was performed using a RedBoard microcontroller from the SparkFun Inventor's Kit, an HC-SR04 ultrasonic distance sensor, a TB6612FNG motor driver, and two DC motors. The RedBoard was connected to a computer running the Arduino IDE for programming and serial communication. 

In part 1, the ultrasonic sensor was connected to the RedBoard following the wiring diagram provided in the lab manual. The sensor includes four pins: VCC, GND, Trig, and Echo. The Trig and Echo pins were connected to digital pins on the RedBoard to allow the Arduino to trigger the ultrasonic pulse and measure the return signal used to calculate distance. 

In part 2, the connections for the ultrasonic sensors were moved to digital pins 7 and 6. The motor driver (TB6612FNG) was then connected between the RedBoard and two DC motors. The mother's driver allows the Arduino to control both the speed and direction of the motors using PWM signals and directional control pins. Each motor was connected to a channel on the motor driver, allowing independent control of the robot's left and right wheels. 

### Part 1 - Ultrasonic Distance Measurement 

The Arduino IDE was used to program the RedBoard to measure distance using the HC-SR04 ultrasonic sensor. The program generated a short trigger pulse that caused the sensor to emit an ultrasonic sound wave. The time required for the echo signal to return was measured using the pulseIn() function. The distance was then calculated using the speed-of-sound relationship. 

The calculated distance values were printed to the Serial Monitor to observe the sensor output in real time. A ruler was used to place an object at known distances from the sensor in order to evaluate the sensor's resolution and precision. 

### Part 2 - Motor Control 
 