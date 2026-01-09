# SoccerNet Player Detection and Tracking Pipeline

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-2.0%2B-orange)
![YOLO](https://img.shields.io/badge/YOLO-11-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

This repository contains an end-to-end Computer Vision pipeline developed for the **SoccerNet-Tracking (SNMOT)** contest. The project was carried out as part of the Master's Degree in Computer Engineering at the **University of Salerno**.

The core objective is to detect and track football players in broadcast video sequences, addressing challenges like high player density, fast camera movements, and visual similarity between teammates.

## 🚀 Project Overview

The project is divided into two main tasks:

1. **Player Detection and Tracking**: Building a robust pipeline to identify and follow players across frames.


2. **Behavior Analysis**: Estimating the number of players within predefined Regions of Interest (ROI) frame-by-frame.



## 🛠️ Technical Pipeline

### 1. Object Detection (YOLO11)

We evaluated several models in **zero-shot** mode (YOLOv8s/m, YOLO11s/m) at different resolutions.

* **Resolution Impact**: Increasing input resolution to **1280px** significantly improved recall, which is critical for tracking small objects in broadcast views.


* **Refinement Strategies**: We compared a classical CV field-masking approach (using CLAHE, HSV segmentation, and Convex Hull) against **fine-tuning** .


* **Final Choice**: A fine-tuned **YOLO11s** was selected, achieving a Precision of 0.76 and a Recall of 0.85.



### 2. Multi-Object Tracking (BoT-SORT)

We integrated and tuned the **BoT-SORT** tracker.

* **Global Motion Compensation (GMC)**: Essential for handling camera pans and zooms.


* **Re-Identification (ReID)**: Experimentally disabled, as high visual similarity between teammates led to increased ID switches.


* **Final Performance**: The pipeline achieved a **HOTA@0.50 of 0.76** on the full test set.



### 3. Behavior Analysis

A dedicated module processes tracking data to count players within specific field areas defined in a `roi.json` file, using the bounding box base-center as the reference point.

## 📊 Results Summary

### 🎯 Key Achievements

- **+28% mAP improvement** (0.6350 → 0.8171) over zero-shot baseline
- **+16% precision boost** through fine-tuning
- **HOTA@0.50: 0.76** on the full test set
- Successfully handled challenging scenarios: camera motion, player occlusions, and high density

### Detailed Metrics

| Pipeline Configuration | Precision | Recall | mAP@0.5 | Δ mAP |
| --- | --- | --- | --- | --- |
| Zero-shot (YOLO11s @ 1280px) | 0.5965 | 0.7362 | 0.6350 | baseline |
| Zero-shot + Field Mask | 0.6907 | 0.7377 | 0.6410 | +0.9% |
| **Fine-tuned YOLO11s** | **0.7666** | **0.8567** | **0.8171** | **+28.7%** |

(Data extracted from experimental logs)

## 🏃 Quick Start

### Running on Google Colab

All notebooks are designed to run directly in **Google Colab** with GPU support:

1. Open any notebook from the `scripts/` folder in Colab
2. Enable GPU: `Runtime > Change runtime type > GPU`
3. Install dependencies (included in each notebook):
   ```python
   !pip install ultralytics roboflow supervision
   ```

### Using the Fine-tuned Model

```python
from ultralytics import YOLO

# Load the fine-tuned model
model = YOLO('models/best.pt')

# Run detection
results = model.predict(
    source='path/to/video.mp4',
    imgsz=1280,
    conf=0.25
)

# Run tracking with BoT-SORT
results = model.track(
    source='path/to/video.mp4',
    imgsz=1280,
    conf=0.25,
    iou=0.7,
    tracker='configs/configurazione_finale.yaml'  # Custom BoT-SORT configuration
)
```

### Notebooks Workflow

1. **Data Preparation**: `scripts/1 - Dataset.ipynb` - Download and convert SoccerNet data
2. **Model Evaluation**: `scripts/2 - Scelta_detector.ipynb` - Compare YOLO variants
3. **Fine-tuning**: `scripts/4 - Finetuning.ipynb` - Train on SoccerNet dataset
4. **Tracking**: `scripts/5 - Script Tracking.ipynb` - Apply BoT-SORT tracking
5. **Analysis**: `scripts/6 - Generate behavior.ipynb` - Generate ROI-based statistics

## 📂 Repository Structure

```
.
├── README.md
├── configs/
│   ├── README.md                     # Configuration details
│   └── configurazione_finale.yaml    # Custom BoT-SORT tracker config
├── docs/
│   └── ArtificialVision-1.pdf        # Project documentation
├── models/
│   ├── README.md                     # Model details and usage
│   └── best.pt                       # Fine-tuned YOLO11s weights
└── scripts/
    ├── 1 - Dataset.ipynb             # Data conversion and preprocessing
    ├── 2 - Scelta_detector.ipynb     # Zero-shot model evaluation
    ├── 3 - Inferenza detector con maschera.ipynb  # Field masking approach
    ├── 4 - Finetuning.ipynb          # Model training
    ├── 5 - Script Tracking.ipynb     # BoT-SORT integration
    └── 6 - Generate behavior.ipynb   # Behavior analysis
```

### Pipeline Components

Each notebook is designed to run independently in Google Colab:

- **Dataset Preparation** (`1 - Dataset.ipynb`): Converts MOT annotations to YOLO format, handles data splits
- **Model Selection** (`2 - Scelta_detector.ipynb`): Benchmarks YOLOv8/11 variants in zero-shot mode
- **Field Masking** (`3 - Inferenza detector con maschera.ipynb`): Implements classical CV techniques (CLAHE, HSV)
- **Fine-tuning** (`4 - Finetuning.ipynb`): Trains YOLO11s on SoccerNet data, hyperparameter tuning
- **Tracking** (`5 - Script Tracking.ipynb`): Integrates BoT-SORT with GMC, evaluates HOTA metrics
- **Behavior Analysis** (`6 - Generate behavior.ipynb`): ROI-based player counting and spatial statistics

### Documentation

- `docs/ArtificialVision-1.pdf`: Comprehensive project report with methodology and results
- `models/README.md`: Model weights, performance metrics, and inference examples
- `configs/README.md`: Tracker configuration parameters and usage



## 👥 Authors

* **Maria Silvana Chiarelotto** 


* **Mario D'Aniello** 



---

Developed for the Artificial Vision course, A.Y. 2025/2026, Proff. Greco Antonio and Vento Mario.

---
