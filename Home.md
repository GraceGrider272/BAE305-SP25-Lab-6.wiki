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
 
The RedBoard was connected to the motor driver and two motors as shown in the lab manual (**photo**) wiring diagram. The base motor control code provided by SparkFun was first uploaded to verify that both motors were wired correctly and capable of moving in both directions. 

After verifying the wiring, the code was modified so that commands could be sent through the Serial Monitor to control the robot’s movement. The commands allowed the robot to move forward, backward, left, or right. These speeds were implemented using different PWM values applied to the motor driver speed control pins. 


The program was tested by sending commands through the serial interface and observing the resulting motion of the motors. 


## Collision Avoidance Programming

The final step of the lab required integrating the ultrasonic sensor code with the motor control program so that the motors would automatically stop when an object was detected within 10 cm of the robot. After the scheduled lab session, the distance sensing code was successfully integrated with the motor control, algorithm. The program continuously monitors the distance measured by the ultrasonic sensor and automatically stops the motors when an object is detected closer than 10 cm. This functionality was tested after implementation to confirm that the robot stops when approaching an obstacle again through the serial interface. 

### Provided Code 

* Ultrasonic sensor distance measurement code (Part 1)
* SparkFun motor driver control code (Part 2 base program)


# Results 

## Ultrasonic Sensor Distance Measurement 

The ultrasonic sensor was successfully programmed to measure and transmit distance values through the Arduino serial monitor. When tested with a ruler, the sensor consistently reported distance measurements that were close to the physical distance between the sensor and the object. 

During testing, the sensor demonstrated a resolution of approximately 0.1 mm, allowing it to detect very small changes in position. To evaluate the precision of the sensor, an object was first placed approximately 9.14 mm from the sensor. The object was then moved approximately 1 mm, and the measured distance increased to approximately 10.17 mm. These results confirmed that the sensor could detect small changes in distance. 

Although the sensor showed high resolution, some minor fluctuations in the reading were observed. Even when the object remained completely stationary, the measured distance increased aliens occasionally oscillated by approximately +/- 0.1 mm. This behavior measurements depend on the timing of sound waves, which can be slightly affected by environmental conditions and signal noise. 

## Motor Driver and Motor Movement 

After connecting the TB6612FNG motor driver and two DC motors, the base motor control program was uploaded to the RedBorad to verify the wiring configuration. Both motors resounded correctly the control signals and were able to rotate in both forward and reverse directions. 

The modified program allowed the motors to operate at three different speeds: slow, medium, and fast, which were implemented using different PWM values. During testing, the motors successfully responded to serial commands that controlled both direction and speed of the robot. 

Through experimentation, it was determined that the minimum speed value required for the motos to begin moving forward was 30. Speed values below this threshold were insufficient to overcome the mechanical resistance and friction of the motors. 

The robot was also tested for directional movement. Commands sent through the serial monitor successfully caused the robot to: 

* move forward 
* move backwards 
* turn right 
* turn left 

These tests confirmed that the motor diver and control code were functioning as intended. 

## Collision Avoidance Functionality

After integrating the ultrasonic sensor code with the motor control program, the robot was able to use distance measurements to prevent collisions. The program continuously monitored the measured distance and automatically stopped the motors when an object was detected within 10 cm of the robot. 

Testing showed that the robot successfully stopped when approaching an obstacle placed in front of the sensor. This demonstrated that the sensor data could be effectively used as input to control the robot’s motion and create a basic obstacle avoidance behavior. 

### Modified Motor Control and Collision Avoidance Code

The base SparkFun motor control program was modified by out team to allow the robot to move at three different speeds (slow, medium, fast) using serial commands. Additional modifications were made to integrate the ultrasonic sensor readings with the motor control logic so that 