Digital Hourglass Using Arduino UNO and LEDs

Introduction

The Digital Hourglass is an Arduino-based project that demonstrates time measurement using LEDs.

Components Required

- Arduino UNO
- LEDs
- Breadboard
- Jumper Wires
- USB Cable

Working Principle

The Arduino UNO controls the LEDs according to a programmed time sequence. The LEDs indicate the passing of time, similar to a traditional sand hourglass.

Project Video
https://youtube.com/shorts/XgH-r6xjaig?si=KfwX2StzT-aSUuFd

Code
const int upperLEDs[] = {2, 3, 4};
const int lowerLEDs[] = {5, 6, 7};

const int buttonPin = 8;
const int totalLEDs = 3;

unsigned long previousTime = 0;
const unsigned long interval = 5000;

int stepCount = 0;

bool lastButtonState = HIGH;

void setup() {
  for (int i = 0; i < totalLEDs; i++) {
    pinMode(upperLEDs[i], OUTPUT);
    pinMode(lowerLEDs[i], OUTPUT);
  }

  pinMode(buttonPin, INPUT_PULLUP);

  resetHourglass();
}

void loop() {
  // Push button detection
  bool buttonState = digitalRead(buttonPin);

  if (lastButtonState == HIGH && buttonState == LOW) {
    delay(30);

    if (digitalRead(buttonPin) == LOW) {
      resetHourglass();
    }
  }

  lastButtonState = digitalRead(buttonPin);

  // Move the digital sand every 5 seconds
  if (millis() - previousTime >= interval) {
    previousTime = millis();

    if (stepCount < totalLEDs) {
      digitalWrite(upperLEDs[stepCount], LOW);
      digitalWrite(lowerLEDs[stepCount], HIGH);

      stepCount++;
    }

    // Restart automatically after all LEDs have moved
    if (stepCount >= totalLEDs) {
      delay(1000);  // Wait 1 second

      resetHourglass();
    }
  }
}

// Reset the hourglass
void resetHourglass() {
  for (int i = 0; i < totalLEDs; i++) {
    digitalWrite(upperLEDs[i], HIGH);
    digitalWrite(lowerLEDs[i], LOW);
  }

  stepCount = 0;
  previousTime = millis();
  lastButtonState = digitalRead(buttonPin);
}

Applications

- Time management
- Educational demonstrations
- Embedded Systems learning

Conclusion

This project helps us understand Arduino programming and basic embedded system concepts.