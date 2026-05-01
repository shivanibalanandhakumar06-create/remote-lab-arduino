# Reconfigurable Analog Remote Laboratory using Digital Twin

> 🚀 A remote laboratory system enabling real-time control of analog circuits using IoT, embedded systems, and digital twin technology.

---

## 📌 Overview
This project implements a Remote Laboratory System that allows students to perform real-time analog circuit experiments from remote locations using actual hardware.

The system integrates a **digital twin interface** with physical lab equipment, enabling users to control circuit parameters and observe real-time outputs without being physically present in the lab.

---

## 🎯 Key Features
- 🌐 Remote access to real hardware experiments  
- 🔁 Real-time synchronization between user input and hardware  
- ⚙️ Stepper motor-based automatic resistance tuning  
- 📟 Live monitoring using web interface and CRO feed  
- 🔌 USB-based student kit for local input control  
- ☁️ Cloud communication using MQTT protocol  

---

## 🧠 System Architecture
The system consists of two main modules:

### 1️⃣ Student Kit
- ESP32 + Potentiometer  
- Connected via USB to user laptop  
- Provides real-time resistance input  

### 2️⃣ Laboratory Kit
- ESP32 + Stepper Motor + 555 Timer Circuit  
- Connected to cloud (HiveMQ)  
- Executes experiment physically and sends output  

---

## ⚙️ Working Principle
1. User adjusts potentiometer in Student Kit  
2. Resistance value is read using ADC  
3. Data is sent via cloud (MQTT)  
4. Lab kit receives value and rotates stepper motor  
5. Physical circuit updates resistance  
6. Output waveform is generated (555 Timer)  
7. Result is streamed back to user  

---

## 🔬 Experiments Implemented
- ✔️ Common Emitter Amplifier (Phase 1)  
- ✔️ Astable Multivibrator using 555 Timer (Phase 2)  

---

## 📐 Key Formula (Astable Multivibrator)

:contentReference[oaicite:0]{index=0}

- Frequency varies with resistance and capacitance  
- Controlled remotely using motor-driven potentiometer  

---

## 🛠️ Technologies Used

### Hardware
- ESP32 Microcontroller  
- 28BYJ-48 Stepper Motor  
- ULN2003 Driver  
- Potentiometer  
- NE555 Timer IC  
- OV7670 Camera  

### Software
- Arduino IDE  
- KiCad (PCB Design)  
- LTSpice (Simulation)  
- MQTT Protocol  
- Firebase  
- Web Serial API (JavaScript)  

---

## 🌍 Applications
- Remote engineering laboratories  
- Online education platforms  
- IoT-based control systems  
- Virtual-to-physical experimentation  

---

## 📊 Results & Performance
- Achieved **<3% error** in resistance tuning  
- Real-time response latency < 200 ms  
- Stable remote operation across long distances  

---

## 🌱 Impact
- Reduces need for multiple lab setups  
- Enables access from anywhere  
- Supports sustainable and scalable education  

---

## 📌 Project Status
🚧 Ongoing – enhancements in progress  
📌 Code and full implementation will be uploaded soon  

---

## 👩‍💻 Author
**Shivani B**
