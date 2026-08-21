**Arduino-Based LPG Gas Leakage Detection System**
__________________________________________________
An Arduino-based project that detects LPG gas leakage using an MQ-2 gas sensor.
When the gas level increases above a set limit, the system gives an alarm and can turn on an exhaust fan using a relay. 
A servo motor can also be added for automatic gas regulator cut-off.

**Project Overview**
_____________________
The main purpose of this project is to provide an early warning when LPG gas leakage is detected.
The MQ-2 sensor checks the gas level continuously and sends the sensor value to the Arduino Uno. 
Based on the gas value, the system works in three conditions:

## Normal Level: No alarm and exhaust fan remains OFF.
## Warning Level: Buzzer gives an intermittent sound.
## Danger Level: Buzzer stays ON and the exhaust fan is switched ON through the relay.


**Main Features**
___________________
Detects LPG gas leakage using MQ-2 sensor
Shows gas sensor value on Serial Monitor
Warning and danger level detection
Buzzer alert
Automatic exhaust fan control
Relay-based switching
Alarm silence button
Servo motor support for gas regulator cut-off
Simple and low-cost design
Components Used
Arduino Uno
MQ-2 Gas Sensor
1-Channel Relay Module
Buzzer
Push Button
Servo Motor (for auto cut-off)
Breadboard
Jumper Wires
5V Power Supply

**Pin Connections**
___________________
Component	Arduino Pin
MQ-2 AO	A0
Relay IN	D6
Buzzer	D7
Push Button	D2
MQ-2 VCC	5V
MQ-2 GND	GND


**How It Works**
_________________
The MQ-2 sensor continuously senses the gas present in the surrounding air.
Arduino Uno reads the analog value from the sensor through pin A0.
The sensor value is compared with the warning and danger limits.
If the value is below the warning limit, the system stays in normal condition.
If the value reaches the warning level, the buzzer starts beeping.
If the value reaches the danger level, the buzzer turns ON continuously and the relay activates the exhaust fan.
The push button can be pressed to mute the buzzer for 60 seconds.
The Arduino keeps monitoring the gas level even when the alarm is muted.
Gas Level Logic
Gas Sensor Value	Condition	Buzzer	Relay
Below 200	Normal	OFF
200–349	Warning	Beeping	OFF
350 or above	Danger	ON	ON

Note: ##These values are example thresholds for the project. MQ-2 readings depend on the sensor, environment and calibration, so the threshold values may need to be adjusted during testing.

**Arduino Code**
_________________
int sensorPin = A0;
int buttonPin = 2;
int buzzerPin = 7;
int relayPin = 6;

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

  } 
  else if (sensorValue >= warningThreshold &&
           sensorValue < dangerThreshold) {

    digitalWrite(relayPin, LOW);

    if (!isSilenced) {

      if (millis() - lastBeep > 500) {
        buzzerState = !buzzerState;
        digitalWrite(buzzerPin, buzzerState);
        lastBeep = millis();
      }

    } 
    else {
      digitalWrite(buzzerPin, LOW);
    }

  } 
  else {

    digitalWrite(relayPin, HIGH);

    if (!isSilenced) {
      digitalWrite(buzzerPin, HIGH);
    } 
    else {
      digitalWrite(buzzerPin, LOW);
    }
  }

  delay(200);
}

**Project Applications**
________________________

This project can be used as a basic gas leakage warning system for:

Home kitchens
Restaurants
Hotels
LPG storage areas
Small laboratories
Industrial areas
Future Improvements

**The project can be improved by adding**
_____________________________________________

GSM module for SMS alerts
ESP32/ESP8266 for IoT monitoring
Mobile application
Gas level data logging
Fire/flame sensor
Automatic emergency notification
Servo-based automatic regulator cut-off
Cloud-based monitoring

<img width="1448" height="1086" alt="PICTUER" src="https://github.com/user-attachments/assets/7d74ee7c-002f-4ecb-9d1e-c979de43bc65" />




**Author**

Susheel Kumar
B.Tech:– Electronics and Communication Engineering
