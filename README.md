# 🧪 water pH sensor using Arduino 

A simple and accurate pH monitoring system built using:

- Arduino Uno
- Analog pH Sensor Module
- 16x2 I2C LCD Display

This project measures the pH value of liquids and displays the result on both:

- LCD Display
- Serial Monitor

The system uses averaging and filtering techniques to reduce sensor noise and improve accuracy.

---

# 🚀 Features

✅ Real-time pH Monitoring  
✅ LCD Display Output  
✅ Serial Monitor Output  
✅ Noise Reduction using Averaging  
✅ Simple Calibration System  
✅ Beginner-Friendly Electronics Project  
✅ Low-Cost Water Quality Monitor  

---

# 🛠 Hardware Used

| Component | Quantity |
|---|---|
| Arduino Uno | 1 |
| Analog pH Sensor Module | 1 |
| pH Electrode Probe | 1 |
| 16x2 I2C LCD | 1 |
| Jumper Wires | Few |

---

# 🔌 Wiring

## pH Sensor → Arduino Uno

| pH Module Pin | Arduino Pin |
|---|---|
| VCC | 5V |
| GND | GND |
| AO | A0 |

---

## I2C LCD → Arduino Uno

| LCD Pin | Arduino Pin |
|---|---|
| SDA | A4 |
| SCL | A5 |
| VCC | 5V |
| GND | GND |

---

# 📚 Required Library

Install from Arduino Library Manager:

- LiquidCrystal I2C

Recommended library:

```text
LiquidCrystal I2C by Frank de Brabander
```

---

# ⚙ Working Principle

1. pH sensor reads analog voltage
2. Arduino collects multiple samples
3. Samples are filtered and averaged
4. Voltage converts into pH value
5. Result displayed on LCD

---

# 📊 pH Formula

The sensor converts voltage into pH using:

0

Where:

- `V` = Sensor output voltage
- `C` = Calibration constant

---

# 🔧 Noise Reduction Method

The code:

- Takes 10 analog readings
- Sorts the values
- Removes highest and lowest readings
- Averages middle 6 values

This improves reading stability.

---

# 🖥 LCD Output

Example:

```text
pH Value: 7.02
```

---

# 📈 pH Scale

| pH Value | Type |
|---|---|
| 0 – 6 | Acidic |
| 7 | Neutral |
| 8 – 14 | Basic / Alkaline |

---

# 🧪 Calibration

Adjust this value in code:

```cpp
float calibration_value = 21.34;
```

until readings match a known pH solution.

Recommended calibration solutions:

- pH 4
- pH 7
- pH 10

---

# 🌊 Applications

- Water quality monitoring
- Hydroponics systems
- Aquarium monitoring
- Soil testing
- Laboratory projects
- Smart agriculture

---

# ⚠ Important Notes

- Keep pH probe clean
- Do not let probe dry out
- Calibrate regularly
- Avoid touching probe tip

---

# 🔥 Future Improvements

- Add WiFi monitoring
- Add IoT dashboard
- Add data logging
- Add automatic calibration
- Add temperature compensation
- Add mobile app

---

# 👨‍💻 Author

**Hussain**

GitHub: `@shkhussain17`

---

# 📄 License

This project is open-source and free to use.