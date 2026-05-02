# 🌱 Soil Moisture Indicator

## 📌 Overview

This project uses a **soil moisture sensor** to monitor the water content in soil and indicate its condition using two LEDs:

* 🔴 **Red LED ON** → Soil is **dry** (needs watering)
* 🟢 **Green LED ON** → Soil is **moist** (sufficient water)

The sensor value is also printed to the Serial Monitor for real-time monitoring.

---

## 🧰 Components Required

* Arduino board (Uno, Nano, etc.)
* Soil moisture sensor (analog output)
* 1 × Red LED
* 1 × Green LED
* 2 × Resistors (220Ω–330Ω)
* Breadboard and jumper wires

---

## 🔌 Pin Configuration

| Component        | Arduino Pin |
| ---------------- | ----------- |
| Soil Sensor (AO) | A0          |
| Red LED          | 8           |
| Green LED        | 9           |

---

## ⚙️ How It Works

1. The soil moisture sensor outputs an analog value:

   * **Lower values** → Dry soil
   * **Higher values** → Wet soil

2. Arduino reads this value using:

   ```cpp
   analogRead(A0);
   ```

3. The value is compared with a threshold (`300`):

   * **< 300 → Dry soil → Red LED ON**
   * **≥ 300 → Wet soil → Green LED ON**

4. The sensor value is printed every second for monitoring and calibration.

---

## 💻 Code

```cpp id="1y0m6j"
const int redPin = 8;
const int greenPin = 9;
const int thresh = 300;
int sensor;

void setup()
{
  pinMode(redPin, OUTPUT);
  pinMode(greenPin, OUTPUT);
  Serial.begin(9600);
}

void loop()
{
  sensor = analogRead(A0);
  Serial.println(sensor);

  if(sensor < thresh){
    digitalWrite(redPin, HIGH);   // Dry soil
    digitalWrite(greenPin, LOW);
  }
  else{
    digitalWrite(greenPin, HIGH); // Wet soil
    digitalWrite(redPin, LOW);
  }

  delay(1000);
}
```

---

## 🧪 Calibration (Important)

Soil sensors vary a lot, so you **should calibrate**:

1. Insert sensor into **dry soil** → note value
2. Insert sensor into **wet soil** → note value
3. Set threshold somewhere in between:

   ```cpp
   const int thresh = YOUR_VALUE;
   ```

💡 Example:

* Dry: ~250
* Wet: ~700
* Threshold: ~400–500

---

## ⚠️ Notes

* Do **not leave the sensor powered continuously** → it can corrode quickly
* Use resistors with LEDs to prevent damage
* Values may fluctuate depending on soil type and environment

---

## 🚀 Future Improvements

* Add automatic watering system (relay + pump)
* Display moisture level on LCD/OLED
* Send data to IoT platforms (Blynk, ThingSpeak)
* Use capacitive soil sensor (more durable)

---

## 📄 License

Free to use for educational and hobby projects.
