<div align="center">

# 🌾 Smart Field AI
### Intelligent Fertilizer Mixer & Irrigation Control System

<table>
<tr>
<td width="60%">
<img src="images/dashboard-ui.png"/>
</td>

<td width="40%">
<img src="images/accurate-connections.png"/>
</td>
</tr>
</table>

<br>

![ESP8266](https://img.shields.io/badge/ESP8266-IoT-blue?style=for-the-badge)
![Arduino](https://img.shields.io/badge/Arduino-Embedded-green?style=for-the-badge)
![Smart Farming](https://img.shields.io/badge/AI-Smart%20Agriculture-orange?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Working-success?style=for-the-badge)

</div>

---

# 🚀 Overview

Smart Field AI is an advanced AI-powered smart agriculture system designed to automate:

- 🌱 Smart Irrigation
- 💧 Water Pump Control
- 🧪 Fertilizer Mixing
- 📊 Real-Time Monitoring
- 📡 IoT Dashboard Control

The system intelligently manages irrigation and fertilizer distribution using live sensor data and automated control logic.

---

# ✨ Features

<table>
<tr>
<td>✅ Soil Moisture Monitoring</td>
<td>✅ Automatic Irrigation</td>
</tr>

<tr>
<td>✅ Fertilizer Mixing Control</td>
<td>✅ Real-Time Dashboard</td>
</tr>

<tr>
<td>✅ Tank Level Monitoring</td>
<td>✅ AUTO / MANUAL Modes</td>
</tr>

<tr>
<td>✅ Wireless IoT Control</td>
<td>✅ Smart Pump Automation</td>
</tr>
</table>

---

# 🖥️ Smart Dashboard & Hardware Architecture

<div align="center">

<table>
<tr>

<td align="center">
<img src="images/dashboard-preview.png" width="100%"/>
<br>
<b>🌐 Real-Time Smart Dashboard</b>
</td>

<td align="center">
<img src="images/accurate-connections.png" width="100%"/>
<br>
<b>🔌 Complete Hardware Schematic</b>
</td>

</tr>
</table>

</div>

---

# 🌱 Real Working Prototype

<div align="center">

<img src="images/prototype.jpg" width="80%"/>

</div>

---

# 🧪 AI Smart Fertilizer Mixer System

<div align="center">

<img src="images/smart-fertilizer-system.jpg" width="80%"/>

</div>

---

# 🔌 Wiring Diagram

<div align="center">

<img src="images/wiring-diagram.png" width="95%"/>

</div>

---

# ⚡ Hardware Components

| Component | Quantity |
|---|---|
| ESP8266 NodeMCU | 1 |
| L298N Motor Driver | 1 |
| Soil Moisture Sensor | 1 |
| HC-SR04 Ultrasonic Sensor | 1 |
| DC Water Pumps | 2 |
| 18650 Battery Pack | 1 |
| Jumper Wires | Multiple |

---

# 🧠 System Workflow

```text
Soil Sensor → ESP8266 → AI Decision Logic
             ↓
      Water/Fertilizer Control
             ↓
      Live Dashboard Monitoring
```

---

# 🔌 Accurate Connections

## L298N → ESP8266

| L298N | NodeMCU |
|---|---|
| IN1 | D1 |
| IN2 | D2 |
| IN3 | D5 |
| IN4 | D6 |
| 5V | VIN |
| GND | GND |

---

## HC-SR04 Ultrasonic Sensor

| Sensor Pin | NodeMCU |
|---|---|
| VCC | 3V3 |
| GND | GND |
| TRIG | D7 |
| ECHO | D8 |

---

## Soil Moisture Sensor

| Sensor Pin | NodeMCU |
|---|---|
| VCC | 3V3 |
| GND | GND |
| AO | A0 |

---

# 🌐 Web Dashboard

The ESP8266 hosts its own WiFi network for real-time control and monitoring.

## WiFi Credentials

```text
SSID: SmartField
Password: 12345678
```

---

# 📡 Dashboard Access

```text
http://192.168.4.1
```

---

# 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| ESP8266 | IoT Controller |
| Arduino C++ | Embedded Programming |
| HTML/CSS/JS | Web Dashboard |
| L298N | Motor/Pump Driver |
| Sensors | Data Collection |
| WiFi Server | Real-Time Communication |

---

# 📂 Project Structure

```text
Smart-Field-AI/
│
├── images/
│   ├── dashboard-ui.png
│   ├── dashboard-preview.png
│   ├── prototype.jpg
│   ├── smart-fertilizer-system.jpg
│   ├── wiring-diagram.png
│   └── accurate-connections.png
│
├── esp_8266.ino
├── README.md
├── LICENSE
└── .gitignore
```

---

# ▶️ Setup Instructions

## 1️⃣ Install Arduino IDE

Install:
- ESP8266 Board Package

---

## 2️⃣ Open Project

```text
esp_8266.ino
```

---

## 3️⃣ Select Board

```text
NodeMCU 1.0 (ESP8266)
```

---

## 4️⃣ Upload Code

Connect ESP8266 and upload the code.

---

# 🌟 Future Improvements

- ☁️ Cloud Database Integration
- 📱 Mobile Application
- 🌦️ Weather Prediction
- 📈 Historical Analytics
- 🤖 AI Crop Recommendation
- 🔔 Telegram Notifications
- 🌍 Remote Monitoring

---

# 📚 Learning Outcomes

This project demonstrates:

- IoT Systems
- Embedded Systems
- Smart Agriculture
- Sensor Integration
- Web Dashboard Design
- Real-Time Monitoring
- Automation Logic
- AI-Based Control Systems

---

# 👨‍💻 Author

## Ediga Ajay Kumar

AI • Robotics • IoT • Embedded Systems Developer

---

# 📄 License

MIT License

---

# ⭐ Support

If you like this project:

⭐ Star the repository  
🍴 Fork the project  
📢 Share with others

---

<div align="center">

### 🌱 Smart Farming • AI Automation • IoT Innovation

</div>
