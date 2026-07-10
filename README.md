
CIFAR-10 Image Classification using PyTorch

An end-to-end Deep Learning pipeline built from scratch using PyTorch to train a custom Convolutional Neural Network (CNN) for image classification on the CIFAR-10 dataset.
Features
- Custom multi-layer CNN architecture implemented via `torch.nn.Sequential`.
- Complete data ingestion workflow featuring normalization transforms and mini-batching (`DataLoaders`).
- Full training loop implementation tracking Cross-Entropy Loss over successive epochs.
- Evaluation metrics pipeline analyzing validation accuracy on out-of-sample data points.

Tech Stack & Dependencies
- Language: Python
- Deep Learning Framework: PyTorch
- Computer Vision Utilities: Torchvision

 Project Architecture
```text
├── data/                   # Automated dataset download directory
├── notebooks/              # Core training and evaluation notebooks
└── README.md               # Documentation
