# Unsupervised Learning Final Project

**COMP257 – Final Group Project**

**Dataset:** `umist_cropped.mat`

## Project Overview

This repository contains the final project for the Unsupervised Learning course. The objective is to develop a complete face-recognition pipeline using both unsupervised and supervised learning methods. The work includes:

- Data preparation and splitting
- Dimensionality reduction (PCA, Autoencoder, optional t-SNE/UMAP)
- Clustering (K-Means, Hierarchical, DBSCAN)
- Neural network classification (ANN or CNN)
- Visualization and performance analysis

All collaborators share equal rights and responsibilities in this project. Every team member can contribute code, review work, submit improvements, and participate equally in all project decisions.

## Collaboration Workflow

### 1. Clone the Repository

```bash
git clone https://github.com/<your-team-repo>.git
cd <repo-folder-name>
```

### 2. Create a Branch Before Working

```bash
git checkout -b yourname/feature-name
# Example:
# git checkout -b ujjwal/data-preparation
```

### 3. Commit Your Changes

```bash
git add .
git commit -m "Implemented PCA dimensionality reduction"
```

### 4. Push Your Branch

```bash
git push origin yourname/feature-name
```

### 5. Create a Pull Request (PR)

1. Go to the GitHub repository.
2. Click "Compare & Pull Request".
3. Add a clear explanation of what you changed.
4. Request a teammate to review it.
5. After review, merge it into main.

This ensures clean collaboration with minimal conflicts.

## Virtual Environment Setup

### Create a Virtual Environment

**macOS/Linux:**

```bash
python3 -m venv venv
source venv/bin/activate
```

**Windows:**

```bash
python -m venv venv
venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Updating Dependencies

If you install a new package:

```bash
pip install <package-name>
pip freeze > requirements.txt
```

Always update `requirements.txt` so all collaborators share the same environment.

## Project Folder Structure

This is a recommended structure to help with organization. It is not mandatory, but following it makes collaboration efficient.

```
GroupX_comp257Project/
│
├── data/
│   ├── raw/                      # Original dataset (umist_cropped.mat)
│   ├── processed/                # Preprocessed/split numpy files (train/val/test)
│   └── README.md                 # Dataset notes
│
├── notebooks/
│   ├── 01_data_preparation.ipynb
│   ├── 02_dimensionality_reduction.ipynb
│   ├── 03_clustering.ipynb
│   ├── 04_supervised_nn.ipynb
│   └── exploratory/              # Optional additional experiments
│
├── src/
│   ├── data/                     # Loading, splitting, preprocessing scripts
│   ├── dimred/                   # PCA, Autoencoder, t-SNE/UMAP implementations
│   ├── clustering/               # K-Means, DBSCAN, Hierarchical Clustering
│   ├── models/                   # NN/CNN architectures and training scripts
│   ├── utils/                    # Visualization, metrics, helper functions
│   └── __init__.py
│
├── results/
│   ├── plots/                    # All result figures
│   ├── models/                   # Saved neural network models
│   └── logs/                     # Training and clustering logs
│
├── scripts/
│   ├── run_all.py                # Optional: Executes the entire pipeline
│   ├── train_cnn.py
│   ├── perform_clustering.py
│   └── generate_plots.py
│
├── report/
│   ├── project_report.pdf        # Final report
│   ├── figures/                  # Images used inside the report
│   └── references.bib            # Optional bibliography
│
├── requirements.txt
├── README.md
└── .gitignore
```

## Purpose of Each Folder

### `data/`

Contains the dataset and any processed forms of it.

- `raw/` holds untouched dataset.
- `processed/` stores normalized or split arrays generated during preprocessing.

### `notebooks/`

Used for experimentation and step-by-step workflows corresponding to each stage of the project.

### `src/`

Contains reusable Python modules, organized into subfolders for data, dimensionality reduction, clustering, models, and utilities.

### `results/`

Stores outputs such as plots, saved model weights, logs, and evaluation artifacts.

### `scripts/`

Holds command-line scripts for training, clustering, plot generation, and optionally running the entire pipeline end to end.

### `report/`

Contains the final written project report and supporting figures.