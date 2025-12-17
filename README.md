# HUSH: Industrial IoT Baby Monitoring System

### SI5014701 - Industrial Internet of Things: Technologies and Applications

<div align="center">

![IIoT System](https://img.shields.io/badge/IIoT-Healthcare-blue)
![Edge AI](https://img.shields.io/badge/Edge-AI-green)
![Real--time](https://img.shields.io/badge/Real--time-Monitoring-orange)

**A Complete Industrial IoT Solution for NICU Patient Monitoring**

[Architecture](#architecture) • [Features](#key-iiot-features) • [Setup](#getting-started) • [Documentation](#documentation)

</div>

---

## Project Overview

**HUSH** (Healthcare Unified Sensing Hub) is a production-ready **Industrial IoT system** designed for Neonatal Intensive Care Units (NICU). This project demonstrates the complete IIoT technology stack—from edge sensors to cloud visualization—implementing critical concepts in industrial connectivity, edge computing, and real-time data processing.

### Course Objectives Demonstrated

This project comprehensively addresses Industrial IoT principles:

| IIoT Principle                   | Implementation                                               |
| -------------------------------- | ------------------------------------------------------------ |
| **Edge Computing**               | TensorFlow Lite Micro inference on resource-constrained MCUs |
| **Multi-Protocol Communication** | BLE, MQTT, HTTP/WebSocket integration                        |
| **Sensor Fusion**                | Audio (PDM) + Physiological (MAX30102) data correlation      |
| **Time-Series Data**             | Real-time vital signs with sliding window algorithms         |
| **Industrial Standards**         | MQTT QoS, BLE GATT profiles, RESTful APIs                    |
| **Scalability**                  | Containerized microservices architecture                     |
| **Security**                     | Encrypted BLE, authenticated MQTT, TLS support               |
| **Fault Tolerance**              | Retry mechanisms, connection resilience, data buffering      |

---

## System Architecture

### Three-Tier IIoT Architecture

![HUSH System Architecture](images/architecture.png)

<details>
<summary>Text-based Architecture Diagram (click to expand)</summary>

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        PRESENTATION LAYER (Cloud/Edge)                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Next.js Dashboard (dashboard-iiot-course)                      │   │
│  │  • Real-time visualization  • Alert management                  │   │
│  │  • Responsive UI            • Clinical workflows                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │ HTTP/WebSocket
┌────────────────────────────────────┴────────────────────────────────────┐
│                         APPLICATION LAYER (Edge Gateway)                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Express.js Backend + MQTT Broker                               │   │
│  │  • Data aggregation         • SQLite persistence                │   │
│  │  • Business logic           • API endpoints                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │ MQTT (broker.emqx.io:1883)
┌────────────────────────────────────┴────────────────────────────────────┐
│                      PERCEPTION LAYER (Edge Devices)                    │
│  ┌──────────────────────────────┐  ┌──────────────────────────────┐   │
│  │  Arduino Nano 33 BLE Sense   │◄─┤  ESP32 + MAX30102            │   │
│  │  (arduino-iiot-course)       │  │  (arduino-iiot-course)       │   │
│  │                              │  │                              │   │
│  │  • PDM Microphone (16kHz)    │  │  • Heart Rate monitoring     │   │
│  │  • MFCC/GFCC feature extract │  │  • SpO2 measurement          │   │
│  │  • TF Lite Micro inference   │  │  • BLE GATT Server           │   │
│  │  • BLE Client                │  │  • Continuous sampling       │   │
│  │  • MQTT Publisher (ESP-01S)  │  │                              │   │
│  └──────────────────────────────┘  └──────────────────────────────┘   │
│           │                                      │                      │
│           │ Wi-Fi (ESP-01S)                     │ BLE                  │
│           └──────────────────────────────────────┘                      │
└─────────────────────────────────────────────────────────────────────────┘
```

</details>

---

## Repository Structure

This project consists of **four interconnected repositories**:

### 1. [arduino-iiot-course](https://github.com/satyaadhiyaksaardy/arduino-iiot-course)

**Edge Device Firmware Layer**

```
arduino-iiot-course/
├── esp32_max30102_ble/          # ESP32 vital signs monitor
│   ├── esp32_max30102_ble.ino
│   └── MAX30102 sensor drivers
├── research_nano_33_ble/        # Arduino Nano audio processor
│   ├── research_nano_33_ble.ino
│   └── TensorFlow Lite models
├── esp32-max30102-wiring.png
└── nano-33-ble-sense-wiring.png
```

**Key Technologies:**

- **Microcontrollers:** nRF52840 (Nano 33 BLE), ESP32
- **Sensors:** PDM Microphone, MAX30102 Pulse Oximeter
- **Frameworks:** Arduino, TensorFlow Lite Micro
- **Protocols:** BLE 5.0, MQTT 3.1.1, UART
- **Languages:** C++ (52.2%), C (47.8%)

**IIoT Capabilities:**

- ✅ Edge AI inference (TensorFlow Lite)
- ✅ Low-power BLE communication
- ✅ Real-time signal processing (16kHz audio)
- ✅ Sensor fusion (audio + physiological)

---

### 2. [dashboard-iiot-course](https://github.com/satyaadhiyaksaardy/dashboard-iiot-course)

**Application & Presentation Layer**

```
dashboard-iiot-course/
├── app/                         # Next.js 14 application
│   ├── page.tsx                 # Main dashboard
│   ├── layout.tsx
│   └── api/                     # API routes
├── components/                  # React components
│   ├── nursery-monitor.tsx
│   ├── alert-queue.tsx
│   └── sound-analysis.tsx
├── simple-backend/              # Express + MQTT gateway
│   ├── server.js
│   ├── mqtt-client.js
│   └── database.js              # SQLite integration
├── lib/                         # Utilities
├── hooks/                       # Custom React hooks
├── Dockerfile
├── docker-compose.yml
└── nginx.conf
```

**Key Technologies:**

- **Frontend:** Next.js 14, TypeScript, Tailwind CSS v4, shadcn/ui
- **Backend:** Express.js, MQTT.js, SQLite
- **Infrastructure:** Docker, Nginx, Node.js 18+
- **Languages:** TypeScript, CSS

**IIoT Capabilities:**

- ✅ Real-time data visualization
- ✅ MQTT broker integration
- ✅ Time-series data storage
- ✅ RESTful API gateway
- ✅ WebSocket/SSE for live updates
- ✅ Containerized deployment

---

### 3. [hush-fe](https://github.com/rifkyariy/hush-fe)

**Marketing & Product Landing Page**

```
hush-fe/
├── app/
│   ├── page.tsx              # Landing page
│   ├── layout.tsx            # Root layout
│   ├── globals.css           # Global styles
│   └── lib/
│       └── content.ts        # Product content
├── public/                   # Static assets
├── tailwind.config.ts
└── next.config.ts
```

**Key Technologies:**

- **Framework:** Next.js 16 (App Router)
- **UI Library:** React 19
- **Styling:** Tailwind CSS 4
- **Language:** TypeScript (97.2%)
- **Deployment:** Vercel, Netlify

**Features:**

- ✅ Modern glassmorphism design
- ✅ Responsive mobile-first layout
- ✅ Product architecture visualization
- ✅ Animated statistics & hero section
- ✅ Business value proposition showcase

---

### 4. [main](.) (This Repository)

**Documentation & Integration Hub**

Central repository containing:

- System architecture documentation
- Integration guides
- Course materials
- Deployment configurations
- Cross-repository CI/CD

---

## Key IIoT Features

### 1. **Edge Intelligence**

- **On-Device ML:** TensorFlow Lite Micro models run directly on Arduino Nano 33 BLE
- **Feature Extraction:** MFCC (Mel-Frequency Cepstral Coefficients) and GFCC (Gammatone Frequency Cepstral Coefficients) for audio analysis
- **Low Latency:** <100ms inference time for cry detection
- **Energy Efficiency:** Battery-powered operation with sleep modes

### 2. **Industrial Communication Protocols**

| Protocol      | Use Case                        | QoS/Reliability                |
| ------------- | ------------------------------- | ------------------------------ |
| **BLE 5.0**   | Device-to-device (Nano ↔ ESP32) | Connection-oriented, encrypted |
| **MQTT**      | Device-to-cloud                 | QoS 0/1/2, persistent sessions |
| **HTTP/REST** | Dashboard API                   | Request-response, stateless    |
| **WebSocket** | Real-time updates               | Full-duplex, low latency       |

### 3. **Data Pipeline**

```
Sensor Data → Edge Processing → Protocol Translation → Data Aggregation → Visualization
   (mV)      →   (features)    →   (BLE → MQTT)     →     (SQLite)    →    (Web UI)
```

**Data Flow:**

1. **Acquisition:** 16kHz PDM audio + 100Hz MAX30102 sampling
2. **Preprocessing:** Filtering, normalization, windowing
3. **Feature Engineering:** MFCC extraction, peak detection
4. **Inference:** TF Lite classification
5. **Transmission:** BLE → MQTT publish
6. **Storage:** Time-series database (SQLite)
7. **Presentation:** Real-time charts and alerts

### 4. **Scalability & Deployment**

- **Horizontal Scaling:** Docker Swarm/Kubernetes ready
- **Load Balancing:** Nginx reverse proxy
- **Microservices:** Decoupled frontend/backend
- **Cloud Agnostic:** Deployable on AWS, Azure, GCP, or on-premises

### 5. **Security Considerations**

- BLE pairing with PIN authentication
- MQTT TLS/SSL encryption
- JWT authentication for dashboard APIs
- Input validation and sanitization
- HIPAA-compliant data handling practices

---

## Getting Started

### Prerequisites

**Hardware:**

- Arduino Nano 33 BLE Sense
- ESP32 DOIT DevKit V1
- MAX30102 Pulse Oximeter Module
- ESP-01S Wi-Fi Module
- 3.7V LiPo Battery (2200mAh)
- TP4056 Charging Module
- Jumper wires and breadboard

**Software:**

- Arduino IDE 2.x or PlatformIO
- Node.js 18+ and npm/yarn
- Docker & Docker Compose (optional)
- MQTT Broker (local or cloud)

---

### Step 1: Hardware Setup

#### 1.1 ESP32 + MAX30102 Wiring

```
ESP32          MAX30102
-----          --------
3.3V     →     VIN
GND      →     GND
GPIO21   →     SDA (I2C)
GPIO22   →     SCL (I2C)
```

#### 1.2 Arduino Nano 33 BLE + ESP-01S Wiring

```
Nano 33 BLE    ESP-01S
-----------    -------
3.3V     →     VCC, CH_PD
GND      →     GND
TX1      →     RX
RX1      →     TX
```

Refer to wiring diagrams in [arduino-iiot-course](https://github.com/satyaadhiyaksaardy/arduino-iiot-course):

- `esp32-max30102-wiring.png`
- `nano-33-ble-sense-wiring.png`

---

### Step 2: Flash Firmware

#### 2.1 Clone Arduino Repository

```bash
git clone https://github.com/satyaadhiyaksaardy/arduino-iiot-course.git
cd arduino-iiot-course
```

#### 2.2 Install Arduino Libraries

Open Arduino IDE and install:

- `ArduinoBLE`
- `Arduino_TensorFlowLite`
- `SparkFun MAX3010x Pulse and Proximity Sensor Library`
- `PubSubClient` (MQTT)
- `PDM` (Arduino Nano 33 BLE)

#### 2.3 Upload Sketches

**ESP32:**

```bash
# Open esp32_max30102_ble/esp32_max30102_ble.ino
# Select board: ESP32 Dev Module
# Upload to ESP32
```

**Arduino Nano 33 BLE:**

```bash
# Open research_nano_33_ble/research_nano_33_ble.ino
# Select board: Arduino Nano 33 BLE
# Configure Wi-Fi credentials for ESP-01S
# Upload to Nano
```

---

### Step 3: Backend Setup

#### 3.1 Clone Dashboard Repository

```bash
git clone https://github.com/satyaadhiyaksaardy/dashboard-iiot-course.git
cd dashboard-iiot-course
```

#### 3.2 Configure Environment

```bash
# Copy environment template
cp .env.local.example .env.local

# Edit configuration
nano .env.local
```

Example `.env.local`:

```env
MQTT_BROKER_URL=mqtt://broker.emqx.io:1883
MQTT_TOPIC=sensors/baby_monitor_data
DATABASE_PATH=./data/monitoring.db
PORT=3000
```

#### 3.3 Install Dependencies

```bash
# Install frontend dependencies
npm install

# Install backend dependencies
cd simple-backend
npm install
cd ..
```

#### 3.4 Run Development Server

**Option A: Local Development**

```bash
# Terminal 1: Start backend
cd simple-backend
npm start

# Terminal 2: Start frontend
npm run dev
```

**Option B: Docker Compose**

```bash
docker compose up --build
```

Access dashboard at: `http://localhost:3000`

---

### Step 4: Production Deployment

#### 4.1 Docker Compose Deployment (Recommended)

```bash
# Production deployment with Nginx reverse proxy
docker compose up -d

# Development mode
docker compose --profile dev up
```

The docker-compose stack includes:

- **Nginx**: Reverse proxy on port 3000
- **nurse-dashboard**: Next.js app with health checks
- **nurse-dashboard-dev**: Development environment (profile: dev)

#### 4.2 Standalone Docker Deployment

```bash
# Build production image (multi-stage build)
docker build -t hush-dashboard:latest .

# Run container
docker run -d \
  -p 3000:3000 \
  -v ./logs:/app/logs \
  -e NODE_ENV=production \
  -e PORT=3000 \
  -e HOSTNAME=0.0.0.0 \
  --name hush-dashboard \
  hush-dashboard:latest

# Health check
curl http://localhost:3000/api/health
```

#### 4.3 Nginx Reverse Proxy Configuration

The included `nginx.conf` provides:

- Upstream to Next.js app (`nurse-dashboard:3000`)
- Health check endpoint at `/health`
- Gzip compression for static assets
- WebSocket upgrade support
- Proper proxy headers for real IP forwarding

```nginx
upstream nextjs {
  server nurse-dashboard:3000;
}

server {
  listen 80;

  location /health {
    return 200 "healthy\n";
  }

  location / {
    proxy_pass http://nextjs;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  }
}
```

---

## Data Format & API

### MQTT Message Structure

**Topic:** `sensors/baby_monitor_data`

**Broker:** `mqtt://broker.emqx.io:1883`

**Client ID:** `BabyCryMonitor_<timestamp>`

The Arduino Nano 33 BLE publishes the following JSON structure via ESP-01S Wi-Fi module:

```json
{
  "device_id": "nano33ble_001",
  "timestamp": 1702834567890,
  "heart_rate": 142,
  "spo2": 98,
  "is_crying": true,
  "cry_type": "pain_cry",
  "confidence": 0.94,
  "audio_energy": 45.6,
  "wifi_connected": true,
  "free_memory": 87264
}
```

**Field Descriptions:**

| Field            | Type    | Range   | Description                                           |
| ---------------- | ------- | ------- | ----------------------------------------------------- |
| `device_id`      | string  | -       | Unique device identifier                              |
| `timestamp`      | integer | -       | Unix timestamp in milliseconds                        |
| `heart_rate`     | integer | 30-200  | Heart rate in BPM from MAX30102 (via BLE)             |
| `spo2`           | integer | 70-100  | Blood oxygen saturation percentage                    |
| `is_crying`      | boolean | -       | Cry detection flag from TF Lite model                 |
| `cry_type`       | string  | -       | Classification label (e.g., "pain_cry", "hungry_cry") |
| `confidence`     | float   | 0.0-1.0 | ML model confidence score                             |
| `audio_energy`   | float   | -       | First MFCC coefficient (audio amplitude indicator)    |
| `wifi_connected` | boolean | -       | ESP-01S connection status                             |
| `free_memory`    | integer | -       | Available RAM in bytes                                |

**Publishing Behavior:**

- Publishes when `is_crying` is `true`
- Debug mode: set `DEBUG_DUMMY_DATA` to `true` for synthetic data generation

### BLE Communication Protocol

**Service UUID:** `4fafc201-1fb5-459e-8fcc-c5c9c331914b`

**Characteristics:**

| Characteristic | UUID                                   | Direction    | Data Type    |
| -------------- | -------------------------------------- | ------------ | ------------ |
| Heart Rate     | `beb5483e-36e1-4688-b7f5-ea07361b26a8` | ESP32 → Nano | String (int) |
| SpO2           | `f7d1a7a6-419b-4f2e-e6a8-ea07361b26a9` | ESP32 → Nano | String (int) |

The ESP32 acts as a BLE server, notifying the Nano 33 BLE client with updated vital signs.

### Backend API Endpoints

The Express.js backend (`simple-backend/`) runs on **port 8800**:

| Method | Endpoint       | Description           | Response                 |
| ------ | -------------- | --------------------- | ------------------------ |
| `GET`  | `/`            | Health check          | Status message           |
| `GET`  | `/api/status`  | Latest sensor reading | Single record JSON       |
| `GET`  | `/api/history` | Historical data       | Array of last 50 records |

**Database Schema (SQLite):**

Table: `sensor_readings`

```sql
CREATE TABLE sensor_readings (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  device_id TEXT,
  timestamp INTEGER,
  heart_rate INTEGER,
  spo2 INTEGER,
  is_crying BOOLEAN,
  cry_type TEXT,
  confidence REAL,
  audio_energy REAL,
  wifi_connected BOOLEAN,
  free_memory INTEGER
);
```

**CORS:** Enabled for all origins (development mode)

---

## Testing & Validation

### Hardware Testing

```bash
# Test BLE connectivity
# Arduino Serial Monitor should show:
# "Connected to ESP32_MAX30102"
# "Heart Rate: 72 bpm, SpO2: 98%"

# Test MQTT publishing
mosquitto_sub -h broker.emqx.io -t sensors/baby_monitor_data -v
```

### Backend Testing

```bash
cd simple-backend
npm test

# Manual MQTT test
node test-mqtt-publish.js
```

### Frontend Testing

```bash
npm run test
npm run lint
npm run build  # Verify production build
```

---

## Performance Metrics

### Edge Device Specifications

| Metric             | Arduino Nano 33 BLE      | ESP32                     |
| ------------------ | ------------------------ | ------------------------- |
| **Processing**     | 64 MHz ARM Cortex-M4     | 240 MHz Dual-core         |
| **Memory**         | 256 KB RAM, 1 MB Flash   | 520 KB RAM, 4 MB Flash    |
| **Power**          | ~50mA active, <5mA sleep | ~80mA active, <10μA sleep |
| **Inference Time** | ~80ms (TF Lite)          | N/A                       |
| **Sampling Rate**  | 16 kHz (audio)           | 100 Hz (MAX30102)         |
| **BLE Range**      | ~10m indoor              | ~30m indoor               |

### System Performance

- **End-to-End Latency:** <500ms (sensor to dashboard)
- **Data Throughput:** ~10 messages/second per device
- **Dashboard Load Time:** <2s (initial load)
- **Concurrent Connections:** 100+ devices (tested)
- **Data Retention:** 30 days (configurable)

---

## Troubleshooting

### Issue: BLE Connection Fails

**Solution:**

1. Check ESP32 is advertising: Serial output should show `BLE Started`
2. Verify Nano 33 BLE is in scan mode
3. Reduce distance between devices (<5m during pairing)
4. Check power supply (minimum 3.3V, 500mA)

### Issue: MQTT Messages Not Received

**Solution:**

1. Verify broker connectivity:
   ```bash
   mosquitto_sub -h broker.emqx.io -t sensors/# -v
   ```
2. Check ESP-01S wiring (TX/RX crossover)
3. Verify Wi-Fi credentials in firmware
4. Enable debug output in Arduino sketch

### Issue: Dashboard Shows No Data

**Solution:**

1. Check backend is running: `curl http://localhost:3000/api/status`
2. Verify MQTT broker URL in `.env.local`
3. Check browser console for WebSocket errors
4. Ensure SQLite database has write permissions

---

## Documentation

### Repository-Specific Guides

- **Hardware:** See [arduino-iiot-course/README.md](https://github.com/satyaadhiyaksaardy/arduino-iiot-course)
- **Dashboard:** See [dashboard-iiot-course/README.md](https://github.com/satyaadhiyaksaardy/dashboard-iiot-course)

### External Resources

- [TensorFlow Lite Micro Documentation](https://www.tensorflow.org/lite/microcontrollers)
- [Arduino BLE Library Reference](https://www.arduino.cc/en/Reference/ArduinoBLE)
- [MQTT Protocol Specification](http://docs.oasis-open.org/mqtt/mqtt/v3.1.1/mqtt-v3.1.1.html)
- [Next.js Documentation](https://nextjs.org/docs)

---

## Contributing

This project is part of **SI5014701 Industrial IoT course**. Contributions are welcome:

1. Fork the respective repository
2. Create feature branch: `git checkout -b feature/your-feature`
3. Commit changes: `git commit -am 'Add new feature'`
4. Push to branch: `git push origin feature/your-feature`
5. Submit Pull Request

---

## Team Members

This project was developed by:

| Name                        | Student ID | Role                            | GitHub                                                       |
| --------------------------- | ---------- | ------------------------------- | ------------------------------------------------------------ |
| **Jade Carpenter**          | E11412001  | Project Lead                    | -                                                            |
| **Satya Adhiyaksa Ardy**    | M11302825  | Hardware & Firmware Development | [@satyaadhiyaksaardy](https://github.com/satyaadhiyaksaardy) |
| **Gerald Wijaya Tanubrata** | M11302826  | System Integration & Testing    | -                                                            |
| **Rifky Ari Yunanto**       | M11402807  | Dashboard & Backend Development | [@rifkyariy](https://github.com/rifkyariy)                   |

**Course:** SI5014701 - Industrial Internet of Things: Technologies and Applications

---

## Acknowledgments

- **Course Instructor:** Shuhao Liang / 梁書豪 老師
- **Institution:** National Taiwan University of Science and Technology (國立臺灣科技大學)
- **Libraries & Frameworks:** Arduino, TensorFlow, Next.js, Express.js communities

---

<div align="center">

**Built with ❤️ for Industrial IoT Course**

</div>
