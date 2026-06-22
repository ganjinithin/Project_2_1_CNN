# Project 2.1 — Image Classification Using CNNs (CIFAR-10)

## Quick Setup & Run in VS Code

### Step 1 — Install Python & Jupyter extension
- Make sure Python 3.9+ is installed
- In VS Code, install the **Jupyter** extension (by Microsoft)

### Step 2 — Create a virtual environment (recommended)
Open the VS Code terminal (`Ctrl + ~`) and run:

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# Mac / Linux
python3 -m venv venv
source venv/bin/activate
```

### Step 3 — Install dependencies
```bash
pip install -r requirements.txt
```

### Step 4 — Open the notebook
- Open `Project_2_1_CNN_Image_Classification.ipynb` in VS Code
- Select your virtual environment as the kernel (top-right of notebook)
- Click **Run All** (`Ctrl + Shift + P` → "Run All Cells")

---

## What the Notebook Does

| Section | Description |
|---------|-------------|
| 1. Setup | Imports, seeds, device detection, hyperparameters |
| 2. Dataset | Downloads CIFAR-10 automatically (≈170 MB, one-time) |
| 3. Preprocessing | Per-channel normalization + data augmentation |
| 4. Architecture | Custom 4-stage CNN (4.8M parameters) |
| 5. Training | 20 epochs, AdamW + Cosine LR schedule |
| 6. Metrics | Loss & accuracy curves, LR schedule plot |
| 7. Evaluation | Top-1 accuracy, F1 score, classification report |
| 8. Confusion Matrix | Counts + normalized heatmaps |
| 9. Predictions | Correct vs incorrect image grids |
| 10. Architecture | Model summary + ASCII diagram |
| 11. Report | Approach, challenges, improvements |

## Expected Results
- **Test Accuracy :** ~65–70% (CPU, 20 epochs)
- **Training Time :** ~30–60 min on CPU | ~5 min on GPU

## Notes
- CIFAR-10 dataset is downloaded automatically on first run into `./data/`
- Best model checkpoint saved as `best_model.pth`
- All plots saved as PNG files in the working directory

---
*Enginow | IARE — B.Tech CSE (AI & ML)*
