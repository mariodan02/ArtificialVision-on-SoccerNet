# Configurations

This directory contains configuration files for the tracking pipeline.

## Tracker Configuration

- `configurazione_finale.yaml` - BoT-SORT tracker configuration with optimized parameters for SoccerNet

This configuration file includes tuned parameters for:
- Global Motion Compensation (GMC)
- Re-Identification (ReID) settings
- Tracking thresholds and matching strategies

### Usage

```python
from ultralytics import YOLO

model = YOLO('models/best.pt')

# Use custom tracker configuration
results = model.track(
    source='video.mp4',
    tracker='configs/configurazione_finale.yaml'
)
```
