# Adaptive Traffic Signal Control System using YOLOv8

An end-to-end **adaptive traffic signal control simulation** using **YOLOv8 (nano)** for real-time vehicle detection and a **fairness-aware control algorithm** for green-light allocation.

This project demonstrates how computer vision + adaptive decision logic can outperform fixed-timing signals by improving:
- ✅ Throughput (vehicles cleared faster)
- ✅ Fairness (prevents starvation of any direction)
- ✅ Adaptability (dynamic traffic patterns handled automatically)

---

## Project Overview

Urban traffic congestion wastes fuel, increases pollution, and causes unfair delays when traditional signals run on **static schedules**. This system uses:
- a camera-based **vehicle counting module (YOLOv8)** and
- a **priority-based adaptive signal controller**
to allocate green time dynamically per direction.

The simulation runs for four directions:
- North
- South
- East
- West

---

## Key Features

### 1) Vehicle Detection (YOLOv8n)
- Uses YOLOv8 Nano pretrained model: `yolov8n.pt`
- Detects and counts: car, motorcycle, bus, truck
- Confidence threshold: `0.5`

Tracked vehicle classes:
- `{2: car, 3: motorcycle, 5: bus, 7: truck}`

---

### 2) Adaptive Signal Control Logic
The controller follows this logic per cycle:

1. Collect vehicle counts from all 4 directions.
2. Check fairness: if any direction has waited ≥ 10 cycles, mark as **starved**.
3. If starved directions exist → give priority to the most congested among them.
4. Otherwise:
   - choose the direction with highest vehicle count
   - enforce max 3 consecutive greens per direction
   - require at least 1 vehicle to prioritize
5. Update simulation state and clear processed frame/image.

---

### 3) Fairness Guarantee
This project explicitly ensures:

> No direction waits more than **10 cycles**.

This is achieved by maintaining a fairness window and overriding priorities when starvation is detected.

---

### 4) Simulation + Dashboard Analytics
After simulation, the system generates:
- cycle-by-cycle logs
- per-direction performance summaries
- fairness statistics
- comprehensive visualizations dashboard

---

## Parameters (Config)

| Parameter | Meaning | Value |
|----------|---------|------|
| `MAX_GREEN_CONSECUTIVE` | Limits monopolization | 3 |
| `FAIRNESS_WINDOW` | Max wait time allowed | 10 cycles |
| `MIN_VEHICLES_TO_PRIORITIZE` | Minimum vehicles to be eligible | 1 |
| `CONFIDENCE_THRESHOLD` | YOLO confidence filter | 0.5 |

---

## Project Structure
├── traffic_signal_simulation.py # Main simulation + detection pipeline
├── Report Yolo v8n.pdf # Report (motivation, algorithm, results)


---

## Installation

Install dependencies:

```bash
pip install ultralytics opencv-python-headless pandas matplotlib pillow numpy seaborn tabulate
