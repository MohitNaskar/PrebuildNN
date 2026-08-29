# BeanLeaf

A PyTorch image-classification project for identifying bean leaf conditions:

- Angular leaf spot
- Bean rust
- Healthy leaves

The training workflow lives in `main.ipynb`. It loads image metadata from the
CSV split files in `archive/`, applies torchvision transforms, and trains a
GoogLeNet classifier.

## Project Structure

```text
BeanLeaf/
├── archive/
│   ├── train.csv
│   ├── val.csv
│   ├── train/
│   └── val/
├── helper_functions.py
├── main.ipynb
└── requirements.txt
```

## Setup

Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

## Run

Open `main.ipynb` in Jupyter or VS Code, select the virtual-environment Python
kernel, and run the cells in order. Ensure the `archive/` directory contains
the image folders and the `train.csv` and `val.csv` metadata files.

## Dependencies

The project uses PyTorch, TorchVision, pandas, NumPy, scikit-learn,
Matplotlib, Pillow, tqdm, and requests. See `requirements.txt` for the full
list.
