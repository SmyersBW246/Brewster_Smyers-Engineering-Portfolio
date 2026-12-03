---
shortTitle: Line-Following Robot
category: Robotics & controls
order: 11
featured: false
hero: /images/robot-side.webp
role: ECEG 205 lab group. Assembly, sensor mount, Arduino code and potentiometer speed tuning
period: Fall 2026 · Completed
tools:
- Arduino Uno (C++)
- Pololu QTR-8 reflectance array
- TB6612 motor driver
- LDR + potentiometer (analog inputs)
- CAD + 3D printing
facts:
- value: 8 sensors
  label: Infrared reflectance array that finds the line
- value: 4 weeks
  label: Build, sense, then follow the line with a speed knob and light sensor
- value: 0 to 250
  label: Motor speed (PWM) set live with a potentiometer knob
figures:
- src: /images/robot-top.webp
  alt: Top view of the red line-following robot showing the Arduino shield, the blue TB6612 motor driver board, four black potentiometer knobs and a light-dependent resistor.
  caption: Top view. The TB6612 motor driver (blue board), the potentiometers and the light-dependent resistor (LDR) added in Week 4.
- src: /images/robot-front-sensor.webp
  alt: Front view of the robot showing the QTR-8 reflectance sensor strip held in a black 3D-printed bracket, with a rainbow ribbon cable running up to the shield.
  caption: Front view. The QTR-8 sensor strip in its 3D-printed bracket, with the ribbon cable running up to the Arduino.
courses:
- eceg-205
title: Line-Following Robot
summary: Over four weekly labs in ECEG 205, we took a kit robot from a bare chassis to one that steers itself along a taped line with eight infrared sensors. The final version adds a speed knob and a light sensor that stops it when the room goes dark.
status: Completed
concept: false
heroAlt: Side view of the finished line-following robot on a lab table, with its red aluminum chassis, Arduino stack, rear drive wheel and the sensor strip mounted at the front.
heroCaption: The finished robot, November 2026. Drive wheels at the back, Arduino and battery in the middle, sensor strip at the front.
---

## Problem

A line-following robot drives along dark tape on a light floor with no one steering it. Eight infrared sensors under its nose measure how much light bounces back: the floor reflects a lot, the tape very little. When the line moves off center, the robot turns to bring it back, many times a second. The project ran over four weekly labs in ECEG 205 (Electrical and Computer Engineering Fundamentals), each adding one layer.

## My role

This was a lab group project. I worked on all four stages: assembling the robot, designing the 3D-printed sensor mount, writing the Arduino code and tuning its speed with a potentiometer.

## What I built

### Week 1: Drive

The kit has a red aluminum chassis, two DC gear motors, a TB6612 motor driver and an Arduino Uno. I wrote four direction functions. Each sets a speed (PWM, 0 to 255) and a direction for each motor, and turns come from running the two wheels at different speeds. I also designed and printed a bracket that holds the sensor strip 3 to 6 mm off the floor, square to the direction of travel.

### Week 2: Sense

Each sensor returns a time from 0 to 2,500 µs, and tape reads higher than floor. We measured the floor and three kinds of tape and picked a threshold between them. Each sensor $i$ (0 to 7) that reads above the threshold adds a weight $2i+1$, and the line position is the average weight minus 8:

$$c = \frac{1}{n}\sum_{\text{sensors on tape}} (2i+1) - 8$$

where $n$ is the number of sensors on tape. $c$ runs from $-7$ to $+7$, and $0$ means the line is centered.

Weeks 3 and 4 share one final sketch, because Week 4 built directly on the Week 3 code. Each week had its own goal, so they are described separately below.

### Week 3: Follow the line

**Goal:** combine the Week 1 motor code and the Week 2 sensor code into one program and get the robot to complete the track on its own.

The loop reads the strip, turns toward the line when $c$ is off center and drives straight when it is centered, holding each command for a short drive time before reading again. If no sensor or all eight see tape, the robot stops, because it has lost the line or is looking off a table edge.

