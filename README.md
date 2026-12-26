# Micromouse — Maze Master Competition

An autonomous maze-solving robot developed for the **Maze Master** robotics competition. Powered by an **STM32F103C8 (Blue Pill)** microcontroller, custom-built analog IR sensor arrays, and high-torque N20 gear motors.

---

## Hardware Architecture

| Component | Specification |
| :--- | :--- |
| **Microcontroller** | STM32F103C8T6 ("Blue Pill" — ARM Cortex-M3) |
| **Programmer** | ST-Link V2 (SWD Interface) |
| **Sensors** | Custom veroboard-soldered Analog IR Sensors (IR LEDs + Phototransistors, 100Ω & 10kΩ–20kΩ resistors) |
| **Actuators** | N20 Micro Metal Gear Motors |
| **Motor Driver** | *(e.g., TB6612FNG / L298N — update with your driver)* |
| **PCB Design** | Custom layout designed in **EasyEDA** |
| **Chassis** | Custom lightweight compact frame |

---

## Software & Tools

* **Firmware Language:** C / C++
* **IDE:** STM32CubeIDE
* **PCB CAD:** EasyEDA
* **Debugging & Flashing:** ST-Link V2 via STM32CubeProgrammer / STM32CubeIDE

---

## Core Features

- **Analog IR Wall Detection:** Reads real-time ADC values from the front, left, and right IR sensors to detect maze walls and maintain center alignment.
- **PID Wall Following:** Keeps the robot centered inside the maze corridor while minimizing oscillation at high speed.
- **Maze-Solving Algorithm:** *(Update with your active algorithm, e.g., Flood Fill / Left-Hand / Right-Hand Rule)* for autonomous exploration and shortest-path navigation.
- **Custom Sensor & PCB Integration:** Dedicated voltage dividers and compact routing designed for minimal weight and clean wiring.

---

## Repository Structure

```text
micromouse-maze-master/
├── Firmware/           # STM32CubeIDE C/C++ project source files
├── Hardware/
│   ├── PCB/            # EasyEDA schematics and Gerber files
│   └── Sensors/        # Custom IR sensor circuit diagrams & layouts
├── Media/              # Build photos, testing videos, and demos
└── README.md
