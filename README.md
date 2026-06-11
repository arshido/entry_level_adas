# Computer Vision ADAS Framework
# 🖥️ Advanced ADAS Computer Vision Core (Window-Filtering Matrix)

![Python](https://img.shields.io/badge/python-3.12-blue.svg)
![Ultralytics](https://img.shields.io/badge/ultralytics-yolo11-orange.svg)
![OpenCV](https://img.shields.io/badge/opencv-4.x-green.svg)
![License](https://img.shields.io/badge/license-MIT-purple.svg)

An independent, multi-threaded edge computing framework designed for real-world automotive assistance deployment. This system integrates deep-learning-based vehicle tracking and high-frequency kinematic processing loops to build an automated, safety-critical driving assessment layer. By incorporating structural window bounding filters and distance validation overrides, the platform effectively mitigates common camera sensor anomalies like long-range noise tracking and passing-traffic alert corruption.

---

## 💡 What the Project Actually Does (System Overview)

This project simulates the core perception and warning logic found in modern vehicle **Advanced Driver Assistance Systems (ADAS)**. When paired with a front-facing vehicle dashcam stream, the system acts as a live digital co-pilot that scans the environment, monitors road safety parameters, and bridges high-level vision logic with real-world vehicle controls.

### The Live Execution Flow:
1. **Multi-Threaded Video Ingestion:** The engine continuously ingests real-time driving frames asynchronously to maintain high performance and maximize hardware processing speeds.
2. **Object Tracking & Classification:** Using deep learning inference, the framework dynamically detects and isolates vehicles (cars, trucks, motorcycles, buses) moving across the scene, instantly mapping individual tracking IDs onto them as they traverse traffic.
3. **The Ego-Lane Safety Window:** The algorithm maps a strict driving corridor right down the center of the camera’s viewport (35% to 65% of screen width). This represents the host car's actual lane.
4. **Kinematic Telemetry & Collision Risk Math:** The software tracks the width expansion rate of vehicles inside this corridor frame-by-frame. If a vehicle directly ahead is growing larger too fast, it mathematically evaluates a **Time-to-Collision (TTC)** window.
5. **Dynamic Alert Triggers:** If the calculated TTC falls below a safe stopping threshold (2.5 seconds), a massive red dashboard alarm flashes on the driver's screen. Simultaneously, if a vehicle ahead shifts off-center, the system calculates lateral path deviations to signal drift warnings.
6. **Simulated Vehicle Communication (CAN Bus Logs):** Beyond visual graphics, the system translates these alerts into low-level automotive language. It logs timestamped hexadecimal data packets simulating actual messages broadcasting across a vehicle's inner communication network—sending emergency brake demands (`0x6F0`) or steering correction requests (`0x6F1`) straight to simulated vehicle actuators.

---

## ⚠️ Real-World Edge Cases & Problems Faced

Deploying vanilla object detection and tracking algorithms out-of-the-box onto real-world highway footage reveals massive engineering faults. During the initial development phases of this pipeline, three systematic problems completely broke the reliability of the safety layers:

* **Long-Range Signal Noise:** Distant vehicles near the horizon line occupy tiny pixel footprints. Environmental heat haze, road bumps, and minor camera vibrations cause these tiny bounding boxes to rapidly shift or shake by a couple of pixels. A naive mathematical algorithm catches these tiny structural spikes and misinterprets them as high-speed collision threats, triggering severe false braking commands while the highway ahead is completely clear.
* **Overtaking Lateral Obstruction:** When a fast vehicle passes the host car closely on the left or right side, standard segmentation and tracking masks cluster heavily across the periphery of the frame. This erratic peripheral density skews the spatial center averages, making the vehicle's electronic steering logic believe it is violently drifting off the road, resulting in a system command that actively steers the vehicle directly *into* the overtaking passing car.
* **Adjacent Traffic Blindspots:** Highway curves or multi-lane roads naturally position safe, non-hazardous traffic directly within the forward line-of-sight of a dashboard camera lens. Without structural lane prioritization, cars completely locked into their own parallel lanes drop the system's defensive thresholds, flagging endless, unwanted forward emergency brake alarms for vehicles posing zero immediate danger.

---

## 📂 Project Architecture

The architecture maintains a clean separation of concerns, decoupling asynchronous file I/O operations from deep inference matrices:

```text
├── config/
│   └── settings.yaml          # Core pipeline constants, confidence scales, class arrays
├── src/
│   ├── __init__.py            # Package initialization marker
│   ├── stream_handler.py      # Background multi-threaded queue frame processor
│   ├── telemetry.py           # Geometric coordinate filters and TTC calculation matrices
│   ├── visualizer.py          # Production HUD cockpit telemetry dashboard overlay
│   └── can_bus.py             # Hexadecimal network logger (Simulating IDs 0x6F0 / 0x6F1)
└── main.py                    # Master pipeline orchestrator and synchronization loop
