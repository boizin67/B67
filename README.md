#include <Servo.h>

Servo boom_gate;

int TRIG_PIN = 10;
int ECHO_PIN = 9;

int RED_LED = 4;
int GREEN_LED = 2;
int MIDDLE_LED = 3; // NEW LED

long duration;
int distance;

void setup()
{
  boom_gate.attach(8);
  
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  
  pinMode(RED_LED, OUTPUT);
  pinMode(GREEN_LED, OUTPUT);
  pinMode(MIDDLE_LED, OUTPUT);
  
  // Start with gate closed
  boom_gate.write(0);
  digitalWrite(RED_LED, HIGH);
  digitalWrite(GREEN_LED, LOW);
  digitalWrite(MIDDLE_LED, LOW);
}

void loop()
{
  // Trigger ultrasonic sensor
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  duration = pulseIn(ECHO_PIN, HIGH);
  distance = (duration / 2) / 29.1;

  // Object detected
  if (distance < 150 && distance > 0)
  {
    // Flash middle LED twice BEFORE opening
    for(int i = 0; i < 2; i++) {
      digitalWrite(MIDDLE_LED, HIGH);
      delay(300);
      digitalWrite(MIDDLE_LED, LOW);
      delay(300);
    }

    // Open gate
    boom_gate.write(90);
    digitalWrite(GREEN_LED, HIGH);
    digitalWrite(RED_LED, LOW);

    // Wait for object to pass + extra 5 seconds
    delay(5000);

    // Close gate
    boom_gate.write(0);
    digitalWrite(RED_LED, HIGH);
    digitalWrite(GREEN_LED, LOW);
  }
}
