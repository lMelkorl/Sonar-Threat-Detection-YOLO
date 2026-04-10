# Sonar-Based Underwater Threat Detection with YOLOv8

> End-to-end deep-learning prototype for detecting divers, ROVs and suspicious underwater objects in Multibeam Forward-Looking Sonar (MFLS) imagery, trained on the open-source **UATD** dataset.

<p align="center">
  <img src="assets/0.png" width="85%" alt="Sample detections"/>
</p>

<p align="center">
  <img src="assets/1.png" width="48%" alt="Validation predictions"/>
  <img src="assets/2.png" width="48%" alt="Validation predictions"/>
</p>

<p align="center">
  <img src="assets/confusion_matriks.png" width="70%" alt="Confusion matrix"/>
</p>

---

## Motivation

Harbours, shipyards, naval bases and critical coastal facilities are vulnerable to asymmetric underwater threats such as combat divers, limpet-mine placement, IEDs and unmanned underwater vehicles (SDVs/ROVs). Real-world **Diver Detection Sonar (DDS)** systems counter these threats by classifying and tracking targets inside noisy acoustic imagery.

This project reproduces — at small scale, with open-source tools — the acoustic-image interpretation stage of a DDS pipeline: data preparation, transfer learning, evaluation and a demo interface.

## Why it is hard

Sonar images are not photographs:

- Targets are only a handful of pixels wide, with blurred edges
- Heavy reverberation, shadows and speckle noise
- Class imbalance and limited labelled data
- High false-alarm cost (confusing a diver with a fish school or buoy)

Classical image processing is insufficient, which is why a CNN-based object detector is used.

## Dataset

**UATD — Underwater Acoustic Target Detection** (Tritech Gemini 1200ik, MFLS).
9000+ images, 10 classes, originally in Pascal VOC XML format. The notebook converts the annotations to YOLO format and creates train/val splits automatically.

| ID | Class         |
|----|---------------|
| 0  | ball          |
| 1  | circle cage   |
| 2  | cube          |
| 3  | cylinder      |
| 4  | human body    |
| 5  | metal bucket  |
| 6  | plane         |
| 7  | rov           |
| 8  | square cage   |
| 9  | tyre          |

Dataset source: [Kaggle — UATD Dataset](https://www.kaggle.com/datasets/mazenkhaled202201534/underwater-acoustic-target-detection-uatddataset)

## Model

- **Architecture:** YOLOv8-nano (`yolov8n.pt`) fine-tuned on UATD
- **Framework:** Ultralytics
- **Image size:** 640
- **Epochs:** 50 (early-stopping patience = 15)
- **Batch:** 16
- **Transfer learning:** COCO-pretrained weights → sonar domain

## Results

After 50 epochs on the validation split:

| Metric          | Value  |
|-----------------|--------|
| Precision       | 0.945  |
| Recall          | 0.926  |
| mAP@0.5         | 0.959  |
| mAP@0.5:0.95    | 0.547  |

Training curves, confusion matrix and PR/F1 plots are saved under [`detect/uatd_sonar_model/`](detect/uatd_sonar_model).

## Repository layout

```
.
├── assets/                       # images used in this README
├── src/
│   └── sonnarUATD.ipynb          # main notebook (training + evaluation)
└── detect/
    └── uatd_sonar_model/
        ├── weights/best.pt       # best checkpoint
        ├── results.csv           # epoch-by-epoch metrics
        ├── confusion_matrix.png
        ├── BoxPR_curve.png
        └── val_batch*_pred.jpg   # qualitative results
```

## How to run

The notebook was developed on **Google Colab** and automatically downloads the dataset via `kagglehub`.

```bash
# Local (optional)
pip install ultralytics kagglehub scikit-learn
jupyter notebook src/sonnarUATD.ipynb
```

Inference with the trained checkpoint:

```python
from ultralytics import YOLO

model = YOLO("detect/uatd_sonar_model/weights/best.pt")
results = model.predict("path/to/sonar_image.png", conf=0.25, save=True)
```

## Pipeline

1. **Data ingestion** — download UATD from Kaggle
2. **Conversion** — VOC XML → YOLO txt, train/val split
3. **Training** — YOLOv8n transfer learning
4. **Evaluation** — precision / recall / mAP, confusion matrix, per-class curves
5. **Qualitative check** — random validation predictions with bounding boxes, highlighting the `human body` class as the highest-priority target

## Out of scope (future work)

A production DDS is much more than a detector. The following stages were intentionally left outside this prototype:

- Raw acoustic signal processing (beamforming, matched filtering)
- Real-time multi-target tracking (Kalman, JPDA, MHT)
- Multi-sensor fusion and geo-referencing
- Operator console with alerting, logging and range/bearing overlays
- Threat-level reasoning and rule-based false-alarm suppression

## License

Released for research and educational purposes. UATD dataset is subject to its own license — please refer to the original source.
