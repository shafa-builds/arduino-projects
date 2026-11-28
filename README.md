# Arduino Projects

Hi! I'm Shafa, learning electronics and coding by building.

## Featured Project: Smart Glasses for Visually Impaired

An assistive device using Arduino Uno + HC-SR04 ultrasonic sensor.
When an object is close in front, the buzzer beeps faster to warn the user.

### Components
- Arduino Uno R3
- HC-SR04 Ultrasonic Sensor
- Buzzer
- Mini Breadboard
- Jumper Wires
- Battery Holder 4x AA
- Glasses Frame

### How It Works
1. HC-SR04 measures distance in front of the glasses
2. Arduino Uno reads the distance with formula: distance = duration * 0.034 / 2
3. If distance < 40cm, buzzer sounds continuously
4. If distance 40 - 100cm, buzzer beeps slowly
5. If distance > 100cm, buzzer is silent

### Wiring
- HC-SR04 VCC -> Arduino 5V
- HC-SR04 GND -> Arduino GND
- HC-SR04 Trig -> Arduino D9
- HC-SR04 Echo -> Arduino D10
- Buzzer (+) -> Arduino D4
- Buzzer (-) -> Arduino GND

### Demo
In my demo video, when my hand is far, the buzzer is silent.
When my hand is close, the buzzer beeps continuously.

### Code
See smart_glasses.ino file in this repo.

### What I Learned
- How to read ultrasonic sensor
- How to use if logic in Arduino
- How to assemble electronic components on glasses frame

More projects coming soon!
