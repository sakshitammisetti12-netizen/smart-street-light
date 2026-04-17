# 🌃 Smart Street Light System (Tinkercad)

## 📌 Overview

This project simulates a smart street lighting system using Arduino in Tinkercad. The system automatically turns ON the street light in darkness and turns it OFF during daylight, helping to save energy.

## ⚙️ Components Used

* Arduino Uno
* LED
* Resistor (220Ω, 10kΩ)
* Phototransistor (Ambient Light Sensor)
* Breadboard

## 🔌 Working Principle

The light sensor detects ambient light intensity and sends analog values to the Arduino. Based on a predefined threshold, the Arduino controls the LED:

* Low light → LED ON
* High light → LED OFF

## 💻 Code

The Arduino reads analog input from the sensor and compares it with a threshold value to control the LED.


## 🚀 Future Improvements

* Add PIR motion sensor for smart detection
* Use multiple LEDs for real street simulation
* Implement brightness control using PWM

  Tinkercad link:
https://www.tinkercad.com/things/fVh3XqNl89U-fantastic-rottis

## 🎯 Conclusion

This project demonstrates how automation can reduce power consumption using simple sensors and microcontrollers.
