# PG-INR-SR Raman Imaging Reconstruction Framework

A self-supervised computational framework for Raman spectral denoising and super-resolution reconstruction using PG-INR-SR.

---

# Project Overview

This project implements a complete computational workflow for Raman imaging analysis, including:

- Raman spectral preprocessing
- Self-supervised denoising
- PG-INR-SR super-resolution reconstruction
- Raman mapping generation
- CSV export for Raman visualization platforms
- Reproducible computational analysis

The framework is designed to improve low-signal Raman imaging data suffering from:

- low spatial resolution
- spectral noise
- weak signal contrast
- blurry cellular structures

The proposed pipeline enhances both spectral consistency and spatial detail while preserving Raman signal characteristics.

---

# Repository Structure

```text
FYP/
│
├── data/
│   ├── raw_csv/
│   ├── raw_npy/
│   ├── denoised_npy/
│   └── sr_npy/
│
├── output/
│   ├── mapping_sr.csv
│   ├── mapping_denoised.csv
│   ├── metrics.csv
│   ├── figures/
│   └── intermediate/
│
├── src/
│   ├── preprocess.py
│   ├── denoise.py
│   ├── sr_inference.py
│   ├── mapping.py
│   ├── evaluate.py
│   └── visualization.py
│
├── toy_data/
│   └── sample_mapping.csv
│
├── requirements.txt
├── LICENSE
└── README.md
```

---

# Installation

## Create Conda Environment

```bash
conda create -n raman python=3.10
conda activate raman
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Dependencies

```text
numpy
pandas
matplotlib
opencv-python
tqdm
scikit-image
torch
torchvision
```

---

# Pipeline Description

## 1. Raman Spectral Preprocessing

### Purpose

Convert raw Raman mapping CSV files into structured numerical arrays for downstream analysis.

### Input

```text
mapping.csv
```

### Output

```text
raw_npy/
```

### Example

```bash
python src/preprocess.py
```

---

## 2. Self-Supervised Denoising

### Purpose

Apply self-supervised denoising to suppress random spectral noise while preserving Raman signal features.

### Input

```text
raw_npy/
```

### Output

```text
denoised_npy/
```

### Example

```bash
python src/denoise.py
```

---

## 3. PG-INR-SR Super-Resolution Reconstruction

### Purpose

Perform super-resolution reconstruction using the PG-INR-SR framework.

### Features

- Implicit Neural Representation (INR)
- Self-supervised learning
- Spatial consistency constraints
- Reference-guided reconstruction

### Input

```text
denoised_npy/
```

### Output

```text
sr_npy/
```

### Example

```bash
python src/sr_inference.py
```

---

## 4. Raman Mapping Generation

### Purpose

Convert reconstructed NPY files into Raman mapping CSV files compatible with Raman visualization platforms such as ramapp.io.

### Input

```text
sr_npy/
```

### Output

```text
mapping_sr.csv
```

### CSV Format

| x | y | intensity |
|---|---|---|

### Example

```bash
python src/mapping.py
```

---

## 5. Reconstruction Evaluation

### Purpose

Generate quantitative statistics for reconstruction quality assessment.

### Input

```text
sr_npy/
```

### Output

```text
metrics.csv
```

### Example

```bash
python src/evaluate.py
```

---

# Example Outputs

```text
output/
├── mapping_sr.csv
├── mapping_denoised.csv
├── metrics.csv
├── figures/
│   ├── sr_vs_raw.png
│   ├── denoise_comparison.png
│   └── mapping_sr.png
```

---

# Reproducibility

This repository includes:

- reproducible scripts
- intermediate datasets
- representative outputs
- toy example data
- documented computational workflow

Due to GitHub storage limitations, only representative outputs and small testing datasets are included.

---

# Toy Data

A small example dataset is provided for testing:

```text
toy_data/sample_mapping.csv
```

Users can run the entire pipeline using the toy dataset before applying it to full Raman imaging experiments.

---

# Biological Significance

This framework demonstrates the feasibility of self-supervised Raman image enhancement under low-signal conditions.

The proposed computational workflow improves:

- spatial resolution
- Raman signal stability
- visualization of cellular structures
- downstream bioinformatics analysis reliability

The framework provides a computational solution for label-free Raman imaging enhancement.

---

# License

This project is released under the MIT License.

---

# Contact

Yanfeng Jin  
Bioinformatics  
Xi’an Jiaotong-Liverpool University

