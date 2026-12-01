# SafeSense AI Agent 🤖

The **SafeSense AI Agent** is the AI-powered hazard detection component of [SafeSense](https://github.com/Hardyik/SafeSense). It analyzes submitted images using trained computer vision models to automatically identify dangerous situations such as **floods, general hazards, and fire/building-related hazards**.

## 🌟 Features

* 🤖 **AI Hazard Detection** – Analyze uploaded images to detect possible hazards.
* 🌊 **Flood Detection** – Identify flood-related situations.
* 🔥 **Fire & Building Hazard Detection** – Detect fire and building-related hazards.

## 🛠️ Technologies Used

* **Python**
* **Ultralytics YOLO**
* **OpenCV**

## 🤖 AI Models

The AI agent relies on trained YOLO models for hazard detection:

```text
ai_model/
├── flood_best.pt
├── hazard_best.pt
└── hazard_fire_building_best.pt
```

* `flood_best.pt` – Detects flood-related hazards.
* `hazard_best.pt` – Detects general hazards.
* `hazard_fire_building_best.pt` – Detects fire and building-related hazards.

## ⚙️ How It Works

The AI detection pipeline follows this flow:

```text
Input Image
  ↓
AI Model (YOLO)
  ↓
Hazard Detection (Flood / General Hazard / Fire & Building)
  ↓
Detection Result
```

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Hardy-ik/safesense-agent.git
cd safesense-agent
```

### 2. Create a Virtual Environment

#### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

#### macOS / Linux

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

## 📸 Example Use Case

Imagine a user captures an image of a flooded road:

1. The image is passed to the SafeSense AI Agent.
2. The YOLO model analyzes the visual content of the image.
3. The agent identifies the hazard (e.g., flood, general hazard, or fire/building hazard).
4. The detection result is returned for safety reporting and response.

## 🎯 Goal

The goal of the SafeSense AI Agent is to use **AI-based image analysis** to make hazard identification faster, more accurate, and easier to integrate into disaster-safety workflows.

## 🔮 Future Improvements

* More hazard detection models
* Support for more types of natural and man-made hazards

## 👨‍💻 Project

**SafeSense AI Agent**  
AI-powered hazard detection module for SafeSense.

* Agent Repository: https://github.com/Hardy-ik/safesense-agent
* Main SafeSense Repository: https://github.com/Hardyik/SafeSense
