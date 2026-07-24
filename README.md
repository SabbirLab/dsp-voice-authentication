# 🎙️ Voice Access System using MATLAB

A simple Voice Authentication System built with MATLAB that uses Digital Signal Processing (DSP) techniques to verify a user's voice against enrolled reference samples.

## 📌 Project Overview

This project implements a lightweight speaker verification system using MATLAB. The application records a user's voice, extracts frequency-domain features using the Fast Fourier Transform (FFT), compares them with stored voice samples using normalized cross-correlation, and grants or denies access based on similarity.

The project also includes a clean graphical user interface (GUI) developed using MATLAB App Designer components (`uifigure`, `uiaxes`, `uibutton`, etc.).

---

## Features

- 🎙️ Real-time voice recording
- 🖥️ Interactive MATLAB GUI
- 📊 Live frequency spectrum visualization
- 🎵 FFT-based feature extraction
- 🔄 Cross-correlation based voice matching
- 🔐 Voice authentication
- ✅ Automatic audio normalization
- 🎤 Microphone error handling
- 📁 Support for multiple enrolled voice samples

---

## System Workflow

```
Reference Voice Samples
        │
        ▼
Load & Normalize Audio
        │
        ▼
Record User Voice
        │
        ▼
FFT Feature Extraction
        │
        ▼
Cross Correlation
        │
        ▼
Similarity Score
        │
        ▼
Access Granted / Denied
```

---

## Technologies Used

- MATLAB
- MATLAB GUI (uifigure)
- Digital Signal Processing (DSP)
- Fast Fourier Transform (FFT)
- Cross Correlation
- Audio Processing

---

## Folder Structure

```
Voice-Access-System/
│
├── EasyVoiceGUI.m
├── open_1.wav
├── open_2.wav
├── open_3.wav
├── README.md
```

---

## Algorithm

### 1. Voice Enrollment

Three reference voice recordings are stored as:

- open_1.wav
- open_2.wav
- open_3.wav

These serve as the authorized speaker database.

---

### 2. Audio Preprocessing

The system

- Converts stereo to mono
- Resamples audio to 8 kHz
- Performs amplitude normalization

This ensures all samples share identical characteristics before processing.

---

### 3. Voice Recording

The GUI records approximately **1.5 seconds** of speech from the microphone.

---

### 4. Feature Extraction

Each signal is segmented into overlapping frames.

Parameters:

- Sampling Rate: **8000 Hz**
- Frame Length: **400 samples**
- Hop Size: **200 samples**
- FFT Length: **512 points**

Magnitude spectra are extracted using:

```
FFT → Magnitude Spectrum
```

---

### 5. Voice Matching

Feature vectors are compared using normalized cross-correlation.

```
xcorr(test, reference,'coeff')
```

The highest correlation score determines the closest matching voice.

---

### 6. Authentication Decision

If

```
Similarity ≥ 0.60
```

➡ Access Granted

Otherwise

➡ Access Denied

---

## GUI Preview

The interface contains

- Record Button
- Status Indicator
- User Frequency Spectrum
- Best Matching Spectrum

---

## Error Handling

The application automatically handles

- Missing reference audio files
- Microphone permission errors
- Silent recordings
- Corrupted audio normalization
- Unsupported audio formats

---

## Future Improvements

- MFCC feature extraction
- Machine Learning classifier
- Deep Learning speaker recognition
- Multiple user database
- Voice encryption
- Real-time authentication
- Noise reduction
- Adaptive threshold selection

---

## Applications

- Smart Door Locks
- Attendance Systems
- Secure Login
- Home Automation
- Voice-Based Access Control
- Embedded Security Systems

---

## Author

**Sabbir Ahmed**

B.Sc. in Electrical and Electronic Engineering

United International University (UIU)

Interested in

- Embedded Systems
- DSP
- Artificial Intelligence
- Robotics
- IoT

---
