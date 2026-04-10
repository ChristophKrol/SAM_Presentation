# Segment Anything Model (SAM) – Project

Paper analysis, interactive demos, and report for the **Segment Anything Model** by Kirillov et al. (2023).  
Course: Image Processing, Universidad Politécnica de Madrid.

---

## Setup

### 1. Prerequisites

- Python 3.10+
- macOS with Apple Silicon (MPS) or Linux/Windows with NVIDIA GPU (CUDA)
- ~2 GB disk space for model weights

### 2. Install dependencies

```bash
cd segment-anything
pip install -e .
pip install -r requirements.txt
```

The `pip install -e .` step installs the `segment_anything` package so it can be imported from any subdirectory.

### 3. Download SAM checkpoint

Download the ViT-L checkpoint (~1.2 GB) and place it in the project root:

```bash
wget https://dl.fbaipublicfiles.com/segment_anything/sam_vit_l_0b3195.pth
```

The YOLOv8 model (`yolov8n.pt`) downloads automatically on first run of the instance segmentation app.

### 4. Device configuration

All apps default to `DEVICE = "mps"` (Apple Silicon). Change this in each app file if needed:

- `"cuda"` for NVIDIA GPUs
- `"cpu"` as fallback (significantly slower)

---

## Demo Applications

All presentation demos are in `application_demos/presentation_demos/`. Each app is a standalone Gradio web interface. Start them from any directory:

```bash
python application_demos/presentation_demos/app_single_point.py
python application_demos/presentation_demos/app_instance_segmentation.py
python application_demos/presentation_demos/app_text_to_mask.py
```

Each app launches on a separate port (default: 7860, 7861, 7862 if launched sequentially). Open the URL printed in the terminal.

### Single Point Segmentation

**File:** `app_single_point.py`

Upload an image, click foreground (+) or background (−) points, and press **Segment**. SAM returns three masks at different granularities (subpart / part / whole), displayed side by side with confidence scores. Demonstrates SAM's ambiguity handling.

### Instance Segmentation (YOLO + SAM)

**File:** `app_instance_segmentation.py`

Upload an image and press **Detect & Segment**. YOLOv8 detects objects with bounding boxes, then each box is passed as a prompt to SAM for precise segmentation. Adjustable confidence threshold and optional mask refinement (second SAM iteration using the first mask as additional input).

### Text-to-Mask (CLIPSeg + SAM)

**File:** `app_text_to_mask.py`

Upload an image and enter a text prompt (e.g., "a yellow car"). CLIPSeg generates a pixel-level similarity map and the peak location is extracted as a SAM point prompt. Three mask proposals are shown for manual selection. After selecting a mask, additional refinement points can be added by clicking.

**Note:** The SAM paper's text-to-mask checkpoint was never publicly released. This app uses CLIPSeg as an alternative to locate objects from text, then delegates precise segmentation to SAM.

---

## Additional Demos

The `application_demos/` folder contains further experimental apps:

| File | Description |
|------|-------------|
| `app_edge_detection.py` | Zero-shot edge detection using a 16×16 point grid |
| `app_full_auto_masks.py` | Fully automatic mask generation (32×32 grid) |
| `app_object_proposals.py` | Class-agnostic object proposals (64×64 grid) |
| `app_mask_evaluation_single_point.py` | Mask quality evaluation tool |

---

## Report

The LaTeX report is structured as follows:

1. **Introduction** – Foundation models, motivation
2. **Segment Anything Model** – Task, architecture (with diagram), data engine
3. **Zero-Shot Transfer Experiments** – All five tasks with results
4. **Practical Implementation and Demos** – Setup, three demo apps with screenshots
5. **Outlook and Conclusion** – SAM 2, SAM 3, summary


## Project Structure

```
report_presentation/
├── complete
    ├── SAM_Report.pdf
    └── SAM_Presentation.pptx
└── Latex-Files
segment-anything/
├── segment_anything/                  # SAM Python package
├── application_demos/                 # Demo applications
│   ├── presentation_demos/            # Demos used in the presentation
│   │   ├── app_single_point.py
│   │   ├── app_instance_segmentation.py
│   │   └── app_text_to_mask.py
│   ├── app_edge_detection.py
│   ├── app_full_auto_masks.py
│   ├── app_object_proposals.py
│   └── app_mask_evaluation_single_point.py
├── notebooks/                         # Jupyter notebooks (from SAM repo)
├── sam_vit_l_0b3195.pth               # SAM checkpoint (download separately)
├── yolov8n.pt                         # YOLOv8 model (auto-downloads)
├── requirements.txt
├── setup.py
└── README.md
```

---

## References

- Kirillov et al., "Segment Anything", arXiv:2304.02643, 2023
- Ravi et al., "SAM 2: Segment Anything in Images and Videos", arXiv:2408.00714, 2024
- Lüddecke & Ecker, "Image Segmentation Using Text and Image Prompts", CVPR 2022 (CLIPSeg)