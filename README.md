# 🚗 Driver Drowsiness Detection System

![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)
![OpenCV](https://img.shields.io/badge/OpenCV-4.5%2B-green.svg)
![Dlib](https://img.shields.io/badge/Dlib-19.22%2B-orange.svg)
![Arduino](https://img.shields.io/badge/Hardware-Arduino_Uno-blue.svg)
![Status](https://img.shields.io/badge/Status-Active-brightgreen.svg)

## 📖 Project Overview

The **Driver Drowsiness Detection System** is an AI-powered safety application designed to prevent road accidents caused by driver fatigue. It uses a standard webcam to continuously monitor the driver's face, specifically focusing on eye closure metrics (Eye Aspect Ratio). If the system detects prolonged eye closure indicating sleepiness, it triggers a physical hardware alarm (buzzer and LED) via an Arduino microcontroller to immediately alert the driver.

## ✨ Features

- **Real-time Face & Eye Tracking**: Utilizes Dlib's highly accurate 68-point face landmark predictor.
- **Eye Aspect Ratio (EAR) Algorithm**: Mathematically computes eye openness to determine blinks, drowsiness, and sleep states.
- **Hardware Integration**: Communicates via Serial from Python to an Arduino Uno.
- **Instant Alerts**: Triggers a loud piezo buzzer and LED warning upon detecting a sleep state for more than 6 consecutive frames.
- **On-Screen Diagnostics**: Displays live status (Active :), Drowsy !, SLEEPING !!!) and bounding boxes on the video feed.

## 🛠️ Tech Stack / Libraries Used

- **Software / Backend**:
  - `Python` (Main application logic)
  - `OpenCV` (`cv2` for video frame capture and image processing)
  - `Dlib` (For HOG face detection and landmark prediction)
  - `NumPy` (For vector calculations and array manipulations)
  - `imutils` (Face utilities for converting shapes to NumPy arrays)
  - `pyserial` (For serial communication with Arduino)
- **Hardware**:
  - Arduino Uno Rev3
  - 16x2 LCD Display
  - Piezo Buzzer & Warning LED
  - Desktop Webcam / USB Camera

## 📂 Folder Structure

```text
driverdrowsiness/
│
├── drowsinessDetector-master/
│   ├── drowsinessDetector.py                   # Main Python application
│   └── shape_predictor_68_face_landmarks.dat   # pre-trained Dlib face model
│
├── Driver_Sleep_Detection_System_Arduino/
│   └── Driver_Sleep_Detection_System_Arduino.ino # Arduino hardware listener
│
└── README.md                                   # Project Documentation
```

## 🚀 Installation Steps

1. **Clone the repository:**
   ```bash
   git clone <YOUR_REPO_URL>
   cd driverdrowsiness
   ```

2. **Setup the Python Environment:**
   Ensure you have Python 3.8+ installed. It is highly recommended to use a virtual environment.
   ```bash
   pip install opencv-python numpy dlib imutils pyserial
   ```
   *(Note: Installing `dlib` might require CMake and Visual Studio C++ Build Tools on Windows).*

3. **Verify the Dlib Model:**
   Ensure the `shape_predictor_68_face_landmarks.dat` file is located inside the `drowsinessDetector-master/` directory.

4. **Setup Arduino Hardware:**
   - Connect your Arduino Uno to your PC via USB.
   - Wire the LCD Panel (Pins 2,3,4,5,6,7), Buzzer (Pin 8), and LED (Pin 9) as defined in the `.ino` script.
   - Open the Arduino IDE, compile, and upload `Driver_Sleep_Detection_System_Arduino.ino` to your board.

## 💻 How to Run the Project Locally

1. **Check your COM Port**: 
   Open Device Manager (Windows) or Arduino IDE to find which port your Arduino is connected to (e.g., `COM5`). 
   *If your port is different, update line 11 in `drowsinessDetector.py`: `s = serial.Serial('COM5', 9600)` with your correct port.*

2. **Check your Camera Index**:
   The script uses `cv2.VideoCapture(1)`. If you only have one webcam, change this to `0` inside `drowsinessDetector.py`.

3. **Run the Script**:
   Navigate to the python source folder and execute the script:
   ```bash
   cd drowsinessDetector-master
   python drowsinessDetector.py
   ```

4. **Testing**:
   Position your face comfortably in front of the camera. As you close your eyes for more than 1-2 seconds, the console should log the sleep state, and the Arduino will immediately sound the alarm and display "Please wake up".

## 🔮 Future Improvements

- [ ] **Multi-threading**: Implement threading for video capture to avoid I/O blocking and increase FPS.
- [ ] **Head Pose Estimation**: Addition of Yawn detection or head-nodding classification.
- [ ] **Mobile Porting**: Adapt the model to run on edge mobile devices (Android/iOS) using TensorFlow Lite.
- [ ] **Data Logging**: Save incidents of drowsiness with timestamps into a local SQLite database for fleet tracking.
