# Cervical vertebra segmentation on CT (C1–C7)

A PyTorch notebook that segments the seven cervical vertebrae (C1–C7) on CT volumes, as a first step for vertebral fracture detection.

## Data
- RSNA 2022 Cervical Spine Fracture Detection (Kaggle), using the provided segmentation volumes.
- Volumes are preprocessed to NumPy arrays (`.npz`) before training.

## Method
- Encoder–decoder segmentation network from `segmentation_models_pytorch`, 7 output classes (C1–C7).
- Augmentation with Albumentations; MONAI transforms for resizing.
- 5-fold cross-validation (`KFold`), 50 epochs, mixed-precision training.

## Files
| File | Purpose |
|---|---|
| `main.ipynb` | Data loading, training, validation and visualisation |

## Run
Runs on Kaggle or Google Colab (GPU). Set `work_path` at the top of the notebook to the dataset location.

## Related work
- Türkmen M, Orman Z, Hamid R, Arslan S, Kızılkılıç O. Vertebral bone segmentation and detection of non-traumatic vertebral compression fractures with CNN from computed tomography images. *Traitement du Signal* 2024; 41(4): 2123–2133. doi:10.18280/ts.410440
