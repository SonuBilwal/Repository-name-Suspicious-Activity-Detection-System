# 🎥 Suspicious Activity Detection System

A Deep Learning-based Human Activity Recognition (HAR) system that detects suspicious activities from surveillance videos using a Long-term Recurrent Convolutional Network (LRCN).

This project analyzes uploaded surveillance videos and classifies human activities such as **Walking**, **Running**, and **Fighting**. It provides a user-friendly Streamlit interface, prediction logging, analytics dashboard, and an alert framework for suspicious activity monitoring.

---

## 🚀 Project Highlights

* Human Activity Recognition using Deep Learning
* Suspicious Activity Detection from CCTV/Surveillance Videos
* LRCN (CNN + LSTM) Architecture
* Streamlit-based Interactive Dashboard
* Video Upload and Analysis
* Prediction Logging with Timestamp Tracking
* Activity Analytics and Visualization
* Research Paper Publication (IRJMETS 2025)
* TensorFlow, Keras, OpenCV Implementation

---

## 📌 Features

### Activity Detection

* Detects human activities from uploaded videos
* Supports surveillance-style video analysis
* Predicts activity with confidence score

### Suspicious Activity Recognition

The system currently recognizes:

| Activity | Category            |
| -------- | ------------------- |
| Walking  | Normal              |
| Running  | Moderate Activity   |
| Fighting | Suspicious Activity |

### Analytics Dashboard

* Total Predictions
* Activity Distribution
* Suspicious Activity Count
* Prediction History Logs

### Logging System

* Stores activity predictions
* Maintains timestamp-based logs
* Supports monitoring and auditing

---

## 🧠 Model Architecture

This project uses a **Long-term Recurrent Convolutional Network (LRCN)**.

### CNN Component

Extracts spatial features from video frames:

* Body posture
* Human shape
* Frame-level visual patterns

### LSTM Component

Learns temporal relationships between frames:

* Motion patterns
* Sequential activity behavior
* Activity transitions

### Workflow

Video Input

↓

Frame Extraction

↓

Preprocessing

↓

CNN Feature Extraction

↓

LSTM Sequence Learning

↓

Activity Classification

↓

Prediction & Logging

---

## 🏗️ Project Structure

```text
Suspicious-Activity-Detection/
│
├── app/
│   └── streamlit_app.py
│
├── src/
│   └── suspicious_activity/
│       ├── __init__.py
│       └── prediction.py
│
├── models/
│   └── Suspicious_Activity_Detection_LRCN.h5
│
├── data/
│   └── raw/
│
├── notebooks/
│   ├── training_lrcn.ipynb
│   └── prediction_experiments.ipynb
│
├── artifacts/
│   ├── uploads/
│   ├── outputs/
│   └── logs/
│
├── docs/
│   ├── papers/
│   ├── diagrams/
│   ├── report/
│   └── ss/
│
├── requirements.txt
├── README.md
├── .gitignore
└── LICENSE
```

---

## ⚙️ Technologies Used

### Programming Language

* Python

### Deep Learning

* TensorFlow
* Keras

### Computer Vision

* OpenCV

### Data Processing

* NumPy
* Pandas

### Machine Learning

* Scikit-Learn

### Visualization

* Matplotlib

### Frontend Dashboard

* Streamlit

### Development Tools

* Google Colab
* VS Code
* Git
* GitHub

---

## 📊 Dataset

The model was trained on human activity video datasets containing activities such as:

* Walking
* Running
* Fighting

Video sequences are converted into frames and processed to learn both spatial and temporal features.

---

## 🔄 System Workflow

1. Upload Video
2. Extract Frames using OpenCV
3. Resize and Normalize Frames
4. Generate Spatial Features using CNN
5. Learn Temporal Patterns using LSTM
6. Classify Activity
7. Display Confidence Score
8. Store Prediction Logs
9. Update Analytics Dashboard

---

## 📷 Screenshots

### Home Dashboard

Add screenshot:

```text
docs/ss/home.png
```

### Activity Detection

Add screenshot:

```text
docs/ss/detection.png
```

### Prediction Logs

Add screenshot:

```text
docs/ss/logs.png
```

### Analytics Dashboard

Add screenshot:

```text
docs/ss/analytics.png
```

---

## 🚀 Installation

### Clone Repository

```bash
git clone https://github.com/kailashji24/Suspicious-Activity-Detection.git

cd Suspicious-Activity-Detection
```

### Create Virtual Environment

```bash
py -3.10 -m venv .venv
```

### Activate Environment

Windows:

```bash
.venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Application

```bash
python -m streamlit run app/streamlit_app.py
```

---

## 📈 Example Output

```text
Detected Activity: FIGHT

Confidence Score: 100%
```

Generated outputs include:

* Predicted Activity
* Confidence Score
* Activity Logs
* Dashboard Statistics

---

## 📚 Research Publication

### Investigation on Human Activity Recognition using Deep Learning

Published in:

**International Research Journal of Modernization in Engineering Technology and Science (IRJMETS)**

Volume 07 | Issue 02 | February 2025

The research paper is available in the repository under:

```text
docs/papers/
```

---

## 🎯 Applications

* Smart Surveillance Systems
* Public Safety Monitoring
* Suspicious Activity Detection
* Crime Prevention Systems
* Human Activity Recognition
* Smart City Security Solutions
* Intelligent Video Analytics

---

## ⚠️ Known Limitations

* Currently supports a limited set of activities
* Performance depends on video quality
* Email alerts require valid SMTP configuration
* Designed primarily for educational and research purposes

---

## 🔮 Future Improvements

* Real-time CCTV Stream Processing
* YOLO-Based Person Detection
* Multi-Person Activity Recognition
* Cloud Deployment
* Mobile Notifications
* Advanced Anomaly Detection
* Real-time Alert System

---

## 👨‍💻 Author

### Kailash Chaudhary

Final Year Project

Pravara Rural Engineering College, Loni

GitHub:
https://github.com/kailashji24

## 📄 License

This project is intended for academic, educational, and research purposes.

See the LICENSE file for details.
