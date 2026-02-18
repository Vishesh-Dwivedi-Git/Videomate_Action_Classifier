# 🚀 How to Run This Project (Complete Beginner Guide)

## You Need: Just a Google Account — That's It!

This project is designed to run entirely on **Google Colab** (a free cloud notebook from Google). You don't need to install Python, PyTorch, or download any dataset manually. Colab gives you a **free GPU** and handles everything.

---

## Step-by-Step Instructions

### Step 1 — Open Google Colab

1. Go to [Google Colab](https://colab.research.google.com/)
2. Sign in with your Google account

### Step 2 — Upload the Notebook

1. Click **File → Upload notebook**
2. Upload `VideoMAE_ActionClassifier.ipynb` from this folder
   - (Use the **FIXED** version — it has all the bug fixes applied)

### Step 3 — Enable GPU (Very Important!)

1. Click **Runtime → Change runtime type**
2. Set **Hardware accelerator** to **T4 GPU** (or any GPU available)
3. Click **Save**

> ⚠️ Without a GPU, training will be **extremely slow** (hours instead of minutes).

### Step 4 — Run the Cells in Order

Click each cell and press **Shift + Enter** to run it, OR use **Runtime → Run All** to run everything at once.

Here's what each section does:

| Section | What Happens | Time |
|---------|-------------|------|
| Cell 3 | Downloads the UCF101 dataset (~6.5 GB) | ~5-10 min |
| Cell 5 | Splits videos into train/val/test | ~1 min |
| Cell 8 | Extracts 16 frames from each video | ~5 min |
| Cells 11-18 | Shows visualizations (EDA) | ~30 sec |
| Cell 20-24 | Sets up data augmentation & DataLoaders | ~30 sec |
| Cells 30-34 | Downloads VideoMAE model from HuggingFace | ~2 min |
| Cell 39 | **Trains the model (10 epochs)** | ~30-60 min |
| Cells 42-45 | Tests model + shows confusion matrix | ~2 min |
| Cells 48-49 | Tests on real YouTube videos | ~3 min |

### Step 5 — Wait for Training

Cell 39 is the main training cell. It will:
- Show progress like `[Epoch 1] Step 1/150 > Loss: 1.6234`
- After each epoch, show validation metrics
- Automatically save the best model
- Stop early if the model stops improving

**Total time: ~1-2 hours for full run** (most of it is dataset download + training).

---

## What If You Want to Skip Training?

The project provides pre-trained model weights! You can:

1. Download the weights from [Google Drive link](https://drive.google.com/file/d/1_l_j_iB3nXob4eXEkNMtY_48eIeLPt7o/view?usp=sharing)
2. Upload the `.pt` file to Colab (drag into the file panel on the left)
3. **Skip Cell 39** (the training cell)
4. Run Cell 42 onwards — it will load the pre-trained weights and evaluate

---

## Common Issues & Fixes

| Problem | Solution |
|---------|----------|
| "Runtime disconnected" | Colab disconnects after ~90 min of inactivity. Reconnect and re-run from the last checkpoint |
| "CUDA out of memory" | Reduce `BATCH_SIZE` from 2 to 1 in Cell 24 |
| "No GPU available" | Try again later, or upgrade to Colab Pro ($10/month). Free tier has limited GPU access |
| Dataset download fails | The UCF101 server can be slow. Re-run Cell 3, or try at a different time |
| YouTube download fails | YouTube may block Colab IPs. This only affects the bonus demo in Cells 48-49, not the core model |

---

## Key Concepts for a CV Beginner

| Term | Simple Explanation |
|------|-------------------|
| **Frames** | Individual images extracted from a video (like screenshots taken every few milliseconds) |
| **Epoch** | One complete pass through all training data |
| **Loss** | A number measuring how wrong the model is (lower = better) |
| **F1-Score** | A balanced metric combining precision and recall (higher = better, max 1.0) |
| **Fine-tuning** | Taking a model already trained on a big dataset and teaching it your specific task |
| **VideoMAE** | A transformer model that learns video understanding by reconstructing masked video patches |
| **Augmentation** | Artificially modifying training data (flips, color changes) to make the model more robust |
| **Early Stopping** | Stopping training when the model stops improving, to prevent overfitting |
| **Confusion Matrix** | A table showing which classes the model confuses with each other |

---

## Project File Structure

```
VideoMAE-Action-Classifier-main/
├── VideoMAE_ActionClassifier.ipynb        ← ✅ Corrected notebook (use this!)
├── README.md                       ← Project description
└── HOW_TO_RUN.md                   ← This file
```
