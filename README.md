# MNIST-Handwritten-Digit-Recognition
A handwritten digit recognition project using PyTorch and a neural network trained on the MNIST dataset.

## ⚙️ Installation and Setup Guide

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/MNIST-Handwritten-Digit-Recognition.git
```

### 2. Navigate to Project Directory

```bash
cd MNIST-Handwritten-Digit-Recognition
```

### 3. Create a Virtual Environment (Recommended)

```bash
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

### 4. Install Required Dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 6. Run the Project

1. Open the `notebooks` folder.
2. Open `project.ipynb`.
3. Select the appropriate Python kernel.
4. Run all notebook cells.

### 7. Dataset

The project uses the MNIST handwritten digit dataset through Torchvision.

The dataset can be downloaded automatically by the notebook if its dataset-loading code enables downloading.

### 🛠️ Troubleshooting

- If `jupyter` is not recognized, run `python -m notebook`.
- If PyTorch installation fails, check the official [PyTorch installation guide](https://pytorch.org/get-started/locally/).
- Ensure that the correct virtual environment is activated before running the notebook.
