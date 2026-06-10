# Indian_Currency_Identifier

Lightweight CNN project to classify Indian currency denominations (INR 10–2000).

Features

- Baseline CNN and mobile-friendly CNN (depthwise separable convs).
- Optional data augmentation, early stopping, Grad-CAM interpretability, and confusion-matrix analysis.

Dataset

- Place Train/Test folders (denomination subfolders) under the dataset root. Original dataset(Resized): https://drive.google.com/drive/folders/16BtY1We_3P4-LpKZMooSZ5JITEWdI76m?usp=sharing

Quick start

- Open the notebook: [Indian_Currency_Identifier.ipynb](Indian_Currency_Identifier.ipynb#L1)
- Requirements: `torch`, `torchvision`, `grad-cam`, `scikit-learn`, `matplotlib`, `seaborn`, `tqdm`.
- Example install: `pip install torch torchvision grad-cam scikit-learn matplotlib seaborn tqdm`.
- Run the notebook cells to prepare data, train models (15 epochs default), and generate analysis artifacts (`gradcam_analysis.png`, `confusion_matrix.png`).
