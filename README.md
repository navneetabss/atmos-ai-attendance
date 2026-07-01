# Atmos – AI-Powered Face Recognition Attendance System

An AI-powered attendance management system that automates attendance tracking using facial recognition and liveness detection techniques. The system enables secure, real-time attendance marking through face recognition while preventing spoofing attacks using blink-based liveness detection.

> **Note:** This project was developed collaboratively as part of a team project. My primary role was in **System Design, Integration, and Testing**, contributing to the overall architecture, workflow design, module integration, and system validation.

---

## Overview

Atmos is a web-based attendance management system that leverages Artificial Intelligence and Computer Vision technologies to automate attendance tracking. The system uses facial recognition for identity verification and MediaPipe-based liveness detection to enhance security and prevent spoofing attacks.

---

## Features

- 🔐 User Authentication and Session Management
- 👤 AI-Based Face Recognition using ArcFace (ResNet-50)
- 👁️ Blink-Based Liveness Detection using MediaPipe Face Mesh
- 📸 Real-Time Face Verification
- 📊 Automated Attendance Management
- 💾 SQLite Database Integration
- 🌐 Responsive Web Interface
- ⚡ Real-Time Attendance Processing
- 🛡️ Anti-Spoofing Security Mechanism

---

## Technology Stack

### Backend
- Python
- Django

### AI & Computer Vision
- ArcFace (ResNet-50)
- OpenCV
- MediaPipe Face Mesh
- NumPy

### Database
- SQLite

### Frontend
- HTML
- CSS
- JavaScript

---

## System Workflow

1. User accesses the attendance portal.
2. Camera captures real-time video frames.
3. OpenCV detects the user's face.
4. MediaPipe Face Mesh performs blink-based liveness detection.
5. ArcFace generates a 512-dimensional facial embedding.
6. Cosine similarity matching verifies user identity.
7. Attendance is recorded in the SQLite database.
8. Attendance records are displayed through the web interface.

---

## My Contributions

As part of this collaborative team project, my primary responsibilities included:

- Designed the overall system architecture and workflow of the the attendance management system.
- Planned and integrated the end-to-end face recognition pipeline.
- Contributed to the integration of ArcFace-based face recognition and MediaPipe-based liveness detection modules.
- Assisted in attendance management workflow design, system testing, and feature integration.
- Coordinated system components to enable real-time attendance processing.

---

## Contributors

- **Navneet Kumar** – System Design, Integration, and Testing
- **Komal Kumari** – Frontend Development, UI Design, and Documentation
- **Sachin Gupta** – Face Recognition Module, Liveness Detection, and Feature Integration
- **Govind Singh Tanwar** – Backend Development, Authentication, and Database Management

---

## Future Improvements

- Cloud database integration
- Advanced anti-spoofing mechanisms
- GPU acceleration for faster processing
- Multi-face attendance support
- Cloud deployment and scalability enhancements

---

## Project Status

✅ Completed Academic Team Project

---

## License

This project was developed as an academic collaborative project for educational and research purposes.
