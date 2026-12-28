# Mini Project
#include <Servo.h>
#include <SoftwareSerial.h>

// HC-05 Bluetooth
SoftwareSerial bluetooth(2, 3);

// Four servos
Servo baseServo;
Servo shoulderServo;
Servo elbowServo;
Servo gripperServo;

// Servo pins
const int BASE_PIN = 4;
const int SHOULDER_PIN = 5;
const int ELBOW_PIN = 6;
const int GRIPPER_PIN = 8;

// Current positions
int baseAngle = 90;
int shoulderAngle = 90;
int elbowAngle = 90;

// Movement steps
const int STEP = 2;
const int ELBOW_STEP = 5;

// Base limits
const int BASE_MIN = 10;
const int BASE_MAX = 170;

// Shoulder limits
const int SHOULDER_MIN = 20;
const int SHOULDER_MAX = 150;

// Elbow limits
const int ELBOW_MIN = 30;
const int ELBOW_MAX = 150;

// Gripper positions
const int GRIPPER_OPEN = 70;
const int GRIPPER_CLOSE = 20;

// Setup
void setup() {

Serial.begin(9600);
bluetooth.begin(9600);

baseServo.attach(BASE_PIN);
shoulderServo.attach(SHOULDER_PIN);
elbowServo.attach(ELBOW_PIN);
gripperServo.attach(GRIPPER_PIN);

// Initial positions
baseServo.write(baseAngle);
shoulderServo.write(shoulderAngle);
elbowServo.write(elbowAngle);
gripperServo.write(GRIPPER_CLOSE);

Serial.println("Pick and Place Arm Ready");
}

// Base movement
void moveBase(int change) {

baseAngle = constrain(
baseAngle + change,
BASE_MIN,
BASE_MAX
);

baseServo.write(baseAngle);
}

// Shoulder movement
void moveShoulder(int change) {

shoulderAngle = constrain(
shoulderAngle + change,
SHOULDER_MIN,
SHOULDER_MAX
);

shoulderServo.write(shoulderAngle);
}

// Elbow gradual movement
void moveElbow(int change) {

elbowAngle = constrain(
elbowAngle + change,
ELBOW_MIN,
ELBOW_MAX
);

elbowServo.write(elbowAngle);
}

// Bluetooth command handling
void processCommand(char command) {

switch (command) {

// Joystick UP  
case '2':  
  moveShoulder(STEP);  
  Serial.println("Shoulder UP");  
  break;  

// Joystick DOWN  
case '1':  
  moveShoulder(-STEP);  
  Serial.println("Shoulder DOWN");  
  break;  

// Joystick RIGHT  
case '3':  
  moveBase(STEP);  
  Serial.println("Base RIGHT");  
  break;  

// Joystick LEFT  
case '4':  
  moveBase(-STEP);  
  Serial.println("Base LEFT");  
  break;  

// Joystick RELEASE  
case 'S':  
  Serial.println("Position Hold");  
  break;  

// Button A: Elbow UP gradually  
case 'A':  
  moveElbow(ELBOW_STEP);  
  Serial.println("Elbow UP");  
  break;  

// Button B: Elbow DOWN gradually  
case 'B':  
  moveElbow(-ELBOW_STEP);  
  Serial.println("Elbow DOWN");  
  break;  

// Button C: Gripper FULL OPEN  
case 'C':  
  gripperServo.write(GRIPPER_OPEN);  
  Serial.println("Gripper OPEN");  
  break;  

// Button D: Gripper FULL CLOSE  
case 'D':  
  gripperServo.write(GRIPPER_CLOSE);  
  Serial.println("Gripper CLOSE");  
  break;

}
}

// Main loop
void loop() {

// Bluetooth commands
while (bluetooth.available()) {

char command = bluetooth.read();  

if (command == '1' ||  
    command == '2' ||  
    command == '3' ||  
    command == '4' ||  
    command == 'S' ||  
    command == 'A' ||  
    command == 'B' ||  
    command == 'C' ||  
    command == 'D') {  

  processCommand(command);  
}

}

// Serial monitor testing
while (Serial.available()) {

char command = Serial.read();  

if (command == '1' ||  
    command == '2' ||  
    command == '3' ||  
    command == '4' ||  
    command == 'S' ||  
    command == 'A' ||  
    command == 'B' ||  
    command == 'C' ||  
    command == 'D') {  

  processCommand(command);  
}

}
}
