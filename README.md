#  🌫️ Air Quality Measurement Device

Hello everyone! Let me introduce my arduino project

![Ref Image](./images/Picture2.png)

## Project description

This project represents an air quality monitoring device built using an Arduino Mega 2560 development board.
The system constantly measures key environmental parameters such as:

- 🌡️ Temperature and humidity

- 🌫️ Fine air particles (dust, pollen)

- ☠️ Polluting gas concentration (PPM)

The device includes a buzzer alarm system that alerts the user when critical pollution levels are detected.
All measurements are displayed on a 16x2 LCD screen, and users can switch between display modes using a button.

## Components

- [x] Arduino Mega 2560	
- [x] DSM501A (Fine particle (dust/pollen) sensor)
- MQ-135 (Air quality sensor)
- DHT22	(Temperature and humidity sensor)
- Active buzzer	
- LCD 16x2 (blue)
- Push button
- 2× 10kΩ potentiometers
- Breadboard + jumper wires

## Electrical scheme

![Ref Image](./electrical_scheme/electrical.png)

## 💡 Functionality

The LCD screen displays three types of data, which can be switched using the control button.

### 🔹 Type 1 – Pollen concentration

| Range | Display message |
|--------|-----------------|
| < 1,000 | **Clean** |
| < 10,000 | **Good** |
| < 40,000 | **Acceptable** |
| < 80,000 | **Heavy** |
| > 80,000 | **Hazard** |

### 🔹 Type 2 – Temperature and Humidity
Temp: [value] °C

Humidity: [value] %

### 🔹 Type 3 – Polluting Gas Concentration

Air: [value] ppm


## 🔔 Alarm System

The buzzer automatically activates when the system detects high levels of pollutants, regardless of the display mode.

| Condition | Buzzer behavior |
|------------|----------------|
| Pollen > 40,000 | 1s ON / 1s OFF ×5 |
| Pollen > 80,000 | 2s ON / 2s OFF ×5 |
| PPM > 150 | 5s continuous ON |

---

## 🔧 Adjustments and Controls

- **LCD contrast** can be adjusted using the potentiometer located to the right of the screen.  
- The **push button** near the LCD switches between display modes.

## 🧩 Build Stages

1. **Prototype creation**  
   All components were first connected on a breadboard for testing and programming.  
   The Arduino Mega board was programmed using **Arduino IDE**.

2. **Material preparation**  
   Assembly materials included **wood glue** and a **soldering iron with tin**.

3. **Final assembly**  
   All sensors, wires, and the LCD display were mounted according to the **electrical schematic**.