# 🌿 Plant Leaf Disease Detection and Chat Assistant

An AI-powered agriculture assistant that detects plant leaf diseases using **Computer Vision, Deep Learning, Android Development, and LLM integration**.

The project analyzes plant leaf images, detects infected regions, estimates disease severity, predicts probable diseases, and provides intelligent chatbot-based guidance for users.

---

# 🚀 Features

* 🌱 Plant leaf disease detection using OpenCV
* 🤖 CNN/TensorFlow Lite-based disease prediction
* 📱 Android application for real-time analysis
* 💬 AI chat assistant with online/offline support
* 📊 Disease severity estimation
* 🖼️ Overlay visualization of infected regions
* 🔒 Secure backend proxy for Gemini API integration
* ⚡ Offline fallback using rule-based responses

---

# 🏗️ Project Architecture

```text
Android App
     │
     ├── Image Upload / Scan
     │
     ├── OpenCV Image Processing
     │
     ├── CNN/TFLite Disease Prediction
     │
     ├── Analysis Result Generation
     │
     └── Chat Assistant
              │
              ├── Offline Local Assistant
              └── Backend Proxy → Gemini API
```

---

# 🛠️ Technologies Used

## Core Technologies

* C++17
* OpenCV
* Kotlin
* Android SDK
* TensorFlow Lite
* Node.js
* Express.js

## Android Libraries

* RecyclerView
* Material Components
* Coroutines
* OkHttp

## ML / AI

* MobileNetV3
* TensorFlow Lite (.tflite)
* Gemini API

---

# 🔍 Image Processing Pipeline

1. Image preprocessing
2. Resize & normalization
3. HSV + grayscale processing
4. Leaf mask generation
5. Disease region detection
6. Contour analysis
7. Infected area calculation
8. Healthy/Diseased classification
9. Severity estimation

---

# 🧠 CNN/TFLite Integration

The application supports on-device inference using a TensorFlow Lite model.

* Loads `.tflite` model from Android assets
* Predicts plant and disease type
* Performs confidence validation
* Handles low-confidence predictions safely

---

# 💬 Chat Assistant

## Online Mode

* Uses Gemini API through backend proxy
* Provides AI-generated disease guidance

## Offline Mode

* Rule-based local assistant
* Works without internet connection

The assistant can answer:

* Plant type
* Disease type
* Severity level
* Infected percentage
* Basic treatment suggestions

---

# 📱 Android UI Highlights

* Modern chat interface
* Upload & Scan functionality
* Mic input support
* Analysis preview panel
* Bot/User message bubbles
* Mobile-optimized immersive UI

---

# ⚙️ Backend Proxy

The backend proxy is built using Node.js + Express.

### Purpose

* Protect Gemini API keys
* Handle `/chat` requests
* Support Android app communication securely

---

# 🧪 Build & Run

## Desktop (C++)

```bash
mkdir build
cd build
cmake ..
cmake --build .
```

---

## Android

Configure:

```properties
BACKEND_BASE_URL=YOUR_BACKEND_URL
BACKEND_AUTH_TOKEN=YOUR_TOKEN
```

Build:

```bash
.\gradlew.bat :app:installDebug
```

---

## Backend

```bash
npm install
npm start
```

---

# 📌 Important Notes

* This project is designed for educational and assistive purposes.
* Predictions may vary depending on dataset quality.
* Not intended for medical/laboratory-grade agricultural diagnosis.
* Human/agronomy verification is recommended for critical decisions.

---

# 🔮 Future Improvements

* Real-time camera detection
* Multi-language chatbot
* Cloud-based disease analytics
* Improved dataset & model accuracy
* Farmer community integration

---

# 📷 Sample Outputs

* Leaf disease overlays
* Severity analysis
* Chat assistant responses
* Plant type predictions

(Add screenshots here)

---

# 👨‍💻 Author

Developed as a Computer Vision + AI integrated academic project combining:

* OpenCV
* Android Development
* TensorFlow Lite
* LLM Integration
* Backend API Security

---