**Testing and adjusting.** The lab gave five parameters to tune: the line-detection threshold, the speed, the off-wheel turning ratio, the off-wheel direction and the drive time. We changed one at a time, ran the robot on the track, watched where it wandered off the line or lost it completely, and adjusted again until it finished reliably. The final values were:

| Parameter | Final value | What it changes |
|---|---|---|
| Threshold | 1500 (up from 1000 in Week 2) | How dark a reading must be to count as tape |
| Speed | set by the knob in Week 4 (100 in code) | PWM sent to the drive wheels |
| Turning ratio | 0 | Inner wheel stops, so the robot turns in place around that wheel |
| Off-wheel direction | forward | Direction of the inner wheel during a turn |
| Drive time | 50 ms | How long each command runs before the next sensor read |

We also tried a double turn for when the line was far off center ($|c| > 5$). It did not help, so it is left commented out in the final code.

### Week 4: Add a speed knob and a light sensor

**Goal:** design a small application on top of the working line follower by adding new inputs.

The potentiometer sets speed live, $v = \text{reading} \times 250/1023$. Turning that knob, not editing code, was how we tuned speed for the speed extra credit. A light-dependent resistor (LDR) works as a lights-out switch: when its voltage passes 4.0 V the room is dark, and the robot stops.

## Evidence

- **Photos.** Three photos of the finished robot (November 2026) show the sensor bracket, the motor driver, the potentiometers and the LDR.
- **Code.** Three Arduino sketches below: Week 1, Week 2 and the final sketch for Weeks 3 and 4.
- **Lab check-offs.** Weekly demos for the professor or TA: driving in four directions, printing sensor data, finding the line, following the track and running the application.

### Code

Click a week to read its sketch, or [download all three](../../documents/Robot_Arduino_Code.zip) as Arduino IDE folders. Each starts from the lab's template; the `runMotor` function is adapted from a Maker's Digest TB6612 tutorial, as credited in the code.

<details class="code-panel">
<summary><span>Week 1</span> Motor basics: four direction functions</summary>

```cpp
// Initializatons
int PWMA = 11;
int Ain1 = 12;
int Ain2 = 13;
int PWMB = 10;
int Bin1 = A4;
int Bin2 = A5;
double velocity = 100;
double turnRatio = 0;
bool offWheel = 1;


// Edit here

//********************************************//
// Setup function

void setup() {
  pinMode(PWMA, OUTPUT);
  pinMode(Ain1, OUTPUT);
  pinMode(Ain2, OUTPUT);
  pinMode(PWMB, OUTPUT);
  pinMode(Bin1, OUTPUT);
  pinMode(Bin2, OUTPUT);
  Serial.begin(9600);

}

//********************************************//
// Loop function

void loop() {
  forward(100);
  delay(1000);
  backward(100);
  delay(1000);
  turnRight(100);
  delay(1000);
  turnLeft(100);
  delay(1000);

}

//********************************************//
// Motor functions

// The direction functions send commands to
// the motor driver in the following format:
// runMotor(*which motor*, *how fast*, *what direction*);
//
// Motor A is 1, Motor B is 0
//
// Speed is how fast out of 250
//
// turnRatio is the speed of the off-wheel in compasiron to
// the turning wheel
//
// turnWheel is the direction of the off-wheel, forward for
// wide turns, backward for sharp turns
//
// Forward is 1, Backward is 0


// Motor A forward at full speed, Motor B backward at quarter speed
void turnLeft(int spd) {
  runMotor(1, spd, 1);
  runMotor(0, spd*turnRatio, offWheel);
}

// Motor A backward at quarter speed, Motor B forward at full speed
void turnRight(int spd) {
  runMotor(1, spd*turnRatio, offWheel);
  runMotor(0, spd, 1);
}

// Both Motors forward at full speed
void forward(int spd) {
  runMotor(1, spd, 1);
  runMotor(0, spd, 1);
}

// Both Motors backward at full speed
void backward(int spd) {
  runMotor(0, spd, 0);
  runMotor(1, spd, 0);
}





// The runMotor function writes the motor, direction, and
// speed information to the motor driver

void runMotor(int motor, int spd, int dir) {
  boolean dirPin1 = LOW;
  boolean dirPin2 = HIGH;

  if(dir == 1) {
    dirPin1 = HIGH;
    dirPin2 = LOW;
  }

  if(motor == 1) {
    analogWrite(PWMA, spd);
    digitalWrite(Ain1, dirPin1);
    digitalWrite(Ain2, dirPin2);
  } else {
    analogWrite(PWMB, spd);
    digitalWrite(Bin1, dirPin1);
    digitalWrite(Bin2, dirPin2);
  }
}

// Credit to: Maker's Digest
// This code for the TB6612 Motor Driver is an adapted version of the tutorial from Maker's Digest on how to use said motor driver
// Their full tutorial can be found here: https://github.com/makersdigest/T06-TB6612FNG-Motor-Controller
```

