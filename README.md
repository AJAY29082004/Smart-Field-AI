<div align="center">

# 🌾 Smart Field AI

### Intelligent Fertilizer Mixer & Irrigation Control System

<br>

<img src="images/dashboard-ui.png" width="100%"/>

<br><br>

<img src="https://img.shields.io/badge/ESP8266-IoT-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/Arduino-Embedded-green?style=for-the-badge">
<img src="https://img.shields.io/badge/AI-Smart%20Agriculture-orange?style=for-the-badge">
<img src="https://img.shields.io/badge/Status-Working-success?style=for-the-badge">

</div>

---

# 🚀 Smart Agriculture Automation

Smart Field AI is an intelligent IoT-powered agriculture automation system designed for:

- 🌱 Smart Irrigation
- 💧 Automated Water Distribution
- 🧪 Fertilizer Mixing Control
- 📡 Real-Time Monitoring
- 🤖 Embedded AI Decision Logic
- 🌐 Live Web Dashboard

The system monitors environmental conditions using sensors and automatically controls pumps and fertilizer flow through an ESP8266-based embedded platform.

---

# 🖥️ Dashboard Interface

<div align="center">

<img src="images/dashboard-ui.png" width="95%"/>

</div>

---

# 🌱 Real Working Prototype

<div align="center">

<img src="images/prototype.jpeg" width="85%"/>

</div>

---

# 🧪 Smart Fertilizer Mixing System

<div align="center">

<img src="images/smart-fertilizer-system.jpeg" width="85%"/>

</div>

---

# 🔌 Hardware Architecture

<div align="center">

<img src="images/accurate-connections.png" width="95%"/>

</div>

---

# ⚡ Hardware Components

| Component | Quantity |
|---|---|
| ESP8266 NodeMCU | 1 |
| L298N Motor Driver | 1 |
| HC-SR04 Ultrasonic Sensor | 1 |
| Soil Moisture Sensor | 1 |
| DC Water Pumps | 2 |
| 18650 Battery Pack | 1 |
| Jumper Wires | Multiple |

---

# 🧠 System Workflow

```text
Soil Sensor → ESP8266 Processing
             ↓
      AI Decision Logic
             ↓
     Water / Fertilizer Control
             ↓
      Live IoT Dashboard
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

## Ultrasonic Sensor

| HC-SR04 | NodeMCU |
|---|---|
| VCC | 3V3 |
| GND | GND |
| TRIG | D7 |
| ECHO | D8 |

---

## Soil Moisture Sensor

| Sensor | NodeMCU |
|---|---|
| VCC | 3V3 |
| GND | GND |
| AO | A0 |

---

# 🌐 Web Dashboard

The ESP8266 hosts its own WiFi access point for real-time monitoring and smart control.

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
| HTML/CSS/JS | Dashboard Interface |
| L298N | Pump Driver |
| Sensors | Environmental Monitoring |
| WiFi Server | Real-Time Communication |

---

# 📂 Project Structure

```text
Smart-Field-AI/
│
├── images/
│   ├── dashboard-ui.png
│   ├── prototype.jpeg
│   ├── smart-fertilizer-system.jpeg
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
- Automation Logic
- Real-Time Monitoring
- Web Dashboard Development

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

### 🌱 Smart Farming • AI Automation • Embedded Innovation

</div>
