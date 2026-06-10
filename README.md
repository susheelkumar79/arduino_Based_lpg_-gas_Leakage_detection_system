# arduino_Based_lpg_-gas_Leakage_detection_system
Arduino-based LPG gas leakage detection system using MQ-2 sensor, buzzer, relay, and automatic gas regulator cut-off mechanism for enhanced safety.
# Arduino-Based LPG Gas Leakage Detection with Auto Cut-Off Regulator

## Project Overview:-

This project is an Arduino-based LPG Gas Leakage Detection System designed to improve safety in homes and industrial environments. The system uses an MQ-2 gas sensor to continuously monitor LPG gas concentration. When gas leakage is detected, the system activates a buzzer alarm, starts an exhaust fan through a relay module, and can automatically shut off the gas regulator. A silence button is also provided to temporarily mute the alarm without disabling safety functions.

## Features:-

* Real-time LPG gas monitoring
* MQ-2 gas sensor integration
* Warning and danger level detection
* Audible buzzer alarm
* Automatic exhaust fan control using relay
* Auto cut-off regulator support
* Alarm silence button
* Serial monitor gas value display
* Low-cost and reliable safety solution

## Components Required:-

* Arduino Uno
* MQ-2 Gas Sensor
* Relay Module
* Buzzer
* Push Button
* Servo Motor (Optional for Auto Cut-Off)
* Breadboard
* Jumper Wires
* 5V Power Supply

## Circuit Connections:-

| Component   | Arduino Pin |
| ----------- | ----------- |
| MQ-2 AO     | A0          |
| Relay IN    | D6          |
| Buzzer      | D7          |
| Push Button | D2          |
| MQ-2 VCC    | 5V          |
| MQ-2 GND    | GND         |

## Working Principle:-

1. MQ-2 sensor continuously measures gas concentration.
2. Arduino reads the sensor value.
3. If gas level exceeds the warning threshold, the buzzer beeps intermittently.
4. If gas level exceeds the danger threshold, the buzzer sounds continuously and the exhaust fan is activated through the relay.
5. The silence button temporarily mutes the alarm for 60 seconds.
6. The system continues monitoring until gas levels return to normal.

## Arduino Code:-

```cpp
const int sensorPin = A0;
const int buttonPin = 2;
const int buzzerPin = 7;
const int relayPin = 6;

int warningThreshold = 200;
int dangerThreshold = 350;

unsigned long silenceStart = 0;
const unsigned long SILENCE_DURATION = 60000UL;

unsigned long lastBeep = 0;
bool buzzerState = false;

void setup() {
  Serial.begin(9600);

  pinMode(buttonPin, INPUT_PULLUP);
  pinMode(buzzerPin, OUTPUT);
  pinMode(relayPin, OUTPUT);

  digitalWrite(buzzerPin, LOW);
  digitalWrite(relayPin, LOW);

  Serial.println("Gas detector starting...");
  delay(2000);
}

void loop() {

  int sensorValue = analogRead(sensorPin);

  if (digitalRead(buttonPin) == LOW) {
    silenceStart = millis();
    Serial.println("Alarm Silenced for 60 seconds");
    delay(300);
  }

  bool isSilenced =
      (millis() - silenceStart) < SILENCE_DURATION;

  Serial.print("Gas Value: ");
  Serial.println(sensorValue);

  if (sensorValue < warningThreshold) {

    digitalWrite(relayPin, LOW);
    digitalWrite(buzzerPin, LOW);

  } else if (sensorValue >= warningThreshold &&
             sensorValue < dangerThreshold) {

    digitalWrite(relayPin, LOW);

    if (!isSilenced) {

      if (millis() - lastBeep > 500) {
        buzzerState = !buzzerState;
        digitalWrite(buzzerPin, buzzerState);
        lastBeep = millis();
      }

    } else {
      digitalWrite(buzzerPin, LOW);
    }

  } else {

    digitalWrite(relayPin, HIGH);

    if (!isSilenced) {
      digitalWrite(buzzerPin, HIGH);
    } else {
      digitalWrite(buzzerPin, LOW);
    }
  }

  delay(200);
}
```

## Applications:-

* Domestic Kitchens
* LPG Storage Areas
* Restaurants and Hotels
* Laboratories
* Industrial Safety Systems

## Future Enhancements:-

* GSM-based SMS Alerts
* IoT Cloud Monitoring
* Mobile App Integration
* Fire Detection Integration
* Automatic Emergency Notification System

## Author

Susheel kumar

B.Tech – Electronics and Communication Engineering