</details>

<details class="code-panel">
<summary><span>Week 2</span> Detecting the line: threshold and line position</summary>

```cpp
// Include the QTR Sensor Library and load as reflect_snsr

#include <QTRSensors.h>

QTRSensors reflect_snsr;


//********************************************//
// Initializatons for various sensor value arrays

// Number of sensors on the strip
const uint8_t sensorCount = 8;

// An array for the raw sensor data
uint16_t sensorValues[sensorCount];

// An array for the position of the sensor
uint16_t sensorPosition[sensorCount];

// Initializations for some variables that will be used later
int lineCount;
int linePosition = 0;

// Assign threshold for line detection
int threshold = 1000;

// Initialize variable which marks the center of the line
int center;


//********************************************//
// Setup function

void setup() {

  // Configure the sensors as pins 2-9 (1 and 0 don't work because they are used for serial)
  reflect_snsr.setTypeRC();
  reflect_snsr.setSensorPins((const uint8_t[]){2, 3, 4, 5, 6, 7, 8, 9}, sensorCount);

  // Start the serial interface
  Serial.begin(9600);
}

//********************************************//
// Loop function

void loop() {

  // edit here for steps 19-23
  reflect_snsr.read(sensorValues);

  for(int i = 0; i < sensorCount; i++)
  {
    Serial.println(sensorValues[i]);
  }
  Serial.println("\n\n");
  //********************************************//
  // Reset the position and count for the new read
  linePosition = 0;
  lineCount = 0;


  // Multiply the resulting array elements by 2 times the position of the
  // corresponding sensor plus one (odd numbers 1-15) if the value is above
  // the threshold, otherwise set the array element to zero
  for (int i = 0; i < sensorCount; i++) {
    if (sensorValues[i] >= threshold) {
      sensorPosition[i] = (2*i) + 1;
      lineCount = lineCount + 1;
    } else {
      sensorPosition[i] = 0;
    }

    // Start to take the average by adding the values
    linePosition = linePosition + sensorPosition[i];
  }


  // Finish taking the average. If any sensors see the line, divide the position
  // by the number of lines to get the center. This test is just in case no
  // sensors see it, which would otherwise have the robot try to divide by zero
  if (!(lineCount==0)) {
    linePosition = linePosition/lineCount;
  }


  // To make zero the center of the line, we subtract 8
  center = linePosition-8;

  // Print where the line is
  Serial.println(center);
  Serial.println(" "); Serial.println(" ");  //********************************************//

  delay(500);
}
```

</details>

<details class="code-panel">
<summary><span>Weeks 3 &amp; 4</span> Final: line following, speed knob and lights-out stop</summary>

