# 🚗 Driver Drowsiness Detection using YOLOv8

A real-time driver drowsiness detection system based on Computer Vision and YOLOv8. The system analyzes facial gestures to classify driver conditions into **Normal**, **Yawn**, and **Microsleep**, and provides an audio alert when drowsiness is detected.

---

## ✨ Features

- Real-time webcam detection
- YOLOv8-based object detection
- Classification into three classes:
  - Normal
  - Yawn
  - Microsleep
- Bounding box and confidence score visualization
- Audio warning when drowsiness is detected
- Streamlit-based user interface

---

## 📂 Project Structure

```text
MENGANTUK-YOLO-MAIN
│
├── model
│   └── best.pt                 # Trained YOLOv8 model
│
├── pages
│   └── Detect.py               # Detection page
│
├── alert_sound.mp3             # Warning sound
├── Welcome.py                  # Main Streamlit page
├── requirements.txt            # Project dependencies
├── LICENSE
└── README.md
```

---

## 🧠 Model Information

- Model : YOLOv8 Nano (YOLOv8n)
- Framework : Ultralytics
- Task : Object Detection
- Classes :

| ID | Class |
|----|--------|
| 0 | Alert |
| 1 | Yawn |
| 2 | Microsleep |

---

## 📊 Performance

| Metric | Score |
|---------|--------|
| Precision | 95.6% |
| Recall | 97.5% |
| mAP50 | 98.2% |
| mAP50-95 | 76.4% |
| Inference Speed | 1.07 ms/frame |

---

## 🛠 Tech Stack

- Python
- YOLOv8
- Ultralytics
- OpenCV
- Streamlit
- NumPy

---

## 📦 Installation

Clone this repository:

```bash
git clone https://github.com/username/MENGANTUK-YOLO-MAIN.git
cd MENGANTUK-YOLO-MAIN
```

Install required libraries:

```bash
pip install -r requirements.txt
```

---

## 🚀 Run Application

Start Streamlit:

```bash
streamlit run Welcome.py
```

Then open:

```text
http://localhost:8501
```

---

## 🔍 Detection Workflow

```text
Webcam Input
      ↓
YOLOv8 Model (best.pt)
      ↓
Face Detection
      ↓
Classification
(Alert / Yawn / Microsleep)
      ↓
Bounding Box + Confidence Score
      ↓
Audio Alert
```

---

## 📁 Dataset Information

- Total Images: 2284
- Image Size: 640×640 pixels
- Format: YOLO
- Classes:
  - Alert
  - Yawn
  - Microsleep

Dataset consists of various lighting conditions including:

- Daytime
- Nighttime
- Low-light conditions

---

## 🎯 Research Objective

To develop a real-time driver drowsiness detection system using YOLOv8 that can recognize signs of drowsiness accurately and efficiently, helping to reduce traffic accidents caused by driver fatigue.

---

## 👨‍💻 Authors

**Ananta Surya Pratama**  
**Rio Fardinan**  
**Destyasti Sri Puspito Widi**

Department of Informatics Engineering  
Faculty of Computer Science  
Universitas Dian Nuswantoro  
2025

---

## 📜 License

This project is licensed under the MIT License.