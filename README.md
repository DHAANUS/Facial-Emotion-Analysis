# Facial Emotion Recognition with YOLO

This project applies **YOLO (You Only Look Once)** object detection to perform **facial emotion recognition**.  
The model is trained on a custom dataset of facial expressions and predicts emotions such as **Anger, Sadness, Fear**, etc.

---

## Project Overview
- **Model**: YOLOv5 / YOLOv11 fine-tuned on custom emotion dataset.  
- **Dataset**: Custom `Facial_data/` folder with labeled images for emotions.  
- **Task**: Detect faces and classify the expressed emotion.  
- **Framework**: PyTorch + OpenCV + Matplotlib.  

---

## Key Features
- Trained YOLO on custom **emotion dataset**.  
- Real-time or image-based emotion detection.  
- Bounding box visualization with class labels + confidence scores.  
- Supports multiple emotions (Anger, Sadness, Fear, etc.).  

---

## Training & Inference
### Training
```bash
# Example YOLO training command
!python train.py --img 640 --batch 16 --epochs 50 --data data.yaml --weights yolov5s.pt --name face_emotion_model
