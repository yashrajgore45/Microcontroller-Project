# Ultrasonic Radar and Sonar Detection System


# Description:-
This project combines the principles of ultrasonic sensing and radar scanning to detect and visualize obstacles in real time. Using an ultrasonic sensor mounted on a servo motor, the system scans the surroundings, measures the distance of objects, and displays them on a Processing-based radar interface.

# Components Used
- Arduino Nano
- HC-SR04 Ultrasonic Sensor
- Servo Motor
- Buzzer
- Jumper Wires

# Working Principle:-

The ultrasonic sensor measures distance using sound waves.
The servo motor rotates the sensor and data is displayed in radar format.

# Code

Arduino Code:

#include <Servo.h>

#define trigPin 9
#define echoPin 10
#define buzzer 8

Servo myServo;

long duration;
int distance;

void setup() {
  Serial.begin(9600);
  myServo.attach(3);          // Servo connected to D3
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  pinMode(buzzer, OUTPUT);

  Serial.println("================================");
  Serial.println("   Arduino Radar System Ready   ");
  Serial.println("================================");
}

void loop() {
  // Sweep servo from 0° to 180° (3x faster)
  for (int angle = 0; angle <= 180; angle++) {
    myServo.write(angle);
    delay(6);   // ⚡️ reduced from 15 → 5 (≈3× faster)
    distance = calculateDistance();
    
    Serial.print(angle);
    Serial.print(",");
    Serial.print(distance);
    Serial.print(".");
    Serial.println();

    // Buzzer alert if object is near (< 15 cm)
    if (distance <= 15) {
      digitalWrite(buzzer, HIGH);
      delay(15);  // faster buzzer response
    } else {
      digitalWrite(buzzer, LOW);
    }
  }

  // Sweep back from 180° to 0° (3x faster)
  for (int angle = 180; angle >= 0; angle--) {
    myServo.write(angle);
    delay(5);   // ⚡️ reduced from 15 → 5
    distance = calculateDistance();
    
    Serial.print(angle);
    Serial.print(",");
    Serial.print(distance);
    Serial.print(".");
    Serial.println();

    if (distance <= 15) {
      digitalWrite(buzzer, HIGH);
      delay(15);
    } else {
      digitalWrite(buzzer, LOW);
    }
  }
}

// Function to measure distance using ultrasonic sensor
int calculateDistance() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);

  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);
  distance = duration * 0.034 / 2;  // Convert to cm
  return distance;
}


Processing Code:

import processing.serial.*;   // Import serial library
Serial myPort;                // Create Serial object

String data = "";
int iAngle = 0, iDistance = 0;
String noObject = "Out of Range";
float pixsDistance;

void setup() {
  pixelDensity(1);   // Fix for high-DPI displays
  size(900, 500);    // Window size
  smooth();
  frameRate(30);

  // ⚠ Change the COM port below to match your Arduino port
  myPort = new Serial(this, "COM5", 9600);  // <-- Replace with your COM port
  myPort.bufferUntil('.');
}

void draw() {
  // background fade
  noStroke();
  fill(0, 10);
  rect(0, 0, width, height);

  fill(98, 245, 31);
  drawRadar();
  drawLine();
  drawObject();
  drawText();
}

void serialEvent(Serial p) {
  try {
    String inData = p.readStringUntil('.');
    if (inData == null) return;

    inData = trim(inData);
    inData = inData.replace(".", "");  // remove terminator

    if (!inData.contains(",")) return;  // safety check

    String[] parts = split(inData, ',');
    if (parts.length < 2) return;

    iAngle = int(trim(parts[0]));
    iDistance = int(trim(parts[1]));
  } 
  catch (Exception e) {
    println("⚠ Serial read error: " + e.getMessage());
  }
}

void drawRadar() {
  pushMatrix();
  translate(width/2, height - height*0.074);
  noFill();
  stroke(98, 245, 31);
  strokeWeight(2);

  float radarMax = min(width, height) * 0.95; // slightly bigger radar

  // Draw radar arcs
  for (int i = 1; i <= 4; i++) {
    float r = radarMax * (i * 0.25);
    arc(0, 0, r, r, PI, TWO_PI);
  }

  // Draw angle lines
  for (int a = 0; a <= 180; a += 30) {
    line(0, 0, -radarMax/2 * cos(radians(a)), -radarMax/2 * sin(radians(a)));
  }

  popMatrix();
}

void drawLine() {
  pushMatrix();
  strokeWeight(3);
  stroke(30, 250, 60);
  translate(width/2, height - height*0.074);

  float lineLen = min(width, height) * 0.8; // scaled a bit bigger
  line(0, 0, lineLen * cos(radians(iAngle)), -lineLen * sin(radians(iAngle)));
  popMatrix();
}

void drawObject() {
  if (iDistance >= 40) return;

  pushMatrix();
  translate(width/2, height - height*0.074);
  strokeWeight(9);
  stroke(255, 10, 10);

  float maxDist = min(width, height) * 0.8;
  pixsDistance = iDistance * (maxDist * 0.025);
  line(pixsDistance*cos(radians(iAngle)), -pixsDistance*sin(radians(iAngle)),
       maxDist * 0.7 * cos(radians(iAngle)), -maxDist * 0.7 * sin(radians(iAngle)));
  popMatrix();
}

void drawText() {
  // Top-left corner: Angle and Distance with brackets
  fill(98, 245, 31);
  textSize(22);
  textAlign(LEFT);
  text("Angle: (" + iAngle + ")", 20, 35);
  if (iDistance > 40) noObject = "Out of Range";
  else noObject = "In Range (" + iDistance + " cm)";
  text("Distance: " + noObject, 20, 65);

  // Top-center: Title
  textSize(26);
  textAlign(CENTER);
  text("Sonar System Detection", width/2, 30);

  // Bottom-left corner: Project name "YG"
  textSize(20);
  textAlign(LEFT);
  text("YG", 20, height - 20);

  // Bottom scale for radar distances
  textSize(16);
  text("10cm", width-width*0.3854, height-height*0.0833);
  text("20cm", width-width*0.281, height-height*0.0833);
  text("30cm", width-width*0.177, height-height*0.0833);
  text("40cm", width-width*0.0729, height-height*0.0833);
}


# Applications
- Obstacle detection
- Robotics
- Defense and surveillance systems
