# Segmentation Comparison on NuInsSeg Dataset

A comparative study of **Detectron2 (Mask R-CNN)** and **YOLOv8-seg** for nuclei instance segmentation on the [NuInsSeg](https://www.kaggle.com/datasets/ipateam/nuinsseg) dataset.

---

## Table of Contents
- [Dataset](#dataset)
- [Sample Training Images](#sample-training-images)
- [Project Structure](#project-structure)
- [Model 1: Detectron2 (Mask R-CNN)](#model-1-detectron2-mask-r-cnn)
- [Model 2: YOLOv8 Instance Segmentation](#model-2-yolov8-instance-segmentation)
- [Results Comparison](#results-comparison)
- [How to Run](#how-to-run)
- [Push to GitHub](#push-to-github)

---

## Dataset

This project uses the **NuInsSeg** (Nuclei Instance Segmentation) dataset, a large-scale benchmark for nuclei instance segmentation in H&E-stained histological images.

> **Paper**: [A Comprehensive Dataset for Nuclei Instance Segmentation of H&E Stained Histological Images](https://arxiv.org/abs/2308.01760)  
> **Source**: [Kaggle — NuInsSeg](https://www.kaggle.com/datasets/ipateam/nuinsseg)

### Dataset Overview

<p align="center">
  <img src="NuInsSeg_Dataset.png" alt="NuInsSeg Dataset Overview" width="700"/>
</p>

> For more details, see [NuInsSeg_Dataset.pdf](NuInsSeg_Dataset.pdf).

### Key Statistics

| Property | Value |
|----------|-------|
| **Total Nuclei** | 30,000+ manually segmented |
| **Image Patches** | 665 H&E-stained patches |
| **Image Size** | 512 × 512 pixels |
| **Organs Covered** | 31 human and mouse organs |
| **Classes** | 1 (Nuclei) |

### Data Split

| Split | Images |
|-------|--------|
| **Train** | 532 |
| **Validation** | 133 |

### Tissue Types

The dataset covers a wide variety of human and mouse tissue types:

**Human tissues**: cerebellum, cerebrum (brain), colon (rectum), epiglottis, jejunum, kidney, liver, lung, melanoma, muscle, oesophagus, palatine tonsil, pancreas, peritoneum, placenta, salivary gland, spleen, stomach (cardia & pylorus), testis, tongue, umbilical cord, urinary bladder

**Mouse tissues**: cerebellum, cerebrum, colon, epiglottis, lung, melanoma, muscle, peritoneum, stomach (cardia & pylorus), testis, umbilical cord, urinary bladder

The dataset is converted into two formats for the two models:
- **COCO format** (`COCO_dataset/`) — used by Detectron2
- **YOLO format** (`yolo_dataset/`) — used by YOLOv8

---

## Sample Training Images

Below are examples of H&E-stained image patches from the training set across different tissue types:

| Human Bladder | Human Brain | Human Kidney |
|:---:|:---:|:---:|
| ![bladder](yolo_dataset/train/images/human_bladder_01.png) | ![brain](yolo_dataset/train/images/human_brain_1.png) | ![kidney](kidney.png) |

| Human Liver | Human Cerebellum | Human Epiglottis |
|:---:|:---:|:---:|
| ![liver](yolo_dataset/train/images/human_liver_01.png) | ![cerebellum](yolo_dataset/train/images/human_cerebellum_1.png) | ![epiglottis](yolo_dataset/train/images/human_epiglottis_1.png) |

---

## Project Structure

```
├── Detectron2_Instance_Nuclei.ipynb   # Detectron2 training & evaluation notebook
├── YOLO_V8_Instance_Nuclei.ipynb      # YOLOv8 training & evaluation notebook
├── output_objects.csv                 # Detectron2 morphological measurements
├── NuInsSeg_Dataset.pdf               # Dataset paper
├── NuInsSeg_Dataset.png               # Dataset overview figure
├── Detectron2_on_NuInsSeg.png         # Detectron2 result visualization
├── Yolov8_on_NuInsSeg.png            # YOLOv8 result visualization
├── kidney.png                         # Sample test image
├── COCO_dataset/                      # COCO-format annotations
│   ├── train/coco_annotations.json
│   └── val/coco_annotations.json
├── yolo_dataset/                      # YOLO-format labels & images
│   ├── train/
│   └── valid/
├── Detectron2_Result/                 # Detectron2 training outputs
│   ├── config-5k_iter.yaml
│   └── metrics.json
└── Yolo_Result/                       # YOLOv8 training outputs
    ├── results.csv
    ├── results.png
    ├── args.yaml
    ├── data.yaml
    ├── confusion_matrix.png
    └── weights/
        ├── best.pt
        └── last.pt
```

---

## Model 1: Detectron2 (Mask R-CNN)

### Architecture

- **Model**: `mask_rcnn_R_50_FPN_3x` — Mask R-CNN with **ResNet-50 + FPN** backbone
- **Pre-trained weights**: COCO model zoo (transfer learning)
- **Framework**: [Detectron2](https://github.com/facebookresearch/detectron2)

### Training Configuration

| Parameter | Value |
|-----------|-------|
| NUM_CLASSES | 1 (Nuclei) |
| IMS_PER_BATCH | 2 |
| BASE_LR | 0.00025 |
| MAX_ITER | 5,000 |
| ROI_HEADS.BATCH_SIZE_PER_IMAGE | 256 |
| SCORE_THRESH_TEST | 0.2 |

### Inference Results

<p align="center">
  <img src="Detectron2_on_NuInsSeg.png" alt="Detectron2 Results" width="700"/>
</p>

### Training Metrics (Final — Iteration 1000)

| Metric | Value |
|--------|-------|
| total_loss | 1.4514 |
| loss_cls | 0.3228 |
| loss_box_reg | 0.5378 |
| loss_mask | 0.3458 |
| fast_rcnn/cls_accuracy | 84.96% |
| mask_rcnn/accuracy | 84.34% |

### Post-processing Pipeline

The Detectron2 pipeline includes morphological analysis using `skimage.regionprops`:
- Nuclei **area**, **centroid**, and **bounding box** extraction
- Per-tissue type statistics (average nuclei count, area distributions)
- Human vs. mouse comparison plots
- Results saved to `output_objects.csv`

---

## Model 2: YOLOv8 Instance Segmentation

### Architecture

- **Model**: `yolov8n-seg` — YOLOv8 **Nano** segmentation variant
- **Pre-trained weights**: `yolov8n-seg.pt` (transfer learning)
- **Framework**: [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics)

### Training Configuration

| Parameter | Value |
|-----------|-------|
| Task | Instance Segmentation |
| Epochs | 50 |
| Batch size | 4 |
| Image size | 512 |
| Learning rate (lr0) | 0.01 |
| Optimizer | auto |
| Augmentation | mosaic, fliplr, scale, HSV |
| IoU threshold | 0.7 |

### Inference Results

<p align="center">
  <img src="Yolov8_on_NuInsSeg.png" alt="YOLOv8 Results" width="700"/>
</p>

### Final Evaluation Metrics (Epoch 50)

| Metric | Bounding Box | Mask |
|--------|:------------:|:----:|
| **mAP@50** | **0.8317** | **0.8027** |
| **mAP@50-95** | **0.4699** | **0.3956** |
| **Precision** | 0.8254 | 0.8090 |
| **Recall** | 0.7473 | 0.7246 |

### Training Curves

<p align="center">
  <img src="Yolo_Result/results.png" alt="YOLOv8 Training Curves" width="700"/>
</p>

### Confusion Matrix

<p align="center">
  <img src="Yolo_Result/confusion_matrix_normalized.png" alt="Confusion Matrix" width="500"/>
</p>

---

## Results Comparison

| Metric | Detectron2 (Mask R-CNN) | YOLOv8n-seg |
|--------|:----------------------:|:-----------:|
| **Backbone** | ResNet-50 + FPN | YOLOv8 Nano |
| **Training** | 5K iterations | 50 epochs |
| **Batch size** | 2 | 4 |
| **Image size** | Default | 512 |
| **Learning rate** | 0.00025 | 0.01 |
| **mAP50 (bbox)** | ~0.72 | **0.8317** |
| **mAP50 (mask)** | — | **0.8027** |
| **Mask accuracy** | 84.34% | — |
| **Classification accuracy** | 84.96% | — |
| **Output** | Pixel-level masks + morphology | Bbox + segmentation masks |

Both models demonstrate strong performance on nuclei instance segmentation. **YOLOv8** achieves higher mAP scores, while **Detectron2** provides richer pixel-level morphological analysis through `regionprops`.

---

## How to Run

Both notebooks are designed to run on **Google Colab** with GPU acceleration.

1. Upload the dataset to Google Drive
2. Open the desired notebook in Google Colab:
   - `Detectron2_Instance_Nuclei.ipynb` for Mask R-CNN
   - `YOLO_V8_Instance_Nuclei.ipynb` for YOLOv8
3. Follow the cells sequentially to train and evaluate

---

## Push to GitHub

```bash
cd "d:\Master in Genova_And_Others_Projects\EM-platelet_NuInsSeg_Projects\Segmentation_Comparison_on_NuInsSeg_Dataset_Project"

# Initialize and configure
git init
git branch -M main

# (Optional) Track large files with Git LFS
git lfs install
git lfs track "*.pt"
git add .gitattributes

# Stage and commit
git add .
git commit -m "Initial commit: NuInsSeg nuclei segmentation comparison (Detectron2 vs YOLOv8)"

# Add remote and push
git remote add origin https://github.com/behnoudshafizadeh/Segmentation_Comparison_on_NuInsSeg_Dataset_Project.git
git push -u origin main
```

> **Note:** Make sure to first create the repository on GitHub at https://github.com/new before running the push commands. If the repo already has content, use `git pull --rebase origin main` before pushing.

---

## References

- **NuInsSeg Dataset**: Mahbod, A., et al. "NuInsSeg: A Fully Annotated Dataset for Nuclei Instance Segmentation of H&E Stained Histological Images." *arXiv:2308.01760*, 2023.
- **Detectron2**: Wu, Y., et al. [Detectron2](https://github.com/facebookresearch/detectron2), Facebook AI Research, 2019.
- **YOLOv8**: Jocher, G., et al. [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics), 2023.
