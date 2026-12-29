# Deconstructing HCI & Computer Graphics in Daily Software

Academic coursework combining **Human-Computer Interaction (HCI)** analysis with practical **Computer Graphics / Image Processing** lab implementations in Python and a formatted LaTeX report.

**Institution:** Department of Computer Science, University of Sindh  
**Author:** Asif Ali Jamali (`2K24CSE39`)

---

## Contents

### 1. HCI & CG Mini Assignment Report
- [`HCI_CG_Mini_Assignment.pdf`](./HCI_CG_Mini_Assignment.pdf) — Final compiled landscape report
- [`main.tex`](./main.tex) — Complete LaTeX source code
- `Task1.png` – `Task4.png` — Annotated visual assets included in the report

### 2. Lab Tasks (Python)

| File | Function | Description | Preview |
|---|---|---|---|
| [`task1.py`](./task1.py) | `calculate_display_metrics()` | Calculates total pixel count, simplified aspect ratio (via GCD), and display density classification from resolution and screen diagonal size. | [`output1.png`](./output1.png) |
| [`task2.py`](./task2.py) | `create_synthetic_image()` | Generates a `300×400×3` synthetic RGB image with colored quadrants using NumPy and Matplotlib. | [`output2.png`](./output2.png) |
| [`task3.py`](./task3.py) | `analyze_channels()` | Builds a colorful gradient test image and extracts/analyzes individual RGB color channels. | [`output3.png`](./output3.png) |
| [`task4.py`](./task4.py) | `downsample_and_pixelate()` | Demonstrates image downsampling and pixelation effects on a synthetic gradient test image (`N=8`). | [`output4.png`](./output4.png) |

---

## Sample Outputs

| Task 1 | Task 2 |
|---|---|
| ![Task 1 Output](./output1.png) | ![Task 2 Output](./output2.png) |

| Task 3 | Task 4 |
|---|---|
| ![Task 3 Output](./output3.png) | ![Task 4 Output](./output4.png) |

---

## Requirements & How to Run

```bash
pip install numpy matplotlib pillow
```

Run any lab script individually:

```bash
python task1.py
python task2.py
python task3.py
python task4.py
```

To recompile the PDF report (requires a LaTeX distribution such as TeX Live or MiKTeX):

```bash
pdflatex main.tex
```
