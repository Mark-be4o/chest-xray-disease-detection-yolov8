# Chest X-ray Disease Detection with YOLOv8

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Ultralytics](https://img.shields.io/badge/Ultralytics-YOLOv8-00FFFF)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)

Object detection of 13 chest X-ray findings with a YOLOv8n model trained on the ChestX-Det dataset: box-format conversion, train/validation split, training, per-class evaluation on the held-out test split and prediction visualisation.

> **Educational project, not for clinical use.** The model has not been validated for diagnosis and performance is modest.

## Highlights

- Converts the dataset's corner-format boxes to normalised YOLO labels; images with no findings get empty label files.
- Train / validation / test = 2,572 / 453 / 553 images. The validation set is carved from the original train split, and the official test split is evaluated once at the end.
- YOLOv8n (3.0M parameters), 50 epochs at 640 px, batch 16, trained in about 1 hour on a Colab T4.

## Dataset

[ChestX-Det (Kaggle)](https://www.kaggle.com/datasets/metformin/chexdet-image-and-annotations): 3,025 training and 553 test images with box annotations for 13 findings. Not included in this repo; the notebook downloads it with `kagglehub`.

## Results

Evaluated on the 553-image test split (1,734 boxes), from the saved notebook output:

| Metric | Value |
|---|---|
| mAP50 | 0.360 |
| mAP50-95 | 0.194 |
| Mean precision | 0.407 |
| Mean recall | 0.381 |

Per-class AP50: best are Cardiomegaly 0.704, Emphysema 0.650 and Consolidation 0.587; weakest are Pneumothorax 0.181, Nodule 0.191 and Mass 0.197. Validation mAP50 during training was 0.352, so test and validation agree.

## Limitations

- Modest accuracy overall and uneven across classes; rare classes are detected poorly.
- Only the smallest YOLOv8 variant was trained, with default hyperparameters and a single run.
- The train/validation split is random over images; patient identifiers are not available, so patient overlap cannot be excluded.

## Project structure

```
chest-xray-disease-detection-yolov8/
├── chest_xray_detection_yolov8.ipynb
├── requirements.txt
└── README.md
```

## Getting started

```bash
git clone https://github.com/Mark-be4o/chest-xray-disease-detection-yolov8.git
cd chest-xray-disease-detection-yolov8
pip install -r requirements.txt
jupyter notebook
```

The notebook was run on Google Colab with a GPU. Downloading the data with `kagglehub` may require Kaggle credentials; outputs are written to `/content`.

## Next steps

- Try larger YOLOv8 variants, longer training and class-balancing strategies.
- Compare against other detectors and report confidence intervals over several runs.

## License

MIT, see [LICENSE](LICENSE).

## Author

Mark Ayman · [GitHub](https://github.com/Mark-be4o)
