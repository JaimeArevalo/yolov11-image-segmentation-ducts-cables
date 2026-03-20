# 🧠 YOLOv11 Ducts & Cables Segmentation

This repository contains a **custom image segmentation project** built using **Ultralytics YOLOv11**, designed to detect and segment **ducts and electrical cables** in industrial or construction environments.  
The model enables automated analysis and visual inspection for safety, maintenance, and documentation applications.

---

## 🚀 Project Overview

- **Framework:** [Ultralytics YOLOv11](https://github.com/ultralytics/ultralytics)
- **Task:** Instance Segmentation
- **Model:** `best.pt` (trained from `yolo11n-seg.pt`)
- **Dataset:** Custom dataset (`Ducts/` and `dataset_output_augmentations/`)
- **Epochs:** 20
- **Image Size:** 512 × 512
- **Device Used:** CPU
- **Augmentations:** RandAugment, flips, scaling, translations
- **Output Directory:** `runs/segment/train/`

---

## 📂 Repository Structure

YOLOv11-Ducts-Cables-Segmentation/
│
├── Ducts/ # Dataset folder
├── dataset_output_augmentations/ # Augmented dataset outputs
├── best.pt # Final trained model
├── requirements.txt # Python dependencies
├── .gitignore # Git ignore configuration
└── README.md # Project documentation

---

## ⚙️ Installation

1. **Clone this repository:**
   ```bash
   git clone https://github.com/<your-org-or-user>/YOLOv11-Ducts-Cables-Segmentation.git
   cd YOLOv11-Ducts-Cables-Segmentation
   Create a virtual environment (recommended):
   ```

```
python -m venv venv
venv\Scripts\activate
```

Install dependencies:

```
pip install -r requirements.txt
```

---

## 🧩 Training Configuration

The model was trained using the following key parameters:

Parameter Value
Base model yolo11n-seg.pt
Task Segmentation
Epochs 20
Image size 512
Batch size 1
Optimizer Auto
Device CPU
Data file yolo_dataset/dataset.yaml

---

## 🔍 Run Inference

To test the trained model on new images:

```
yolo predict model=best.pt source=path/to/images save=True
```

This will generate segmented predictions and save them inside the runs/predict-seg/ directory.

## 📊 Results

Training and validation metrics (mAP, precision, recall) and segmentation masks are available under:

```
runs/segment/train/
```

You can visualize them using:

```
yolo val model=best.pt data=yolo_dataset/dataset.yaml
```

## 📜 License

This repository is for internal research and evaluation purposes.
For commercial or production use, please contact the repository owner.