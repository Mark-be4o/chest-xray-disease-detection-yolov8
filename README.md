# Chest Xray Disease Detection Yolov8

Chest X-ray disease detection with YOLOv8 on the ChestX-Det dataset.

## What it does

Object detection pipeline for chest X-ray findings: converts the dataset's corner-format boxes to YOLO format, builds the train/val folder structure, writes the Ultralytics data.yaml and trains a YOLOv8 model in Google Colab.

## Files

- `chest_xray_detection_yolov8.ipynb`

## Tools

Ultralytics YOLOv8, PyTorch, pandas, matplotlib, Pillow, kagglehub

## Dataset

[ChestX-Det (Kaggle)](https://www.kaggle.com/datasets/metformin/chexdet-image-and-annotations)

The dataset is not included in this repo.

## Results

The saved notebook copy has no recorded metrics. Run it to reproduce them.

## How to run

1. Open the notebook in Google Colab or Jupyter.
2. Install dependencies: `pip install -r requirements.txt`.
3. Download the dataset from the link above (some notebooks fetch it with `kagglehub`, which asks for Kaggle credentials) and update the data path if needed.
4. Run all cells.

## Author

Mark Ayman
