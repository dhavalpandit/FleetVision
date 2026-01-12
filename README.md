# 🚗 FleetVision – Real-Time Vehicle Speed Detection System

FleetVision is an AI-powered computer vision system designed to detect vehicles, track their movement, and estimate speed in real time from video streams. The project focuses on practical traffic monitoring use cases such as overspeed detection in urban and highway environments, with an emphasis on performance, scalability, and reliability.

---

## 🔍 Project Overview

FleetVision processes live or recorded video feeds to:
- Detect vehicles using object detection models
- Track vehicles across frames
- Estimate vehicle speed using spatial and temporal analysis
- Identify overspeed violations and generate alerts

The system is built using OpenCV and deep learning–based detection pipelines, with GPU-aware design where available to support real-time processing.

---

## ⚙️ System Architecture

1. **Video Input**
   - Live camera streams or recorded video files

2. **Vehicle Detection**
   - Deep learning–based object detection models
   - Detects cars, trucks, bikes, and other vehicles

3. **Multi-Object Tracking**
   - Tracks detected vehicles across frames
   - Maintains object identity for speed calculation

4. **Speed Estimation**
   - Uses frame-to-frame displacement and calibrated distance metrics
   - Converts pixel movement into real-world speed

5. **Overspeed Detection**
   - Compares estimated speed against predefined thresholds
   - Triggers alerts for violations

---

## 🧠 Key Features

- Real-time vehicle detection and tracking
- Accurate speed estimation from video feeds
- Overspeed violation detection
- Support for multiple simultaneous video streams
- Low-latency processing with performance-aware design
- Modular and extensible code structure

---

## 🛠️ Tech Stack

- **Language:** Python  
- **Computer Vision:** OpenCV  
- **Deep Learning:** PyTorch  
- **Object Detection:** YOLO-based models  
- **Acceleration:** CUDA (GPU-enabled environments)  
- **Data Processing:** NumPy  

---

## 🚀 Performance Highlights

- Supports **20+ concurrent video feeds**
- Achieves **95%+ detection accuracy** in controlled environments
- Reduced false positives through improved tracking and filtering
- Designed with GPU/CPU fallback logic for portability

---

## 📂 Repository Structure


FleetVision/
│
├── src/ # Core source code
│ ├── detection/ # Vehicle detection logic
│ ├── tracking/ # Object tracking algorithms
│ ├── speed/ # Speed calculation modules
│ └── utils/ # Helper functions
│
├── configs/ # Configuration files
├── scripts/ # Execution and testing scripts
├── data/ # Sample inputs (no large files)
├── requirements.txt # Python dependencies
└── README.md


---

## ⚠️ Model Weights Notice

> **Important:**  
> Pre-trained object detection model weight files are **not included in this repository** due to GitHub size constraints.

### How to use your own weights:
- Download compatible YOLO model weights (e.g., from official YOLO repositories)
- Place them in the appropriate model directory
- Update the configuration file to point to the local weights

This design choice keeps the repository lightweight while allowing flexibility in model selection.

---

## 📈 Use Cases

- Traffic monitoring systems  
- Smart city applications  
- Law enforcement speed enforcement  
- Research and academic projects in computer vision  

---

## 🔮 Future Improvements

- Improved camera calibration for higher speed accuracy
- Lane-level vehicle analysis
- Better handling of occlusions and dense traffic
- Integration with real-time dashboards
- Extended GPU optimizations

---

## 👤 Author

**Dhaval Pandit**  
Software Engineer | Machine Learning | Computer Vision  
🔗 LinkedIn: https://www.linkedin.com/in/dhaval-pandit/

---

## 📜 License

This project is intended for educational and research purposes.
