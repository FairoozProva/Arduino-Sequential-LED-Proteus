# 🤖 Arduino Multi-LED Sequential Blinking Simulation

A foundational embedded systems project demonstrating microcontroller I/O peripheral manipulation, delay sequencing, and circuit simulation. This project interfaces an Arduino Uno R3 with a bank of 5 animated LEDs via a current-limiting resistor network, simulated entirely within the Proteus environment.

## 🎯 Objectives
* Familiarize with microcontroller architectures, memory structures, and I/O registers.
* Program digital output pins using the Arduino IDE to control electronic hardware components.
* Simulate, debug, and validate hardware wiring layouts and software logic digitally prior to physical prototyping.

## 🛠️ Tech Stack & Components
* **Development Environment:** Arduino IDE (v1.8.19)
* **Simulation Software:** Proteus Design Suite (v8.13)
* **Hardware Components (Simulated):**
  * Arduino Uno R3 (ATmega328P Microcontroller)
  * 5x Animated LEDs (Yellow, Red, Green, Blue)
  * 5x 220Ω Current-Limiting Resistors
  * Common Ground Terminal

---

## ⚡ Circuit Schematics & Simulation

### 1. Circuit Design (ISIS Layout)
The digital pins `2, 3, 4, 5, 6` of the Arduino Uno are connected through individual 220Ω resistors to protect the custom-colored LEDs, which tie into a unified ground rail.

<img width="872" height="503" alt="image" src="https://github.com/user-attachments/assets/174777d4-4229-4d7f-b58c-951cbee7e553" />


### 2. Simulation Execution
When running, the compilation generates a `.hex` file which is mapped into the simulated ATmega328P IC[cite: 2]. The software executes a sequential ping-pong animation (chaser loop) running across the array[cite: 2].

<img width="947" height="510" alt="image" src="https://github.com/user-attachments/assets/0d986566-70b1-4f4b-87c0-96c9efe810dd" />
<img width="870" height="510" alt="image" src="https://github.com/user-attachments/assets/684f578a-c13c-4684-999e-fc6142410a3e" />
<img width="884" height="511" alt="image" src="https://github.com/user-attachments/assets/cb41af4f-00c8-4abf-baca-bb8a18cefa11" />
<img width="946" height="563" alt="image" src="https://github.com/user-attachments/assets/be66f9cb-4cc0-4f2f-a04c-a7e091d7037d" />
<img width="857" height="519" alt="image" src="https://github.com/user-attachments/assets/31d9c10a-ef0a-48c8-9ce2-7eddcf02ddaa" />




