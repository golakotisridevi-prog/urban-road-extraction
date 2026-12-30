# Extraction of Main Urban Roads from High-Resolution Satellite Images

A machine learning desktop application that extracts main urban roads from satellite imagery using OpenCV feature extraction and an AdaBoost classifier.

## Key Techniques
- **Canny Edge Detection** – Detects object and road edges
- **Hough Line Transform** – Identifies straight road lines
- **Local Binary Patterns (LBP)** – Extracts texture features
- **AdaBoost Classifier** – Learns and predicts road regions
- **Tkinter GUI** – Desktop interface to load datasets, train the model, and test images

## Project Files
- `RoadExtraction.py` – Main Tkinter desktop application
- `train.py` – Feature extraction and dataset preprocessing
- `test.py` / `test1.py` – Model testing and mask visualization
