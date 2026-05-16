# 🫀 Real-Time ECG Monitoring and Heartbeat Classification Using XGBoost on ESP32

A lightweight embedded machine learning system for real-time ECG monitoring and arrhythmia classification, deployed on the ESP32 microcontroller — no cloud required.

---

## 📌 Project Overview

This project implements a dual-mode ECG monitoring and classification system on an ESP32 microcontroller. It combines signal processing, lightweight ML inference, and a web-based visualization interface — all running locally on the device.

- **Real-time mode**: Acquires ECG signals via an AD8232 sensor, applies the Pan–Tompkins algorithm for R-peak detection, and classifies heartbeats on-device.
- **Simulation mode**: Uses preprocessed MIT-BIH ECG samples for testing and validation without hardware.

All computation happens locally on the ESP32 — zero cloud dependency, minimal latency.

---

## 🗂️ Repository Structure

```
ESP32-ECG-ML-Classifier/
│
├── ECG_Lightweight_ESP32.ipynb     # Full ML pipeline: preprocessing, SMOTE, training, export
├── workflow.png                    # System workflow diagram
├── smote_dataset.png               # Before vs After SMOTE class distribution
├── pan_tompkins.png                # Pan-Tompkins R-peak detection output
├── live_sensor.png                 # Live ESP32 sensor capture
├── pac_synthetic.png               # PAC/SVT synthetic ECG waveform
├── pvc_synthetic.png               # PVC synthetic ECG waveform
├── other_synthetic.png             # Other Abnormal synthetic ECG waveform
├── xgboost_confusion_matrix.png    # Confusion matrix of optimized XGBoost
└── README.md
```

---

## ⚙️ System Workflow

![System Workflow](workflow.png)

The pipeline covers:
1. Dataset loading (MIT-BIH Arrhythmia via Kaggle)
2. Label remapping into 4 classes
3. Class balancing with SMOTE
4. Model training and comparison
5. Export to C header (`model.h`) via `micromlgen`
6. Deployment on ESP32 with web dashboard

---

## 📊 Dataset & Preprocessing

- **Dataset**: MIT-BIH Arrhythmia Database (via Kaggle — `shayanfazeli/heartbeat`)
- **Classes**:
  | Label | Class |
  |-------|-------|
  | 0 | Normal |
  | 1 | PAC / SVT (Premature Atrial Contraction / Supraventricular Tachycardia) |
  | 2 | PVC (Premature Ventricular Contraction) |
  | 3 | Other Abnormal |

- **Class Balancing**: SMOTE (Synthetic Minority Oversampling Technique) applied to handle severe class imbalance.

![SMOTE Dataset Distribution](smote_dataset.png)

---

## 🧬 ECG Signal Samples

**PAC/SVT Waveform (Original vs Synthetic)**
![PAC Synthetic](pac_synthetic.png)

**PVC Waveform (Original vs Synthetic)**
![PVC Synthetic](pvc_synthetic.png)

**Other Abnormal Waveform (Original vs Synthetic)**
![Other Synthetic](other_synthetic.png)

---

## 🔍 Signal Processing — Pan–Tompkins Algorithm

Used in real-time mode for noise removal and R-peak detection before classification.

![Pan-Tompkins Output](pan_tompkins.png)

---

## 📡 Live Sensor Capture

![Live Sensor](live_sensor.png)

---

## 🤖 ML Models Compared

Four models were trained and evaluated for ESP32 suitability (accuracy vs. model size trade-off):

| Model | Accuracy | Macro F1 |
|---|---|---|
| XGBoost Tiny | 90.45% | 0.7662 |
| Decision Tree | 84.78% | 0.6667 |
| Random Forest | 95.14% | 0.8460 |
| Logistic Regression | 71.24% | 0.5490 |

> **Random Forest** achieved the best accuracy but is too large for ESP32 deployment.  
> **XGBoost** was chosen for its balance of performance and tiny model footprint.

---

## 🚀 Optimized XGBoost — Final Results

```
Accuracy : 91.07%
Macro F1 : 0.7770
```

| Class | Precision | Recall | F1-Score | Support |
|---|---|---|---|---|
| Normal | 0.99 | 0.91 | 0.95 | 18,118 |
| PAC/SVT | 0.35 | 0.77 | 0.48 | 556 |
| PVC | 0.73 | 0.93 | 0.82 | 1,448 |
| Other Abnormal | 0.80 | 0.94 | 0.86 | 1,770 |
| **Accuracy** | | | **0.91** | **21,892** |
| Macro Avg | 0.72 | 0.89 | 0.78 | 21,892 |
| Weighted Avg | 0.94 | 0.91 | 0.92 | 21,892 |

**XGBoost Confusion Matrix:**

![XGBoost Confusion Matrix](xgboost_confusion_matrix.png)

---

## 📦 Model Export for ESP32

The trained XGBoost model is exported to a C header file using [`micromlgen`](https://github.com/eloquentarduino/micromlgen):

```python
from micromlgen import port
c_code = port(model)
with open("model.h", "w") as f:
    f.write(c_code)
```

The generated `model.h` is flashed directly onto the ESP32 — no external ML runtime needed.

---

## 🛠️ Tech Stack

| Component | Tool / Library |
|---|---|
| Dataset | MIT-BIH via Kaggle |
| Oversampling | imbalanced-learn (SMOTE) |
| ML Training | XGBoost, scikit-learn |
| Model Export | micromlgen |
| Hardware | ESP32 + AD8232 ECG Sensor |
| Signal Processing | Pan–Tompkins Algorithm |
| Visualization | Web dashboard hosted on ESP32 |

---

## 🚀 Getting Started

### 1. Clone the repo
```bash
git clone https://github.com/chjayarajesh/ESP32-ECG-ML-Classifier.git
cd ESP32-ECG-ML-Classifier
```

### 2. Install dependencies
```bash
pip install kaggle imbalanced-learn xgboost micromlgen scikit-learn
```

### 3. Run the notebook
Open `ECG_Lightweight_ESP32.ipynb` in Google Colab or Jupyter and run all cells. The notebook will:
- Download and preprocess the MIT-BIH dataset
- Apply SMOTE balancing
- Train and compare models
- Export `model.h` for ESP32

### 4. Flash to ESP32
Copy the generated `model.h` and `samples.h` into your Arduino/ESP32 project and upload.

---

## 🧑‍💻 Author

**Ch Jaya Rajesh**  
GitHub: [@chjayarajesh](https://github.com/chjayarajesh)

---

## 📝 Abstract

The growing demand for portable and real-time cardiac monitoring systems has motivated the development of embedded ECG analysis solutions. This project presents a dual-mode ECG monitoring and classification system implemented on an ESP32 microcontroller using lightweight machine learning. The system operates in both real-time mode (AD8232 ECG sensor) and simulation mode (preprocessed ECG samples). In real-time operation, the Pan–Tompkins algorithm is used for noise removal and R-peak detection, enabling heartbeat segmentation for classification. A pre-trained lightweight XGBoost model, developed using the MIT-BIH Arrhythmia database, classifies heartbeats into Normal, PAC/SVT, PVC, and Other Abnormal categories — entirely on-device. A web-based interface hosted on the ESP32 enables real-time ECG waveform visualization and classification monitoring.

**Keywords:** XGBoost, Pan–Tompkins Algorithm, ESP32, Heartbeat Classification

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
