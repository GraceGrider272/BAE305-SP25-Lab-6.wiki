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

<figure> 

![sound sensor ](https://github.com/user-attachments/assets/64c72ea8-86b7-43b3-8ed4-c9442e6445f2)
*Figure 1: Wired RedBoard circuit showing the Ultrasonic Sensor*
 

In part 2, the connections for the ultrasonic sensors were moved to digital pins 7 and 6. The motor driver (TB6612FNG) was then connected between the RedBoard and two DC motors. The mother's driver allows the Arduino to control both the speed and direction of the motors using PWM signals and directional control pins. Each motor was connected to a channel on the motor driver, allowing independent control of the robot's left and right wheels. 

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
 
The RedBoard was connected to the motor driver and two motors as shown in the lab manual wiring diagram. The base motor control code provided by SparkFun was first uploaded to verify that both motors were wired correctly and could move in both directions. 

After verifying the wiring, the code was modified to allow commands to be sent through the Serial Monitor to control the robot’s movement. The commands allowed the robot to move forward, backward, left, or right. These speeds were achieved by applying different PWM values to the motor driver's speed control pins. 


The program was tested by sending commands via the serial interface and observing the resulting motor motion. 


## Collision Avoidance Programming

The final step of the lab required integrating the ultrasonic sensor code with the motor control program so that the motors would automatically stop when an object was detected within 10 cm of the robot. After the scheduled lab session, the distance-sensing code was successfully integrated into the motor-control algorithm. The program continuously monitors the distance measured by the ultrasonic sensor and automatically stops the motors when an object is detected closer than 10 cm. This functionality was tested after implementation to confirm that the robot stops when approaching an obstacle again through the serial interface. 

### Provided Code 

* Ultrasonic sensor distance measurement code (Part 1)
* SparkFun motor driver control code (Part 2 base program)


# Results 

## Ultrasonic Sensor Distance Measurement 

The ultrasonic sensor was successfully programmed to measure and transmit distance values through the Arduino serial monitor. When tested with a ruler, the sensor consistently reported distances close to the actual distance between the sensor and the object. 

<figure>

![measure distance](https://github.com/user-attachments/assets/25040178-b714-47c1-8737-54cd663efd79)
*Figure 2: Example measurement of a stationary object with a ruler*

During testing, the sensor demonstrated the ability to detect small changes in position. To evaluate the sensor's precision, an object was first placed 9.14 cm from the sensor. The object was then moved 1 cm, and the measured distance increased to 10.17 cm. These results confirmed that the sensor could detect small changes in distance. 

Figure 3 shows a sample of the distance measurements recorded in the Arduino serial monitor during testing. Even when the object remained stationary, the measured distance values fluctuated slightly between 4.24 and 4.34 cm, corresponding to a variation of 0.10 cm (1 mm). These fluctuations occur because the measurement depends on the timing of sound waves, which can be slightly affected by environmental conditions and signal noise. 

<figure>

![measure vaues ](https://github.com/user-attachments/assets/d6abbd78-abb9-43fb-a66e-763df36ebef3)
*Figure 3: Serial monitor output showing repeated ultrasonic distance measurements* 

## Motor Driver and Motor Movement 

After connecting the TB6612FNG motor driver and two DC motors, the base motor control program was uploaded to the RedBoard to verify the wiring configuration. Both motors received the control signals correctly and rotated in both forward and reverse directions. 

The modified program allowed the motors to operate at three speeds: slow, medium, and fast, each implemented with a different PWM value. During testing, the motors successfully responded to serial commands that controlled both the robot's direction and speed. 

Through experimentation, it was determined that the minimum speed value required for the motos to begin moving forward was 30. Speed values below this threshold were insufficient to overcome the mechanical resistance and friction of the motors. 

The robot was also tested for directional movement. Commands sent through the serial monitor successfully caused the robot to: 

* move forward 
* move backwards 
* turn right 
* turn left 

These tests confirmed that the motor driver and control code were functioning as intended. 

## Collision Avoidance Functionality

After integrating the ultrasonic sensor code into the motor control program, the robot used distance measurements to prevent collisions. The program continuously monitored the measured distance and automatically stopped the motors when an object was detected within 10 cm of the robot. 

Testing showed that the robot successfully stopped when approaching an obstacle placed in front of the sensor. This demonstrated that the sensor data could be effectively used as input to control the robot’s motion and to create a basic obstacle-avoidance behavior. 

### Modified Motor Control and Collision Avoidance Code

Our team modified the base SparkFun motor control program to enable the robot to move at three speeds (slow, medium, fast) via serial commands. Additional modifications were made to integrate the ultrasonic sensor readings with the motor control logic so that the robot would automatically stop when an object was detected within 10 cm. 

The modified program interprets erial commands that specify both the friction of motion and the desired speed level. PWM values corresponding to slow, medium, and fast speeds are applied to the motor driver pins. The ultrasononic sensor continuously measures the distance to objects in front of the robot, and when the measured distance is less than 10 cm, the program overrides the motion command and stops both motors. 

**Add modified code** 

# Discussion

The results of this experiment demonstrate how sensor measurements can be integrated with actuator control to create a simple robotic system capable of responding to its surroundings. The ultrasonic sensor successfully measured distances and transmitted the values through serial communication. Testing showed that the sensing system had a resolution of 0.1 cm, allowing it to detect small changes in object position. However, minor oscillations of about +/- 0.1 cm were observed even when the object remained stationary. These fluctuations are expected because ultrasonic sensors rely on the travel time of sound waves, which can be affected by signal noise and environmental conditions. 

Testing of the motor driver and DC motors showed that the motors could be controlled in multiple directions and at different speeds using PWM signals. During experimentation, it was determined that the minimum speed required for the motors to begin moving forward was 30, since lower PWM values were not sufficient to overcome mechanical resistance. After integrating the ultrasonic sensor code with the motor control program, the robot stopped automatically when an object was detected within 10 cm, demonstrating basic collision-avoidance behavior. This experiment highlights how combining sensors with control algorithms allows robotic systems to interact with a respnd to their environment. 

# Conclusion 

This laboratory exercise demonstrated how sensors, actuators, and control algorithms can be integrated to create a simple robotic system capable of responding to its environment. Using the RedBoard microcontroller and HC-SR04 ultrasonic sensor, the device was programmed to measure distance and transmit data, during which minor fluctuations in readings were observed due to the nature of ultrasonic sensing. The experiment also demonstrated that a motor driver can be persuaded to control the direction and speed of DC motors using PWM signals. 

By modifying the provided motor control program, the robot could move forward, backward, left, and right at multiple speeds. Testing showed that a minimum PWM value of 10 was required for the motors to overcome mechanical resistance and begin moving. After integrating the ltrasonic sensor with the motor control algorithm, the robot automatically stopped when an object was detected within 10 cm, demonstrating basic collision-avoidance behavior. Overall, this lab provided practical experience with sensor feedback, motor control, and embedded programming concepts that are fundamental to robotic and autonomous systems. 