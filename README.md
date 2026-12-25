<div align="center">

<!-- BANNER -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e3a8a,50:0284c7,100:1e3a8a&height=220&section=header&text=CoC%20Vision%20Automation&fontSize=50&fontColor=ffffff&fontAlignY=38&desc=Custom%20YOLO26%20Object%20Detection%20%7C%20OpenCV%20Screen%20Automation&descSize=19&descAlignY=60" width="100%"/>

<br/>

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![YOLO26s](https://img.shields.io/badge/Ultralytics-YOLO26s-00FFCD?style=for-the-badge&logo=ultralytics&logoColor=black)](https://ultralytics.com)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.x-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)](https://opencv.org)
[![Label Studio](https://img.shields.io/badge/Annotated_With-Label_Studio-FF7058?style=for-the-badge)](https://labelstud.io/)
[![Stars](https://img.shields.io/github/stars/ramsayab/ClashofClans-Vision-Automation?style=for-the-badge&color=2563eb)](https://github.com/ramsayab/ClashofClans-Vision-Automation/stargazers)

<br/>

> 🎯 **Computer Vision & Screen Input Automation Project** — A CLI-driven visual detection and desktop window automation pipeline built from scratch: **self-collected dataset**, **manual labeling (2,014 objects across 13 classes)**, **custom YOLO26s training & evaluation**, **template-based number reading**, and **step-by-step screen automation**.

<br/>

---

</div>

## 📺 System Demonstration

<video src="https://github.com/user-attachments/assets/b7db2e45-f104-497e-8913-341e7cdc171a" controls width="100%"></video>

*If the embedded player above does not load, watch the [system demonstration on YouTube](https://youtu.be/7-P7Wy_3k6I?si=eMJIiV1So34pwX9y).*

---

## 📖 Table of Contents

- [Project Motivation & Scope](#-project-motivation--scope)
- [Key Engineering Highlights](#-key-engineering-highlights)
- [How It Works — Automation Pipeline](#-how-it-works--automation-pipeline)
- [Custom Dataset Engineering](#-custom-dataset-engineering)
- [Model Training & Evaluation](#-model-training--evaluation)
- [Template-Based Number Reading](#-template-based-number-reading)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Setup & Reproducibility](#-setup--reproducibility)
- [Ethical Scope & Academic Disclaimer](#-ethical-scope--academic-disclaimer)

---

## 🧠 Project Motivation & Scope

Real-time isometric strategy games present practical challenges for **Computer Vision** and **Screen & Input Automation**:
- **Overlapping Buildings:** Dozens of isometric structures packed closely together within a single frame.
- **Visual Variations:** Animations, lighting effects, and changing building states (such as empty vs. full resource storages).
- **Stylized Game Fonts:** Outlined HUD numbers over changing backgrounds where standard OCR libraries can be slow or inaccurate.
- **Reliable Screen Transitions:** Making decisions from raw screen pixels without access to internal game APIs.

This project uses *Clash of Clans* strictly as a **visual testbed** to build a complete **See → Decide → Act** pipeline from scratch. Run directly from the terminal (CLI) without any custom GUI wrapper, the script interacts straight with the desktop window at the **pixel and OS input level**—performing **zero** memory reading, **zero** packet inspection, and **zero** game file modification.

---

## ✨ Key Engineering Highlights

| Feature | Implementation Details |
|---|---|
| 🗂️ **Self-Built Dataset** | Captured 84 high-resolution base screenshots and manually labeled **2,014 bounding boxes** across **13 building classes** in Label Studio (~24 objects/image). |
| 🎯 **Custom YOLO26s Detector** | Fine-tuned `YOLO26s` reaching **75.5% mAP@0.5** overall and **94.8% AP@0.5** on the main target class (`air_defense`). |
| 🔢 **Template-Based Number Reader** | Reads resource counters and troop counts in OpenCV by matching resized `0–9` digit templates, filtering overlapping matches, and sorting digits left-to-right. |
| 🔄 **Step-by-Step Screen Automation** | Follows a structured state loop (`Lobby` → `Scene Scan` → `Action` → `Return`) where each button transition is verified with `cv2.matchTemplate` rather than blind timers. |
| 📐 **Perimeter Coordinate Sampling** | Generates randomized click coordinates along the four map edges using linear interpolation (`np.linspace`) with small position offsets. |
| ⏹️ **Safe Keyboard Stop** | Background keyboard listener (`pynput`) that stops the script cleanly at any time when `Enter` is pressed. |

---

## ⚙️ How It Works — Automation Pipeline

```
┌──────────────────────┐
│  WINDOW ACQUISITION  │  Find & focus target window (pygetwindow) → set mss capture region
└──────────┬───────────┘
           │
           ▼
┌───────────────────────────────────────────────────────────┐
│                    STAGE 1: LOBBY CHECK                   │
│  1. Check & close pop-up overlays using matchTemplate     │
│  2. Read current gold & elixir counters on screen         │
│  3. Run resource management routine if above threshold    │
│  4. Verify & click through 3-step match navigation        │
└──────────┬────────────────────────────────────────────────┘
           │
           ▼
┌───────────────────────────────────────────────────────────┐
│                 STAGE 2: SCENE SCAN & FILTER              │
│  1. Run custom YOLO26s detection (conf ≥ 0.60) on screen  │
│  2. Confirm active base view when buildings are detected  │
│  3. Read target resource numbers via digit template match │
│  4. Decision check:                                       │
│     • Below minimum → click "Next" button & scan again    │
│     • Meets minimum → proceed to Action Execution         │
└──────────┬────────────────────────────────────────────────┘
           │
           ▼
┌───────────────────────────────────────────────────────────┐
│                 STAGE 3: ACTION EXECUTION                 │
│  1. Calculate center coordinates (cx, cy) of detected     │
│     `air_defense` boxes → click directly on target        │
│  2. Read available unit counts per slot from the HUD      │
│  3. Pick coordinates along 1 or 4 perimeter lines         │
│     & send mouse/keyboard inputs (pydirectinput)          │
└──────────┬────────────────────────────────────────────────┘
           │
           ▼
┌───────────────────────────────────────────────────────────┐
│                 STAGE 4: RETURN MONITORING                │
│  Check screen every 2s for "Return Home" button template  │
│  Once matched (score ≥ 0.80) → click & return to STAGE 1  │
└───────────────────────────────────────────────────────────┘
```

---

## 📊 Custom Dataset Engineering

Rather than relying on public datasets or pre-trained game weights, the entire object detection dataset was **collected and labeled manually from scratch**:

1. **Data Acquisition:** Captured high-resolution screenshots of diverse isometric base layouts directly during live visual inspection.
2. **Manual Annotation:** Labeled every target defensive and resource structure manually using **Label Studio**, exporting normalized YOLO bounding-box coordinates (`class x_center y_center width height`).
3. **Train / Validation Split:** Partitioned via a 90/10 randomized split script ([notebook/object_detection.ipynb](notebook/object_detection.ipynb)) into **75 training images (1,805 annotations)** and **9 validation images (209 annotations)**—averaging **24.0 annotated structures per image**.

### Class Distribution (13 Classes, 2,014 Annotated Instances)

| Class ID | Class Name | Train Instances | Val Instances | Total Instances | Category |
|:---:|---|---:|---:|---:|---|
| `0` | `air_defense` | 296 | 33 | **329** | Anti-Air Defense *(Primary Target)* |
| `1` | `air_sweeper` | 141 | 15 | **156** | Directional Air Defense |
| `2` | `archer_tower` | 188 | 18 | **206** | Point Defense |
| `3` | `dark_elixir_storage` | 69 | 8 | **77** | Resource Container |
| `4` | `eagle_artillery` | 67 | 9 | **76** | Heavy Signature Defense |
| `5` | `elixir_storage` | 131 | 16 | **147** | Resource Container |
| `6` | `gold_storage` | 143 | 15 | **158** | Resource Container |
| `7` | `inferno` | 170 | 23 | **193** | Core Multi/Single-Target Defense |
| `8` | `monolith` | 68 | 8 | **76** | Core Signature Defense |
| `9` | `scattershot` | 135 | 15 | **150** | Splash Defense |
| `10` | `town_hall` | 74 | 9 | **83** | Central Landmark |
| `11` | `wizard_tower` | 141 | 16 | **157** | Splash Defense |
| `12` | `x_bow` | 182 | 24 | **206** | Rapid-Fire Core Defense |
| — | **Total** | **1,805** | **209** | **2,014** | **84 Dense Isometric Scenes** |

---

## 🏋️ Model Training & Evaluation

### Training Configuration

The detector was trained in [notebook/object_detection.ipynb](notebook/object_detection.ipynb) using Ultralytics **YOLO26s** transfer learning:

| Parameter | Value |
|---|---|
| **Base Architecture** | `YOLO26s` (9.96M params train / 9.47M params fused) |
| **Epochs** | 100 (`close_mosaic=10` for final fine-tuning) |
| **Input Resolution** | `640 × 640` |
| **Batch Size** | `16` |
| **Optimizer** | `AdamW` (`lr0=0.000588`, `momentum=0.9`, `weight_decay=0.0005`) |
| **Augmentations** | Mosaic (`1.0`), RandAugment, Horizontal Flip (`0.5`), HSV Jitter, Random Erasing (`0.4`) |

### Overall Validation Summary (Best Checkpoint)

| Metric | Score | Notes |
|---|---:|---|
| **mAP@0.5 (All Classes)** | **75.5%** (`0.755`) | Area under Precision-Recall curve at IoU ≥ 0.50 |
| **mAP@0.5:0.95 (All Classes)** | **47.1%** (`0.471`) | Strict multi-threshold COCO localization metric |
| **Precision (Best Checkpoint)** | **65.6%** (`0.656`) | Reaches **100%** precision at confidence `≥ 0.890` |
| **Recall (Best Checkpoint)** | **77.7%** (`0.777`) | Peak recall **96.0%** across validation instances |
| **Peak F1-Score** | **0.69** | Optimal macro balance at confidence `0.122` (`conf=0.60` used in production for high precision) |

### Per-Class AP@0.5 Breakdown

| Class | AP@0.5 | Performance Tier & Visual Analysis |
|---|---:|---|
| `eagle_artillery` | **0.995** | Distinct silhouette & high visual contrast |
| `town_hall` | **0.995** | Largest central landmark; near-perfect localization |
| `air_defense` | **0.948** | **Primary automation target** — 31/33 true positives in confusion matrix |
| `inferno` | **0.923** | High-salience vertical emissive features |
| `dark_elixir_storage` | **0.921** | Unique dark geometric cube profile |
| `monolith` | **0.898** | Strong dark-purple spire contrast |
| `x_bow` | **0.836** | Reliable detection despite ground/air mode variations |
| `scattershot` | **0.816** | Strong recognition on mid-size defensive footprint |
| `elixir_storage` | **0.621** | Moderate variance across fill levels (empty vs. full) |
| `air_sweeper` | **0.553** | Small footprint & 8-way rotational orientation variance |
| `wizard_tower` | **0.478** | Partial occlusion behind surrounding high-level structures |
| `gold_storage` | **0.417** | Visual fill-level variance & color overlap with gold walls/decorations |
| `archer_tower` | **0.415** | Narrow vertical profile frequently occluded by adjacent buildings |

> **Key Engineering Insight:** High-value structural landmarks (`town_hall`, `eagle_artillery`, `air_defense`, `inferno`, `dark_elixir_storage`) achieve **92%–99.5% AP@0.5** even with a compact 84-scene dataset because their silhouettes remain consistent. Smaller or state-variable buildings (`archer_tower`, `gold_storage`, `air_sweeper`) account for most background false negatives—indicating that targeted data augmentation for fill-states and zoom/occlusion crops would yield the highest marginal mAP gain in future iterations.

### Training Curves & Validation Predictions

**Loss Convergence & Validation Metrics (100 Epochs)**
![Training and Validation Results](model/model_eval/results.png)

**Unseen Validation Set Predictions (`val_batch0_pred.jpg`)**
![Validation Batch Predictions](model/model_eval/val_batch0_pred.jpg)

### Precision-Recall & Confusion Matrix

| Precision-Recall Curve (`mAP@0.5 = 0.755`) | Confusion Matrix |
|---|---|
| ![Precision-Recall Curve](model/model_eval/BoxPR_curve.png) | ![Confusion Matrix](model/model_eval/confusion_matrix.png) |

<details>
<summary><b>📈 View Additional Confidence Curves (F1, Precision, Recall)</b></summary>
<br/>

| F1-Confidence Curve | Precision-Confidence Curve | Recall-Confidence Curve |
|---|---|---|
| ![F1 Curve](model/model_eval/BoxF1_curve.png) | ![Precision Curve](model/model_eval/BoxP_curve.png) | ![Recall Curve](model/model_eval/BoxR_curve.png) |

</details>

---

## 🔢 Template-Based Number Reading

Standard OCR tools (such as Tesseract or EasyOCR) often struggle with outlined game fonts and add extra dependencies. To read resource counters and unit counts quickly with just OpenCV, [main.py](main.py) uses a simple three-step approach:

1. **Step-Down Thresholding (`read_number`):** Crops the number region in grayscale and lowers the binary threshold step-by-step (`thresh` down to `190` in steps of `10`) until the bright white digits separate cleanly from the background.
2. **Multi-Size Template Matching (`_detect_digits`):** Resizes the `0.png`–`9.png` templates across 16 scales (`0.2×` to `1.0×`) and runs `cv2.matchTemplate` (`score ≥ 0.75`), allowing a single set of digit images to read different font sizes on screen.
3. **Overlap Filtering & Left-to-Right Sorting (`_build_number`):** Filters out duplicate detections that overlap on the same digit (keeping the highest match score), then sorts the detected digits by their `x` position from left to right to build the final integer.

---

## 🛠️ Tech Stack

| Library | Role in Pipeline |
|---|---|
| [Ultralytics (YOLO26)](https://github.com/ultralytics/ultralytics) | Object detection model training, evaluation, and real-time inference |
| [OpenCV (`cv2`)](https://opencv.org/) | Button template matching, binary thresholding, and digit recognition |
| [Label Studio](https://labelstud.io/) | Manual bounding-box labeling for the 13-class custom dataset |
| [mss](https://python-mss.readthedocs.io/) | Fast desktop window screen capture |
| [NumPy](https://numpy.org/) | Array operations, overlap filtering, and `linspace` coordinate generation |
| [Pandas](https://pandas.pydata.org/) | Loading class labels from text/CSV |
| [PyGetWindow](https://github.com/asweigart/PyGetWindow) | Finding, restoring, and focusing the target desktop window |
| [PyDirectInput](https://github.com/learncodebygaming/pydirectinput) | DirectX-compatible mouse and keyboard input simulation |
| [pynput](https://pynput.readthedocs.io/) | Global keyboard listener for safe stop (`Enter`) |

---

## 📁 Project Structure

```text
ClashofClans-Vision-Automation/
├── main.py                              # Main CLI script: YOLO inference, number reading & screen automation
├── requirements.txt                     # Python package dependencies
├── model/
│   ├── best.pt                          # Custom-trained YOLO26s weights (13 building classes)
│   ├── classes.txt                      # 13 YOLO class names ordered by index (0–12)
│   └── model_eval/                      # Evaluation plots from custom YOLO26s validation
│       ├── results.png                  # 100-epoch loss & mAP training curves
│       ├── val_batch0_pred.jpg          # Sample predictions on unseen validation images
│       ├── BoxPR_curve.png              # Per-class Precision-Recall curve (0.755 mAP@0.5)
│       ├── confusion_matrix.png         # 13-class validation confusion matrix
│       ├── BoxF1_curve.png              # F1-Confidence curve
│       ├── BoxP_curve.png               # Precision-Confidence curve
│       └── BoxR_curve.png               # Recall-Confidence curve
├── notebook/
│   ├── object_detection.ipynb           # Dataset train/val split, YOLO26s training & inference tests
│   └── troops_deploy_coor.ipynb         # Map edge coordinate interpolation (np.linspace) tests
├── template/
│   ├── number/                          # Digit templates (0.png – 9.png) for reading numbers
│   ├── attack_btn_lobby.png             # Screen button & pop-up templates
│   ├── attack_btn_2.png
│   ├── attack_btn_3.png
│   ├── next_btn.png
│   ├── return_home.png
│   ├── star_bonus.png
│   └── wall_text.png
├── testing/                             # Standalone test & coordinate calibration utilities
│   ├── click_coordinate.py              # Logs window-relative cursor coordinates on click
│   ├── resource_read.py                 # Standalone test & threshold debugger for number reading
│   └── upgrade_wall_test.py             # Standalone test for resource threshold workflow
└── datasets/                            # (Local / Git-ignored) Self-collected Label Studio dataset
    ├── data.yaml                        # Ultralytics dataset configuration (nc: 13)
    ├── classes.txt                      # Dataset class list
    ├── images/                          # 75 train / 9 val base screenshots
    └── labels/                          # 2,014 manual YOLO-format bounding-box labels
```

---

## 🚀 Setup & Reproducibility

### 1. Installation

```bash
# Clone the repository
git clone https://github.com/ramsayab/ClashofClans-Vision-Automation.git
cd ClashofClans-Vision-Automation

# Install dependencies
pip install -r requirements.txt
```

### 2. Environment & Keybinding Checklist

- **Model & Classes:** Both `model/best.pt` and `model/classes.txt` are included in `model/` and loaded automatically by [main.py](main.py).
- **Target Window:** The script attaches to a desktop window titled `"Clash of Clans"` (e.g., Google Play Games on PC or desktop emulator). Screen ROIs in [main.py](main.py) can be recalibrated for other window resolutions using [testing/click_coordinate.py](testing/click_coordinate.py) and [testing/resource_read.py](testing/resource_read.py).
- **Keyboard Shortcuts Expected by `main.py`:**

| Key | Role in Automation |
|---|---|
| `1` – `5` | Select unit slots `1` through `5` (matched to `troops` count) |
| `q`, `w`, `e`, `r`, `z` | Select hero slots for deployment |
| `a` *(configurable)* | Select targeted action (`spell_shortcut` in `main.py`) |
| `Enter` | Global safe-stop hotkey (`pynput` listener) |

### 3. Configuration Parameters (`main.py`)

```python
shortcut_path = "C:/Users/User/Desktop/Clash of Clans.lnk"  # Target application shortcut

deploy_type = 2                  # Perimeter sampling mode: 1 = single vector, 2 = 4-sided perimeter
troops = 2                       # Number of unit HUD slots to parse via OCR (recommended ≤ 5)
spell_shortcut = "a"             # Hotkey bound to targeted spatial action

enemy_resource_minimum = 1500000 # Decision threshold for scene filtering via OCR
wall_upgrade = 10000000          # HUD resource threshold for triggering UI management routine
```

### 4. Running the Pipeline

```bash
python main.py
```

Press **`Enter`** at any time to trigger the `pynput` interrupt listener and stop execution cleanly.

---

## ⚖️ Ethical Scope & Academic Disclaimer

This repository was developed strictly as an **educational and engineering project** to explore and demonstrate:
- Custom dataset collection and manual bounding-box labeling workflows,
- Object detection model training and evaluation (`YOLO26s`),
- Practical OpenCV techniques (template matching, binary thresholding, and custom number reading), and
- Non-intrusive, pixel-based screen and input automation.

**Important Notice:** Automating interactions in live online games may conflict with the software provider's Terms of Service (such as Supercell's Terms of Service and Fair Play Policy). This codebase is shared **solely as a technical case study in computer vision and screen automation**—it is **not** intended, promoted, or maintained for unattended live-service gameplay, competitive advantage, or commercial botting.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e3a8a,50:0284c7,100:1e3a8a&height=100&section=footer" width="100%"/>

</div>
