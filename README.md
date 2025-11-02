# 🚦 Traffic Sign Recognition using YOLOv8

A deep learning project that detects traffic lights and road signs from videos or images using YOLOv8.

## 🧠 Model Info
- 15 classes (Speed Limits, Stop, Red/Green Light)
- Trained for 25 epochs on custom dataset
- Framework: Ultralytics YOLOv8

## ⚙️ Run Prediction
```bash
pip install ultralytics
yolo detect predict model=best.pt source=test_sign.jpg
