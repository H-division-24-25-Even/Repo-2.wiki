#include <Keypad.h>

// Motor pins
#define DIR_PIN 8
#define PWM_PIN 9

// IR sensor pins
#define IR1 A0
#define IR2 A1

// Floor logic
int currentFloor = 0;
int targetFloor = 0;
bool moving = false;

// Keypad setup
const byte ROWS = 4;
const byte COLS = 4;
char keys[ROWS][COLS] = {
  {'1','2','3','A'},
  {'4','5','6','B'},
  {'7','8','9','C'},
  {'*','0','#','D'}
};
byte rowPins[ROWS] = {22, 24, 26, 28};
byte colPins[COLS] = {30, 32, 34, 36};

Keypad keypad = Keypad(makeKeymap(keys), rowPins, colPins, ROWS, COLS);

void setup() {
  Serial.begin(9600);
  pinMode(DIR_PIN, OUTPUT);
  pinMode(PWM_PIN, OUTPUT);
  pinMode(IR1, INPUT);
  pinMode(IR2, INPUT);
  stopMotor();
  Serial.println("Ready. Select floor (1-5).");
}

void loop() {
  char key = keypad.getKey();

  if (key && key >= '1' && key <= '5') {
    targetFloor = key - '1'; // floors are 0-indexed
    Serial.print("Target floor selected: ");
    Serial.println(targetFloor + 1);

    moveToFloor(targetFloor);
  }
}

void moveToFloor(int floor) {
  if (floor == currentFloor) {
    Serial.println("Already at selected floor.");
    return;
  }

  bool goingUp = floor > currentFloor;
  digitalWrite(DIR_PIN, goingUp ? HIGH : LOW);
  analogWrite(PWM_PIN, 200); // Run motor

  int floorsToMove = abs(floor - currentFloor);
  int sensorTriggers = 0;
  bool lastState1 = digitalRead(IR1);
  bool lastState2 = digitalRead(IR2);

  Serial.println(goingUp ? "Moving Up" : "Moving Down");

  while (sensorTriggers < floorsToMove) {
    bool currentState1 = digitalRead(IR1);
    bool currentState2 = digitalRead(IR2);

    // Check for falling edge (beam break)
    if (lastState1 == HIGH && currentState1 == LOW) {
      sensorTriggers++;
      Serial.print("Sensor 1 triggered. Count: ");
      Serial.println(sensorTriggers);
      delay(300); // prevent multiple counts
    }

    if (lastState2 == HIGH && currentState2 == LOW) {
      sensorTriggers++;
      Serial.print("Sensor 2 triggered. Count: ");
      Serial.println(sensorTriggers);
      delay(300);
    }

    lastState1 = currentState1;
    lastState2 = currentState2;
  }

  stopMotor();
  currentFloor = floor;
  Serial.print("Arrived at floor ");
  Serial.println(currentFloor + 1);
}

void stopMotor() {
  analogWrite(PWM_PIN, 0);
}