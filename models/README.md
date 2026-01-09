# Models

This directory contains the trained models for the SoccerNet tracking pipeline.

## Fine-tuned YOLO11s

This directory contains the fine-tuned YOLO11s model weights (`.pt` files) obtained from the training process in `scripts/4 - Finetuning.ipynb`.

### Model Performance:
- **Precision**: 0.7666
- **Recall**: 0.8567
- **mAP@0.5**: 0.8171

### Usage:
```python
from ultralytics import YOLO

# Load the fine-tuned model
model = YOLO('models/best.pt')

# Run inference
results = model.predict('path/to/video.mp4', imgsz=1280)
```
