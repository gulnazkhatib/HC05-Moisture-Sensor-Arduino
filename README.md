# HC05 Moisture Sensor with Arduino

## Complete Setup Guide

### Required Components
1. Arduino Board (e.g., Arduino Uno)
2. HC05 Bluetooth Module
3. Moisture Sensor
4. DC Motor (for soil insertion/extraction)
5. Motor Driver (e.g., L298N)
6. Jumper Wires
7. Breadboard
8. Power Supply (for the motor)

### Circuit Diagram
![](link-to-your-circuit-diagram)

### Wiring Instructions
1. **Moisture Sensor:** Connect the sensor's VCC to Arduino's 5V, GND to Arduino's GND, and the signal pin to an analog pin (e.g., A0).
2. **HC05 Bluetooth Module:** Connect VCC to 5V, GND to GND, TX to RX and RX to TX of Arduino.
3. **DC Motor:** Connect the motor to the motor driver.
4. **Motor Driver:** Connect the control pins of the motor driver to Arduino digital pins (e.g., D3 for motor forward, D4 for motor reverse).
5. **Power Supply:** Ensure that the motor driver is powered appropriately according to your DC motor's specifications.

### Code Instructions
```cpp
#include <SoftwareSerial.h>

SoftwareSerial BTSerial(10, 11); // RX | TX
int moistureSensorPin = A0;
int motorPin1 = 3;
int motorPin2 = 4;

void setup() {
  BTSerial.begin(9600);
  pinMode(motorPin1, OUTPUT);
  pinMode(motorPin2, OUTPUT);
}

void loop() {
  int moistureValue = analogRead(moistureSensorPin);
  BTSerial.println(moistureValue);
  if (moistureValue < threshold) {
    digitalWrite(motorPin1, HIGH);
    digitalWrite(motorPin2, LOW);
  } else {
    digitalWrite(motorPin1, LOW);
    digitalWrite(motorPin2, LOW);
  }
  delay(1000);
}
```  

### System Testing
1. Upload the code to the Arduino.
2. Monitor the moisture values through the Bluetooth Serial.
3. Ensure that the motor operates based on the moisture levels detected.

### Additional Resources
- [Arduino Documentation](https://www.arduino.cc/en/Reference/HomePage)
- [HC05 Bluetooth Module Guide](https://www.electronicwings.com/nrf/hc-05-bluetooth-module)
- [Moisture Sensor Information](https://www.electronicwings.com/nrf/moisture-sensor)

### Conclusion
This setup allows for automatic soil moisture monitoring and the ability to insert or extract soil using a DC motor, enhancing the capabilities of your soil management system.

---