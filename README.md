# Fire Detection with YOLO26

This repository contains a small fire-detection project built around **Ultralytics YOLO26** (nano variant). It includes a **Google Colab training notebook**, exported **training metrics**, and two **Python applications**: a **desktop GUI** for single-image inference and a **webcam script** for real-time detection.

**Remote repository:** [https://github.com/amnamine/Fire-Detection-YOLO26.git](https://github.com/amnamine/Fire-Detection-YOLO26.git)

---

## What this project does

- Trains (or documents training of) a **YOLO object-detection** model on a **fire** dataset.
- Runs inference with a trained weights file named **`fire.pt`** (expected in the project root next to the scripts).
- Provides:
  - **Batch / notebook workflow** for dataset download and training.
  - **Interactive GUI** (Tkinter) to load an image, adjust confidence, and visualize boxes.
  - **Real-time** OpenCV loop on the default camera.

---

## Repository layout

| Path | Description |
|------|-------------|
| `Fire_Detection_YOLO26.ipynb` | Colab notebook: downloads the Kaggle fire dataset via `kagglehub`, installs Ultralytics, runs `yolo train` with `yolo26n.pt`. |
| `results.csv` | Per-epoch training/validation metrics from a 50-epoch run (losses, precision, recall, mAP). |
| `Fire_interface.py` | Tkinter app: load image → predict with adjustable confidence → draw boxes and status text. |
| `RealTimeFire.py` | Webcam capture → YOLO inference → annotated live window; quit with `q`. |

**Note:** The trained weights file **`fire.pt`** is not listed in the repo snapshot you may clone; you must add your own `fire.pt` (e.g. copy `best.pt` from your Ultralytics `runs/detect/train/weights/` after training) or train/export weights yourself.

---

## Training (notebook summary)

The notebook automates:

1. **Dataset:** [Kaggle — Fire Detection](https://www.kaggle.com/datasets/metinmekiabullrahman/fire-detection), downloaded with `kagglehub.dataset_download("metinmekiabullrahman/fire-detection")` and copied to a Colab path such as `/content/fire-detection`.
2. **Dependencies:** `pip install ultralytics -U`
3. **Command used (conceptually):** train `yolo26n.pt` on the dataset’s `data.yaml`, **50 epochs**, image size **640**, batch **64** (exact path in the notebook points at `/content/fire-detection/Fire-Detection/data.yaml`).

After training, copy **`best.pt`** (or your chosen checkpoint) to this repo as **`fire.pt`** for the Python apps, or change the `YOLO("fire.pt")` path in the scripts.

---

## Training metrics (`results.csv`)

The included `results.csv` logs **50 epochs**. Example **final epoch (50)** validation-oriented figures:

| Metric | Value (epoch 50) |
|--------|-------------------|
| Precision (B) | ~0.795 |
| Recall (B) | ~0.772 |
| mAP50 (B) | ~0.840 |
| mAP50-95 (B) | ~0.623 |

Exact numbers are in the last row of `results.csv`. Earlier epochs show the model improving from a cold start (typical for object detection on challenging data).

---

## Requirements

- **Python 3.10+** (recommended; match your Ultralytics/torch install)
- **PyTorch** (CPU or CUDA), as required by [Ultralytics](https://github.com/ultralytics/ultralytics)
- Packages used by the apps:
  - `ultralytics`
  - `opencv-python`
  - `pillow`
- **Tkinter** — usually bundled with Python on Windows; on Linux you may need `python3-tk`.

For the **notebook only**, you also need **`kagglehub`** (and Kaggle credentials if the hub prompts for them).

---

## Installation

```bash
git clone https://github.com/amnamine/Fire-Detection-YOLO26.git
cd Fire-Detection-YOLO26
```

Create a virtual environment (optional but recommended), then:

```bash
pip install ultralytics opencv-python pillow
```

Place **`fire.pt`** in the same directory as `Fire_interface.py` and `RealTimeFire.py`.

---

## Usage

### Desktop GUI (single image)

```bash
python Fire_interface.py
```

- **Load Image** — JPG, JPEG, PNG, BMP.
- **Confidence Threshold** — slider from 0.0 to 1.0 (step 0.1).
- **Predict** — runs the model, draws boxes and labels, shows “FIRE DETECTED” or “No fire detected.”
- **Reset** — clears the view and path.

### Real-time webcam

```bash
python RealTimeFire.py
```

Uses camera index `0` and a fixed confidence threshold (`0.5` in code). Press **`q`** to exit.

If the camera fails to open, check that no other app is using the device and that index `0` is correct for your system.

### Notebook (Colab / training)

Open `Fire_Detection_YOLO26.ipynb` in Google Colab (or Jupyter with paths adjusted). Run cells in order: dataset download → install Ultralytics → training command. Artifacts (weights, plots) will appear under Ultralytics’ default `runs/detect/` layout on that machine.

---

## Implementation notes

- **`Fire_interface.py`** uses OpenCV for drawing on the image and PIL/ImageTk for display in Tkinter; colors are aligned with the UI theme for boxes and text.
- **`RealTimeFire.py`** comment mentions “YOLOv8” but loads weights via **`YOLO("fire.pt")`** — compatible with Ultralytics’ unified API for YOLO26 and other supported models, depending on how `fire.pt` was exported.

---

## Credits and data

- **Dataset:** [metinmekiabullrahman/fire-detection](https://www.kaggle.com/datasets/metinmekiabullrahman/fire-detection) on Kaggle.
- **Framework:** [Ultralytics YOLO](https://github.com/ultralytics/ultralytics).

---

## Disclaimer

This software is for **research and educational** use. Fire detection in production requires validated hardware, calibrated thresholds, redundancy, and compliance with local safety regulations. Do not rely on this project as a sole safety system.
