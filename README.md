# Vision Guard

## Overview
Vision Guard is an AI-powered driver drowsiness detection system designed to improve road safety through real-time computer vision analysis. The system monitors a driver’s eye state using a live camera feed and triggers immediate alerts when signs of fatigue are detected.

This project serves as a functional software prototype that demonstrates how Python-based computer vision techniques can be applied to address real-world safety challenges in transportation systems.

## Problem Background
Driver drowsiness is a major contributing factor to road accidents worldwide, often leading to severe injuries and fatalities. Prolonged eye closure is one of the most reliable indicators of fatigue, yet it is difficult to detect without continuous monitoring.

Vision Guard aims to mitigate this risk by providing an accessible, software-driven solution that detects early signs of drowsiness and alerts the driver before a critical incident occurs.

## System Functionality
The system captures a real-time video stream from a webcam and analyzes facial landmarks to isolate the eye region. By evaluating eye-closure duration across consecutive frames, the system is able to distinguish between natural blinking and drowsiness-related eye closure.

When a predefined threshold is exceeded, Vision Guard activates a dual alert mechanism:
- Visual warning displayed on-screen
- Persistent auditory alert to regain driver attention

## Key Features
- Real-time face and eye detection
- Eye Aspect Ratio (EAR)-based drowsiness detection
- Visual and audio alert system
- Live video stream processing
- Lightweight software-based architecture

## Technologies Used
- Python
- OpenCV
- Dlib / Imutils
- NumPy
- Visual Studio Code (VS Code)

## Development Approach
The development process focused on three main stages:
1. Computer Vision and Detection Logic – Implementing facial landmark detection and calibrating eye-closure thresholds to ensure reliable drowsiness classification.
2. Alert System Integration – Designing immediate visual and auditory feedback to notify the driver without delay.
3. System Testing and Validation – Evaluating system performance under different lighting conditions and camera distances to ensure consistent detection.

## Limitations
- Performance may degrade in low-light environments due to webcam limitations.
- Continuous connection to a laptop or desktop is required to run the system.
- Detection accuracy may vary across users with different facial structures or eyewear.

## Future Improvements
- Integration of infrared (IR) cameras for night-time detection
- Deployment on edge devices such as Raspberry Pi for portability
- Incorporation of deep learning models to detect additional fatigue indicators such as yawning or head movement

## Educational Disclaimer
This project was developed for educational and prototyping purposes and is not intended for deployment in safety-critical or commercial driving systems.