```cpp
// Include the QTR Sensor Library and load as reflect_snsr

#include <QTRSensors.h>

QTRSensors reflect_snsr;


//********************************************//
// Initializatons for various sensor value arrays

// Number of sensors on the strip
const uint8_t sensorCount = 8;

// An array for the raw sensor data
uint16_t sensorValues[sensorCount];

// An array for the position of the sensor
uint16_t sensorPosition[sensorCount];

// Initializations for some variables that will be used later
int lineCount;
int linePosition = 0;

// Assign threshold for line detection
int threshold = 1500;

// Initialize variable which marks the center of the line
int center;


// Initializatons
int PWMA = 11;
int Ain1 = 12;
int Ain2 = 13;
int PWMB = 10;
int Bin1 = A4;
int Bin2 = A5;
int potentch = A0;
int LDR = A1;
double velo = 100;
double turnRatio = 0;
bool offWheel = 1;
int driveTime = 50;




void setup() {
  pinMode(PWMA, OUTPUT);
  pinMode(Ain1, OUTPUT);
  pinMode(Ain2, OUTPUT);
  pinMode(PWMB, OUTPUT);
  pinMode(Bin1, OUTPUT);
  pinMode(Bin2, OUTPUT);
  pinMode(potentch, INPUT);
  pinMode(LDR, INPUT);
  // Configure the sensors as pins 2-9 (1 and 0 don't work because they are used for serial)
  reflect_snsr.setTypeRC();
  reflect_snsr.setSensorPins((const uint8_t[]){2, 3, 4, 5, 6, 7, 8, 9}, sensorCount);
  Serial.begin(9600);
}

void loop()
{

  Serial.println("The reading of the Potentiometer is: ");
  Serial.println(analogRead(potentch));
  Serial.println("\n\n");

  velo = analogRead(potentch)*(250.0/1023.0);
  Serial.println("The adjusted speed of the Robot is: ");
  Serial.println(velo);

  int ldrVal = analogRead(LDR);
  float volt = ldrVal * (5.0/1023.0);

  reflect_snsr.read(sensorValues);

  for(int i = 0; i < sensorCount; i++)
  {
    Serial.println(sensorValues[i]);
  }
  Serial.println("\n\n");
  //********************************************//
  // Reset the position and count for the new read
  linePosition = 0;
  lineCount = 0;


  // Multiply the resulting array elements by 2 times the position of the
  // corresponding sensor plus one (odd numbers 1-15) if the value is above
  // the threshold, otherwise set the array element to zero
  for (int i = 0; i < sensorCount; i++)
  {
    if (sensorValues[i] >= threshold)
    {
      sensorPosition[i] = (2*i) + 1;
      lineCount = lineCount + 1;
    }
    else
    {
      sensorPosition[i] = 0;
    }

    // Start to take the average by adding the values
    linePosition = linePosition + sensorPosition[i];
  }


  // Finish taking the average. If any sensors see the line, divide the position
  // by the number of lines to get the center. This test is just in case no
  // sensors see it, which would otherwise have the robot try to divide by zero
  if (!(lineCount==0))
  {
    linePosition = linePosition/lineCount;
  }


  // To make zero the center of the line, we subtract 8
  center = linePosition-8;

  // Print where the line is
  Serial.println(center);
  Serial.println(" "); Serial.println(" ");  //********************************************//

  // Test whether none of the sensors see the line (not on the line or threshold
  // too high) or whether all of the sensors see the line (wrong way on the line
  // or, more likely, the robot is looking off the edge of a table). For both of
  // these cases, stop moving
  //
  // This is the auto-break system

  //Serial.println(lineCount);
  //Serial.println(linePosition);
  Serial.println("The center of the sensor val reads: ");
  Serial.println(center);


  if ((lineCount == 8) or (lineCount == 0) or (volt > 4.0))
  {
    forward(0);
    if(volt > 4.0)
    {
      Serial.println("The lights are off, the Robot is not Moving.\n");
    }
  }
  else if (!(linePosition == 0))
  {
    if (center > 0)
    {

      // if(center > 5)
      // {
      //   turnLeft(velo);
      //   delay(driveTime);
      //   turnLeft(velo);
      //   delay(driveTime);
      //   forward(velo);
      //   delay(driveTime);
      // }
      turnLeft(velo);

      delay(driveTime);

      forward(velo);
    }
    else if (center < 0)
    {

      // if(center < -5)
      // {
      //   turnRight(velo);
      //   delay(driveTime);
      //   turnRight(velo);
      //   delay(driveTime);
      //   forward(velo);
      //   delay(driveTime);
      // }

      turnRight(velo);

      delay(driveTime);

      forward(velo);
    }
    else
    {

      forward(velo);

      delay(driveTime);

      forward(velo);
    }
  }
}



void turnLeft(int spd)
{
  runMotor(1, spd, 1);
  runMotor(0, spd*turnRatio, offWheel);
}

// Motor A backward at quarter speed, Motor B forward at full speed
void turnRight(int spd)
{
  runMotor(1, spd*turnRatio, offWheel);
  runMotor(0, spd, 1);
}

// Both Motors forward at full speed
void forward(int spd)
{
  runMotor(1, spd, 1);
  runMotor(0, spd, 1);
}

// Both Motors backward at full speed
void backward(int spd)
{
  runMotor(0, spd, 0);
  runMotor(1, spd, 0);
}

// The runMotor function writes the motor, direction, and
// speed information to the motor driver

void runMotor(int motor, int spd, int dir)
{
  boolean dirPin1 = LOW;
  boolean dirPin2 = HIGH;

  if(dir == 1) {
    dirPin1 = HIGH;
    dirPin2 = LOW;
  }

  if(motor == 1) {
    analogWrite(PWMA, spd);
    digitalWrite(Ain1, dirPin1);
    digitalWrite(Ain2, dirPin2);
  } else {
    analogWrite(PWMB, spd);
    digitalWrite(Bin1, dirPin1);
    digitalWrite(Bin2, dirPin2);
  }
}
```

