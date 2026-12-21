<div align="center">

# Eye-Gaze Communication System with Predictive Typing and Text-to-Speech for AAC Users

**An affordable, offline-capable Augmentative and Alternative Communication (AAC) desktop platform combining binocular infrared eye tracking, hands-free EMG/dwell selection, local AI predictive typing, and multi-engine speech output.**

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(64--bit)-0078D6?logo=windows)](https://www.microsoft.com/windows)
[![Frontend](https://img.shields.io/badge/Frontend-Flutter%20Desktop-02569B?logo=flutter)](https://flutter.dev)
[![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)](https://www.python.org)
[![Backend](https://img.shields.io/badge/Backend-FastAPI-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Local AI](https://img.shields.io/badge/Local%20LLMs-llama.cpp%20(GGUF)-FF6F00)](https://github.com/ggml-org/llama.cpp)
[![Hardware](https://img.shields.io/badge/Hardware-Dual%20IR%20Cameras%20%2B%20Arduino%20EMG-00979D?logo=arduino&logoColor=white)](#hardware--tech-stack)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

[Demo Video](https://www.youtube.com/watch?v=xd9CC9zmw04) •
[Capstone Report PDF](https://drive.google.com/file/d/1FLNToZeRc3udubUZMvPiZRPlv1F-bTIC/view?usp=drive_link) •
[3D-Print STL Files](frame%20stl%20file/) •
[Getting Started](#getting-started)

</div>

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Screenshots & Interface Preview](#screenshots--interface-preview)
- [System Architecture](#system-architecture)
- [Hardware & Tech Stack](#hardware--tech-stack)
- [Getting Started](#getting-started)
- [Daily Usage & Controls](#daily-usage--controls)
- [Safety & Prototype Notice](#safety--prototype-notice)
- [Team & Supervision](#team--supervision)
- [License & Third-Party Notices](#license--third-party-notices)

---

## Overview

Severe motor and speech impairments caused by conditions such as amyotrophic lateral sclerosis (ALS), brainstem stroke, high spinal cord injury, or severe paralysis can leave a person unable to speak or use their hands while voluntary eye movement remains intact. Commercial eye-gaze communication devices help bridge this gap, yet high cost and limited local availability put them out of reach in many low- and middle-income regions, while standard webcam trackers and cloud-dependent tools often fall short on typing precision, speed, privacy, or offline reliability.

This repository contains the full software and firmware stack for **SynapTalk** (*Augmentative Communication System for Plegia*), a complete eye-gaze AAC desktop system built from locally obtainable hardware on a single consumer Windows PC. A dual-camera infrared eyeglass headset tracks both eyes to steer the system cursor, while users select keys either by gaze dwell, a configurable selection key, or a gentle forehead muscle contraction read through a surface-EMG sensor. To cut visual fatigue during message composition, an on-device hybrid prediction engine combines statistical word models, personal phrase memory, and quantised local language models with multi-engine text-to-speech under one self-supervising desktop application.

---

## Key Features

- **Binocular Head-Mounted IR Eye Tracking**
  Tracks both eyes simultaneously using two close-up USB infrared cameras mounted on an eyeglass frame, featuring our custom occlusion-tolerant **ArcFit** pupil detector (with an Orlosky fallback option), configurable per-eye boundary cages, and smoothed Windows mouse cursor control.

- **Self-Checking Calibration & Headset Slip Recovery**
  Guides the user through per-eye gaze calibration with automatic quality grading, accuracy-weighted binocular fusion, and fast slip-recovery workflows (**Quick Re-centre**, **Level 2 Fine-tune**, and optional **Auto Re-centre**) when the frame shifts during longer sessions.

- **Flexible Hands-Free Selection Modes**
  Supports adjustable **gaze dwell** selection, a **configurable keyboard selection key** (`Spacebar` by default), and a hands-free **forehead surface-EMG muscle switch** via Arduino Uno with automatic baseline tracking and per-user calibration.

- **100% Local Hybrid Predictive Typing**
  Combines instant statistical word completion and n-grams, per-user learning profiles, spoken-phrase memory, and two local quantised language models (`Qwen2.5-0.5B-Instruct` for next-word suggestions and `Llama-3.2-3B-Instruct` for whole-sentence completions) with optional NVIDIA GPU acceleration and no cloud dependency.

- **Multi-Engine Text-to-Speech with Offline Fallback**
  Reads composed messages aloud with immediate stop/interruption controls across three selectable speech engines: natural online voices (**Edge-TTS**), on-device neural speech (**Pocket TTS**), and an always-available built-in offline fallback (**Windows SAPI**).

- **Caregiver-Friendly One-Click Supervision**
  Starts from a single launcher (`start_aac.bat`). The Flutter desktop app automatically launches, monitors, and restarts the background eye-tracking and AI services, manages clean shutdown, and enforces global emergency cursor-stop controls (`F5`, `F6`, and a physical mouse corner fail-safe).

---

## Screenshots & Interface Preview

| Gaze Keyboard & AI Predictions |
| :---: |
| <img src="assets/keyboard_ui.png" alt="Gaze Keyboard and AI Predictions" width="860"/> |
| *Gaze-optimised keyboard with word chips, full-sentence suggestions, quick phrases, and speech controls* |

| Binocular Pupil Tracking (`Eye View`) | Forehead EMG Signal & Click Setup (`EMG View`) |
| :---: | :---: |
| <img src="assets/eye_view.png" alt="Binocular Pupil Tracking and Camera Controls" width="301" height="400"/> | <img src="assets/emg_view.png" alt="Forehead EMG Signal Monitor and Click Tuning" width="406" height="400"/> |
| *Live Left & Right IR feeds with ArcFit pupil ellipses, boundary cages, and detector controls* | *Live muscle-effort waveform, threshold/release tuning, baseline tracking, and auto-calibrate* |

| Calibration & Slip-Recovery Panel | Gaze Mouse & Cursor Tuning |
| :---: | :---: |
| <img src="assets/eye_tracking_calibration.png" alt="Eye Tracking Calibration Tab" width="367" height="520"/> | <img src="assets/cursor_control.png" alt="Gaze Mouse and Cursor Tuning Tab" width="386" height="520"/> |
| *Calibration grade summary, Full Calibration, Level 2 Fine-tune, and Quick Re-centre* | *Movement filter selection, smoothing, cursor gain, blink grace period, and live gaze telemetry* |

| Dwell, Selection, Profile & GPU Settings | Multi-Engine Speech & System Management |
| :---: | :---: |
| <img src="assets/dwell_profile_gpu.png" alt="Dwell, Profile, and GPU Acceleration Settings" width="403" height="330"/> | <img src="assets/tts_others.png" alt="Text-to-Speech, Benchmark, and System Status Settings" width="413" height="330"/> |
| *Gaze/dwell toggles, dwell duration, selection-key options, user profile, and CUDA GPU acceleration* | *TTS engine & voice persona tuning, expressiveness control, evaluation mode, and System Status* |

---

## System Architecture

All components run locally on a single Windows PC and communicate over loopback HTTP (`127.0.0.1`) and OS input events:

<p align="center">
  <img src="assets/system_architecture.svg" alt="System Functional Architecture" width="860"/>
</p>

1. **Eye-Tracking Service (`Eye Tracking Module/`, port `8001`):** Captures both eye cameras, detects pupils, maps gaze coordinates to screen position, drives the smoothed Windows cursor, and translates forehead EMG contractions into selection triggers.
2. **AI Prediction & Speech Backend (`backend/`, port `8000`):** Serves low-latency word completions, full-sentence suggestions, per-user vocabulary/phrase learning, and text-to-speech synthesis.
3. **AAC Desktop Frontend (`frontend/`, Flutter Windows):** Provides the gaze-friendly keyboard, quick phrases, calibration and sensor controls, user profile switching, and automatic lifecycle supervision of both Python services.

---

## Hardware & Tech Stack

### Hardware Architecture & Components

<p align="center">
  <img src="assets/hardware_architecture.jpg" alt="Hardware Architecture Diagram" width="820"/>
</p>

<p align="center">
  <strong>Custom 3D-Printed Dual-Camera Eyeglass Frame (<a href="frame%20stl%20file/">Browse STL Files</a>)</strong><br/><br/>
  <img src="assets/frame.png" alt="3D-Printed Dual-Camera Eyeglass Frame (Front, Side, Isometric, Top Views)" width="720"/><br/>
  <em>Front, side, isometric, and top views of the custom 3D-printed binocular IR camera headset frame (<code>frame stl file/</code>)</em>
</p>

| Component | Specification | Role |
| :--- | :--- | :--- |
| **Eye Cameras (x2)** | USB 2.0 VGA camera modules (GC0308, `640x480` @ 30 FPS) | Independent close-up video stream for each eye |
| **Infrared Illumination** | 940 nm 5 mm IR LEDs (TSAL6200-type) | Dark-pupil illumination invisible to the user |
| **Headset Frame** | Custom [3D-printed eyeglass frame & camera mounts](frame%20stl%20file/) | Holds cameras steady at 20-35 mm from each eye |
| **EMG Sensor** | Muscle Sensor V3.0 with reusable surface electrodes | Captures voluntary forehead muscle contractions (battery-powered) |
| **Microcontroller** | Arduino Uno R3 (`ATmega328P`, `115200` baud USB serial) | Samples analog EMG envelope on pin `A5` and streams to the PC |
| **Host Computer** | Windows 10/11 (64-bit), 4+ CPU cores, 8+ GB RAM, ~5 GB disk | Runs the full AAC stack on CPU (optional NVIDIA CUDA GPU supported) |

### Software Stack

| Layer | Technologies Used |
| :--- | :--- |
| **Desktop UI (`frontend/`)** | Flutter (Windows Desktop), Dart 3.4+, `go_router`, `http`, `shared_preferences`, `ffi` |
| **Eye Tracker & EMG (`Eye Tracking Module/`)** | Python 3.13, OpenCV, NumPy, Pillow, Matplotlib, Tkinter, `pyserial`, Windows `ctypes` |
| **Prediction & TTS (`backend/`)** | Python 3.13, FastAPI, Uvicorn, Pydantic, `llama-cpp-python` ([`llama.cpp`](https://github.com/ggml-org/llama.cpp)), `Qwen2.5-0.5B-Instruct` (GGUF `Q8_0`), `Llama-3.2-3B-Instruct` (GGUF `Q4_K_M`), [`pocket-tts`](https://github.com/kyutai-labs/pocket-tts), [`edge-tts`](https://github.com/rany2/edge-tts), `pygame`, Windows SAPI |
| **Microcontroller Firmware (`Microcontroller code/`)** | Arduino C++ |
| **Deployment & Tooling** | PowerShell & Windows Batch automated installer (`setup_new_pc.ps1` / `.bat`) and smart launcher (`start_aac.bat`) |

---

## Getting Started

### Prerequisites

- **OS:** Windows 10 or Windows 11 (64-bit)
- **Internet (first-time setup only):** Needed once by `setup_new_pc.bat` to fetch Python packages and offline Pocket TTS voice weights
- **Building from Source (if no prebuilt `frontend/build` binary is bundled):**
  - [Flutter SDK](https://docs.flutter.dev/get-started/install/windows/desktop) (Dart SDK 3.4+) with Windows desktop support enabled
  - Visual Studio 2022 **Desktop development with C++** workload (MSVC + CMake)
- **Optional GPU Acceleration:** NVIDIA GPU with CUDA Toolkit installed (the setup script automatically falls back to CPU wheels if CUDA is not present)
- **Optional EMG Hardware:** Arduino IDE (needed once to flash `Microcontroller code/sketch_oct27a.ino` onto the Arduino Uno)

### 1. Clone the Repository

```powershell
git clone https://github.com/XhAfAn1/Augmentative-Communication-System-for-Plegia.git
cd Augmentative-Communication-System-for-Plegia
```

### 2. Download the Local Language Model Files

Because of their file size (~2.7 GB total), the quantised GGUF model weights are not stored in Git. Download both files from the link below and place them directly inside the `backend/` folder:

- **Model Bundle Download:** [Google Drive - GGUF Language Models](https://drive.google.com/file/d/1f-n9bi5S9El_n2tlzpic9hPqs-xjA_92/view)
- **Required location inside `backend/`:**
  - `backend/qwen2.5-0.5b-instruct-q8_0.gguf` (~676 MB, next-word ranking)
  - `backend/Llama-3.2-3B-Instruct-Q4_K_M.gguf` (~2.0 GB, sentence completion)

### 3. Flash the Arduino EMG Firmware *(Optional)*

If you are using the forehead surface-EMG click switch:

1. Open `Microcontroller code/sketch_oct27a.ino` in the Arduino IDE.
2. Connect the Muscle Sensor V3.0 analog output to pin **`A5`** (and `GND` to `GND`) on the Arduino Uno R3, keeping the sensor powered by its batteries.
3. Upload the sketch (`115200` baud). At runtime, the eye-tracking service automatically scans COM ports if the saved port changes.

### 4. Run One-Time Automated Setup

From the project root, inspect prerequisites first or run the full automated setup:

```bat
setup_new_pc.bat check     :: Read-only check: reports missing tools without modifying the PC
setup_new_pc.bat           :: Full setup: Python 3.13, isolated venvs, llama-cpp-python, Pocket TTS, Flutter build
```

Each Python service uses its own isolated virtual environment (`backend\venv` and `Eye Tracking Module\venv`), leaving global Python untouched.

### 5. Launch the System

```bat
start_aac.bat              :: Normal start (rebuilds Flutter app only if source files changed)
start_aac.bat rebuild      :: Force a fresh Flutter release build before launching
```

When **SynapTalk** opens, it automatically starts and supervises both the Eye-Tracking Service (`:8001`) and the AI/Speech Backend (`:8000`), and stops them cleanly when you close the window.

<details>
<summary><strong>Manual Component Startup (Developer Mode)</strong></summary>

<br/>

If you want to run or debug individual modules separately during development:

```powershell
# 1. Start the AI Prediction & TTS Backend (http://127.0.0.1:8000)
cd backend
.\venv\Scripts\python.exe main.py

# 2. Start the Eye-Tracking HTTP Service (http://127.0.0.1:8001)
cd "..\Eye Tracking Module"
.\venv\Scripts\python.exe tracker_service.py --port 8001

# 3. Run the Flutter Desktop App in debug mode
cd ..\frontend
flutter run -d windows

# Run automated Flutter widget & service tests
flutter test
```

> **Note:** `Eye Tracking Module\launcher.py` opens a standalone Tkinter control panel for testing the tracker by itself. Do **not** run `launcher.py` at the same time as the Flutter desktop app, because both will attempt to claim the USB eye cameras and port `8001`.

</details>

---

## Daily Usage & Controls

### Quick First-Run Workflow

1. **Connect Hardware:** Plug in both USB eye cameras (ideally across separate USB host controllers) and the Arduino Uno if using EMG selection.
2. **Verify Cameras (`Eye Tracking -> Sensors`):** Confirm that Left and Right cameras match the correct eyes, set orientation flips if needed, and align the eye boundary cages in **Eye View**.
3. **Calibrate (`Eye Tracking -> Calibration`):** Run a **Full Calibration** each time the headset is put on, following the static targets and smooth-pursuit paths.
4. **Configure Preferences (`Settings`):** Pick a user profile, dwell duration, selection mode (Dwell, Selection Key, or Forehead EMG), and preferred TTS engine (**Pocket TTS** or **Windows SAPI** for 100% offline use).
5. **Start Gaze Typing:** Press **`F5`** to enable gaze cursor control. If the headset slips later, trigger **Quick Re-centre** (~8 s) or **Level 2 Fine-tune** instead of repeating full calibration.

### Global Hotkeys & Safety Fail-Safes

| Control | Scope | Action |
| :--- | :--- | :--- |
| **`F5`** | System-wide | Toggle gaze mouse cursor control **ON / OFF** |
| **`F6`** | System-wide | **Emergency Stop** (immediately disables gaze cursor control) |
| **Top-Left Screen Corner** | Physical mouse | Moving the physical mouse into the top-left corner immediately disables gaze control |
| **`Spacebar`** *(configurable)* | App / EMG trigger | Triggers key selection at the current cursor target |
| **`ESC`** | Calibration overlay | Cancels an active calibration or fine-tune overlay |

---

## Safety & Prototype Notice

> [!IMPORTANT]
> - **Research Prototype:** This project is an academic engineering prototype developed for research and assistive communication exploration. It is **not** a certified medical device and has not yet undergone clinical regulatory clearance.
> - **Electrical Safety (EMG):** Always operate the surface-EMG sensor from its dedicated battery supply (or with proper USB isolation) and screen for skin sensitivity before placing adhesive/reusable electrodes on the forehead.
> - **Privacy & Offline Operation:** All eye images, user profiles, and language models run locally on the host PC. Note that the optional **Edge-TTS** voice sends spoken text to Microsoft's online speech service; switch to **Pocket TTS** or **Windows SAPI** in Settings for strictly offline and private use.
> - **Backup Communication:** For real-world AAC users, always maintain a non-electronic backup communication method (such as a printed letter or phrase board) alongside any powered assistive device.

---

## Team & Supervision

Developed as a Senior Capstone Project (**CSE400**) in the **Department of Computer Science and Engineering, East West University, Dhaka, Bangladesh**.

| Team Member | GitHub |
| :--- | :--- |
| **Md. Saiful Islam** | [@XhAfAn1](https://github.com/XhAfAn1) |
| **Abrar Khatib Lajim** | [@AbrarBb](https://github.com/AbrarBb) |
| **Umme Mukaddisa** | [@ummeMuqaddisa](https://github.com/ummeMuqaddisa) |
| **Azizullah Hadid** | `` |

**Academic Supervisor:**
[**Prof. Dr. Shamim H Ripon**](https://fse.ewubd.edu/computer-science-engineering/faculty-view/dshr), Professor, Department of Computer Science and Engineering, East West University

---

## License & Third-Party Notices

- **Repository Code License:** Distributed under the **MIT License**. See [LICENSE](LICENSE) for full terms.
- **Third-Party Models & Components:**
  - `Qwen2.5-0.5B-Instruct` is distributed under the **Apache-2.0** license.
  - `Llama-3.2-3B-Instruct` is subject to Meta's **Llama 3.2 Community License Agreement**; review its terms before redistributing model weights or commercialising derivatives.
  - [`llama.cpp`](https://github.com/ggml-org/llama.cpp) / `llama-cpp-python` and [`Pocket TTS`](https://github.com/kyutai-labs/pocket-tts) code are **MIT**-licensed (verify individual voice-card terms before redistribution).
  - [`edge-tts`](https://github.com/rany2/edge-tts) (GPL-3.0) is an unofficial client for Microsoft Edge's online read-aloud service and is included for optional research/personal convenience; offline engines (**Pocket TTS** / **Windows SAPI**) are recommended for standalone distributions.
  - The optional fallback Orlosky pupil-detection implementation is adapted from MIT-licensed open-source work by Jason Orlosky ([`JEOresearch/EyeTracker`](https://github.com/JEOresearch/EyeTracker)) with copyright attribution retained.
