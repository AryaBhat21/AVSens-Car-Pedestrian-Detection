# AVSens Car & Pedestrian Detection 🚗🚶

## 📌 Project Overview

Developed as part of the **AVSens Internship**, this project focuses on high-precision object detection for autonomous vehicle safety systems. The model is trained to identify **Cars** and **Pedestrians** in complex urban environments.

To overcome challenges like heavy rain and high-saturation night lighting, I engineered a **Grayscale + Adaptive Equalization (CLAHE)** preprocessing pipeline. This strategy allowed the model to focus on structural silhouettes rather than color noise, achieving a **93% confidence score** on crowded crosswalks.

---

## 📊 Accuracy & Performance

The model reached peak convergence at **87 epochs** using a 541-image hybrid dataset.

| Metric                   | Value                |
| ------------------------ | -------------------- |
| **mAP50 (Overall)**      | **0.821 (82.1%)**    |
| **Precision**            | **0.847**            |
| **Recall**               | **0.701**            |
| **Optimal F1 Threshold** | **0.645**            |
| **Inference Speed**      | **2.2ms** (Tesla T4) |

---

## 🚀 How to Run

To protect sensitive credentials, this repository does not include a hardcoded API key.

### 1. Dataset Access

To download the dataset used for this project:

1. Go to the **Public Roboflow Workspace**: avsens / https://app.roboflow.com/aryas-workspace-dnu6t/avsens/1
2. Select the **"Internship Version"** (or the latest stable version).
3. Click **Download Dataset** and select **"Show Download Code"**.
4. Copy the code snippet provided by Roboflow.

### 2. Execution

1. Open the provided `AVSens_Internship_Project.ipynb` in **Google Colab**.
2. Paste your copied Roboflow code into the dataset download cell to replace the placeholder cell.
3. Run the cells to reproduce the training or skip to the **Inference** section to use the pre-trained weights.

---

## 📂 Repository Structure

- **`weights/`**: Contains `best.pt` (The 0.821 mAP trained model).
- **`research_plots/`**: Full training logs, including `results.png`, `confusion_matrix.png`, and `BoxF1_curve.png`.
- **`demo images/`**: "Before and After" samples proving the effectiveness of the grayscale pipeline.
- **`AVSens_Internship_Project.ipynb`**: The complete Jupyter Notebook used for training.

---

**Author:** Arya G Bhat

**Internship Deadline:** March 3, 2026

---
