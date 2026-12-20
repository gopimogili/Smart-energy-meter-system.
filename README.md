<img width="1261" height="861" alt="image" src="https://github.com/user-attachments/assets/5950b79b-71d8-43fa-8ecc-b016a9bd7739" /># Smart-energy-meter-system.
Smart meter to track and analyze power usage in real time

#include <Wire.h>
#include <LiquidCrystal_I2C.h>

LiquidCrystal_I2C lcd(0x27, 16, 2);

const int voltagePin = A0;
const int currentPin = A1;

const int greenLED = 8;
const int yellowLED = 9;
const int redLED = 10;

float voltage, current, power, energy = 0;

unsigned long previousTime;

void setup() {
  Serial.begin(9600);

  lcd.init();
  lcd.backlight();

  pinMode(greenLED, OUTPUT);
  pinMode(yellowLED, OUTPUT);
  pinMode(redLED, OUTPUT);

  lcd.setCursor(0, 0);
  lcd.print("SMART ENERGY");
  lcd.setCursor(0, 1);
  lcd.print("METER STARTING");

  delay(2000);
  lcd.clear();

  previousTime = millis();
}

void loop() {
  int vRaw = analogRead(voltagePin);
  int iRaw = analogRead(currentPin);

  voltage = (vRaw / 1023.0) * 250.0;
  current = (iRaw / 1023.0) * 10.0;

  power = voltage * current;

  unsigned long now = millis();
  float elapsedHours = (now - previousTime) / 3600000.0;

  energy += power * elapsedHours;
  previousTime = now;

  // LED indication
  digitalWrite(greenLED, LOW);
  digitalWrite(yellowLED, LOW);
  digitalWrite(redLED, LOW);

  if (power < 500) {
    digitalWrite(greenLED, HIGH);
  }
  else if (power < 1500) {
    digitalWrite(yellowLED, HIGH);
  }
  else {
    digitalWrite(redLED, HIGH);
  }

  // LCD display
  lcd.setCursor(0, 0);
  lcd.print("V:");
  lcd.print(voltage, 0);
  lcd.print(" I:");
  lcd.print(current, 1);
  lcd.print("A  ");

  lcd.setCursor(0, 1);
  lcd.print("P:");
  lcd.print(power, 0);
  lcd.print("W E:");
  lcd.print(energy, 2);
  lcd.print(" ");

  // Serial Monitor
  Serial.print("Voltage: ");
  Serial.print(voltage);
  Serial.print(" V | Current: ");
  Serial.print(current);
  Serial.print(" A | Power: ");
  Serial.print(power);
  Serial.print(" W | Energy: ");
  Serial.print(energy);
  Serial.println(" Wh");

  delay(1000);
}