</details>

## Status

Completed in November 2026.

### Reflection

Before this project, voltage dividers, MOSFETs and DC motors were lecture topics I could solve on paper. On the robot they became things I had to get right for it to move. The potentiometer and the LDR are both read as voltage dividers, which is why the code can turn a knob position into a speed and a dark room into a stop. The TB6612 driver made the MOSFET and motor lectures concrete: a PWM number from the Arduino becomes an average voltage across the motor, and that sets how fast the wheel turns.

The sensors changed how I think about measurement. The QTR-8 does not "see" a line; it reports how long a capacitor takes to discharge, and everything after that is a choice we made. The threshold that worked on the bench in Week 2 (1000) was not the one that worked on the track, and we had to raise it to 1500 before the robot stopped losing the line. That taught me that a sensor value means nothing until you test it in the conditions where it will be used.

The hardest part was tuning. With five parameters that all affect each other, changing several at once made it impossible to tell what helped. Changing one at a time and running the track after each change was slower, but it was the only way we could tell what actually worked. My first Week 3 draft code was messy, and rewriting it cleanly made the later changes much easier. Some ideas, like the double turn for sharp corrections, made sense in code but did not help on the track, so we dropped them.

As a mechanical engineer, this connects most to my design work. I designed and 3D printed the sensor bracket, and its 3 to 6 mm height above the floor directly affects the sensor readings, so the mechanical and electrical sides could not be designed separately. The same test-one-change-at-a-time habit applies to my other projects, like tuning prints and machining. It also made me more interested in mechatronics, where mechanical parts, sensors and code have to work together.

If I could improve the project, I would add a simple proportional controller so the robot turns harder the farther it is off the line, instead of the same fixed turn every time. That would likely be faster and smoother than tuning a fixed drive time. The most valuable part for me was seeing a full loop from sensor to code to motor work on a real device, and learning to debug it one variable at a time.
