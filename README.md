# 🍄 FungiSense

> Automated classification of **14 waterborne fungal species** from microscopy images using deep learning.

FungiSense is an end-to-end deep learning framework for automated classification of waterborne fungi. The project provides a complete pipeline for **image preprocessing, model training, benchmarking, and evaluation** using PyTorch and CUDA acceleration.

The framework supports standardized benchmarking of multiple CNN architectures while generating comprehensive performance reports, making it suitable for research and reproducible experimentation.

---

## Features

- 🦠 Classification of **14 waterborne fungal species**
- 🖼️ Image preprocessing pipeline including:
  - Petri dish masking
  - CLAHE contrast enhancement
  - Lanczos interpolation
  - ImageNet normalization
  - Cached preprocessing for faster training
- ⚡ GPU-accelerated training with:
  - CUDA
  - Automatic Mixed Precision (AMP)
  - Gradient Accumulation
- 📊 Automated benchmarking across multiple CNN architectures
- 📈 Automatic generation of:
  - Confusion Matrices
  - Classification Reports
  - Learning Curves
  - Model Checkpoints
  - Benchmark Leaderboards
- 🔄 Modular and reproducible training pipeline

---

## Dataset

- **Classes:** 14 waterborne fungal species
- **Images:** 5,300+ microscopy images
- **Task:** Multi-class image classification

> **Note:** The dataset is not included in this repository due to licensing/privacy restrictions.

---

## Models Benchmarked

| Model | Status |
|-------|--------|
| EfficientNet-B0 | ✅ |
| ConvNeXt-Tiny | ✅ |
| MobileNetV3-Large | ✅ |
| ResNet-50 | ✅ |
| DenseNet-121 | ✅ |

---

## Results

## Results

| Model | Test Accuracy | Macro F1 Score |
|-------|--------------:|---------------:|
| **EfficientNet-B0** | **90.80%** | **83.74%** |
| ConvNeXt-Tiny | 89.40% | 83.10% |
| MobileNetV3-Large | 89.40% | 83.10% |
| ResNet-50 | 87.59% | 81.35% |
| DenseNet-121 | 86.05% | 80.96% |

> **Best Performing Model:** EfficientNet-B0 achieved **90.80% test accuracy** and **83.74% Macro F1**, making it the top-performing architecture among the five CNN models evaluated.

## Project Structure

```
FungiSense/
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── cache/
│
├── models/
│   ├── efficientnet.py
│   ├── resnet.py
│   ├── convnext.py
│   ├── mobilenet.py
│   └── densenet.py
│
├── preprocessing/
│   ├── masking.py
│   ├── clahe.py
│   └── transforms.py
│
├── training/
│   ├── train.py
│   ├── evaluate.py
│   └── benchmark.py
│
├── outputs/
│   ├── checkpoints/
│   ├── confusion_matrices/
│   ├── reports/
│   └── learning_curves/
│
├── requirements.txt
└── README.md
```

---

## Installation

Clone the repository.

```bash
git clone https://github.com/PuneetGarg189/FungiSense.git

cd FungiSense
```

Create a virtual environment.

```bash
python -m venv .venv
```

Activate it.

### Windows

```bash
.venv\Scripts\activate
```

### Linux / macOS

```bash
source .venv/bin/activate
```

Install dependencies.

```bash
pip install -r requirements.txt
```

---

## Training

Train a model.

```bash
python train.py --model efficientnet_b0
```

Example models:

- efficientnet_b0
- convnext_tiny
- mobilenet_v3_large
- resnet50
- densenet121

---

## Benchmarking

Run benchmarking across all supported architectures.

```bash
python benchmark.py
```

The benchmarking pipeline automatically:

- Trains every model
- Evaluates performance
- Saves checkpoints
- Generates learning curves
- Creates confusion matrices
- Produces classification reports
- Builds a leaderboard

---

## Evaluation

Evaluate a trained model.

```bash
python evaluate.py --weights checkpoints/model.pth
```

---

## Technologies Used

- Python
- PyTorch
- Torchvision
- OpenCV
- CUDA
- Automatic Mixed Precision (AMP)
- NumPy
- Matplotlib
- Scikit-learn

---

## Performance Optimizations

The training pipeline incorporates several optimizations for efficient experimentation:

- CUDA acceleration
- Automatic Mixed Precision (AMP)
- Gradient accumulation
- Cached image preprocessing
- Efficient PyTorch Dataset/DataLoader implementation
- Optimized image transformations

These optimizations reduced benchmarking time from approximately **2–3 hours per model** to benchmarking **five CNN architectures in nearly 1.5 hours**.

---

## Future Work

- Vision Transformers (ViT)
- Swin Transformer
- Self-supervised pretraining
- Explainable AI (Grad-CAM)
- Hyperparameter optimization
- Model quantization
- Docker support
- Web-based inference application

---

## Citation

If you use this project in your research, please consider citing this repository.

```text
@software{fungisense,
  title={FungiSense: Automated Waterborne Fungal Classification},
  author={Your Name},
  year={2026},
  url={https://github.com/<username>/FungiSense}
}
```

---

## License

This project is licensed under the MIT License.

---

## Acknowledgements

- PyTorch
- OpenCV
- Torchvision
- Scikit-learn
- CUDA Toolkit

---

## Author

**Puneet Garg**

GitHub: https://github.com/PuneetGarg189

