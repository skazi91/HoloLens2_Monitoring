# AR Assisted Living Infrastructure Monitoring (HoloLens 2)

![Unity](https://img.shields.io/badge/Unity-2022.3.14f1-black?logo=unity)
![MRTK3](https://img.shields.io/badge/XR-MRTK3%20%7C%20OpenXR-0078D4)
![Platform](https://img.shields.io/badge/Platform-HoloLens%202%20(ARM64)-blue)
![Backend](https://img.shields.io/badge/Backend-REST%20API%20%7C%20Docker-2496ED?logo=docker)

> **Undergraduate Thesis** | Department of Electrical and Computer Engineering, University of the Peloponnese  
> **Title (GR):** *Υλοποίηση παρακολούθησης υποδομών υποβοηθούμενης διαβίωσης με χρήση τεχνολογιών επαυξημένης πραγματικότητας*  
> **Supervisor:** [TODO: Όνομα Επιβλέποντα Καθηγητή]

An Augmented Reality (AR) application for **Microsoft HoloLens 2** that enables real-time spatial monitoring of Ambient Assisted Living (AAL) infrastructure and IoT sensor telemetry.

---

## Table of Contents
- [Overview](#overview)
- [Demo & Screenshots](#demo--screenshots)
- [System Architecture](#system-architecture)
- [Tech Stack](#tech-stack)
- [API Telemetry Format](#api-telemetry-format)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Author & License](#author--license)

---

## Overview

This application bridges spatial computing with live IoT infrastructure data. Caregivers and administrators wearing a HoloLens 2 headset interact with holographic panels anchored in physical space to monitor sensor readings, inspect room states, and refresh telemetry from a containerized backend.

### Key Features
* **Adjustable Spatial UI Slate:** Ergonomic MRTK3 Slate supporting near-hand manipulation, far hand-ray interaction, and spatial pinning.
* **Interactive Virtual Buttons:** Tactile 3D MRTK3 buttons for switching views, querying specific infrastructure nodes, and triggering manual refreshes.
* **Dynamic REST API Telemetry:** Asynchronous HTTP polling (`UnityWebRequest`) and JSON deserialization for real-time status updates.
* **Dockerized Backend Integration:** Connects to a containerized backend service running on Docker Desktop for reproducible local testing.

---

## Demo & Screenshots

> [TODO: Σύρε και άφησε (drag & drop) εδώ 2-3 screenshots ή ένα σύντομο GIF από το HoloLens 2 Mixed Reality Capture. Το GitHub θα δημιουργήσει αυτόματα το link της εικόνας.]

---

## System Architecture

```mermaid
flowchart LR
    A[IoT Sensors / Simulated Nodes] --> B[Docker Backend Service\nREST API]
    B <-->|HTTP GET / JSON Telemetry| C[Microsoft HoloLens 2\nUnity 2022.3.14f1 + MRTK3]
    C --> D[Spatial Slate UI & Virtual Buttons]
```

1. **Backend Layer (Docker):** Exposes RESTful endpoints delivering live sensor states and infrastructure metrics.
2. **Networking Layer (Unity C#):** Handles asynchronous REST calls, JSON parsing, and timeout/error states without blocking the AR rendering loop.
3. **Presentation Layer (MRTK3):** Binds incoming telemetry to spatial UI elements (Slate & virtual buttons) rendered at 60 FPS on HoloLens 2.

---

## Tech Stack

| Component | Technology |
| :--- | :--- |
| **Target Device** | Microsoft HoloLens 2 (UWP / ARM64) |
| **Engine** | Unity `2022.3.14f1` (LTS) |
| **XR Toolkit** | Mixed Reality Toolkit 3 (MRTK3) & OpenXR |
| **Language** | C# (.NET Standard 2.1) |
| **Backend Runtime** | Docker Desktop & REST API |

---

## API Telemetry Format

Example JSON payload consumed by the Unity REST client:

```json
{
  "nodeId": "room-101",
  "status": "active",
  "temperature": 22.4,
  "humidity": 48,
  "timestamp": "2026-12-09T14:30:00Z"
}
```
*(Replace the block above with `[TODO: ένα πραγματικό δείγμα JSON από το API σου]`.)*

---

## Getting Started

### Prerequisites
* **Unity Hub** with **Unity 2022.3.14f1** (Universal Windows Platform Build Support)
* **Visual Studio 2022** (*Desktop development with C++* and *Universal Windows Platform development* workloads)
* **Docker Desktop** running the backend telemetry container
* **Microsoft HoloLens 2** (Developer Mode enabled) or HoloLens 2 Emulator

### 1. Start the Backend Service
Ensure the Docker container exposing the REST API is running and accessible on your local network:
* **Endpoint URL:** `http://<HOST-LOCAL-IP>:[TODO: PORT]/[TODO: ENDPOINT]`
* Verify that Windows Firewall allows inbound TCP traffic on the API port over your local Wi-Fi network.

### 2. Configure the Unity Project
1. Clone this repository and open the Unity project folder in **Unity 2022.3.14f1**.
2. Open `[TODO: Assets/Scenes/YourMainScene.unity]`.
3. Select the `[TODO: API Manager GameObject]` in the Hierarchy and set the `Base URL` field to your Docker host's local IP.

### 3. Build & Deploy to HoloLens 2
1. Open **File → Build Settings** and switch platform to **Universal Windows Platform (UWP)**.
2. Set **Target Device** to `HoloLens`, **Architecture** to `ARM64`, and **Build Type** to `D3D Project`.
3. Click **Build** and select an output folder (e.g., `Builds/`).
4. Open the generated `.sln` file in **Visual Studio 2022**.
5. Set configuration to **Release** and architecture to **ARM64**.
6. Deploy to **Device** (USB) or **Remote Machine** (HoloLens Wi-Fi IP) via `Ctrl + F5`.

---

## Project Structure

```text
├── Assets/
│   ├── Prefabs/         # MRTK3 Slate and spatial virtual button prefabs
│   ├── Scenes/          # Main AR application scene
│   ├── Scripts/         # REST API client, JSON models, UI controllers
│   └── Materials/       # Spatial UI materials and shaders
├── Packages/            # MRTK3 & OpenXR package manifests
├── ProjectSettings/     # UWP capabilities and XR Plug-in Management
└── README.md
```
*(Προσάρμοσε τα ονόματα των φακέλων αν έχεις διαφορετική δομή στο repository.)*

---

## Author & License

**Panagiotis Tsirogiannis**  
