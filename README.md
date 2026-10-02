# Brain Tumor Diagnosis Using MRI and CNNs

This repository contains my contributions to a larger **Erdős Institute Data Science Project (Fall 2025)** on brain tumor diagnosis using MRI data and deep learning.

**Full group project:**  
https://github.com/Erdos-Projects/fall-2025-brain-tumor-diagnosis

## Project Overview

The project uses the **UCSF Preoperative Diffuse Glioma MRI (UCSF-PDGM)** dataset from The Cancer Imaging Archive (TCIA) to explore whether MRI scans and clinical metadata can be used to support brain tumor classification.

This personal repository focuses primarily on two binary classification tasks:

1. **Glioblastoma vs. lower-grade gliomas**
2. **IDH mutation status: IDH-wildtype vs. IDH-mutant**

The models combine multi-modal MRI data with selected clinical metadata using a 2D convolutional neural network (CNN) with metadata fusion.

## Dataset

Data source:

> Calabrese, E., Villanueva-Meyer, J., Rudie, J., Rauschecker, A., Baid, U., Bakas, S., Cha, S., Mongan, J., Hess, C. (2022).  
> *The University of California San Francisco Preoperative Diffuse Glioma MRI (UCSF-PDGM), Version 5.*  
> The Cancer Imaging Archive.  
> https://doi.org/10.7937/tcia.bdgf-8v37

The dataset includes MRI scans together with clinical and molecular metadata.

For the models in this repository:

- **Glioblastoma vs. Others**
  - 396 glioblastoma cases
  - 99 lower-grade glioma cases
  - MRI modalities: ADC, FLAIR, T1, T1c, and T2
  - Metadata features: sex, age, IDH mutation status, and 1p/19q codeletion status

- **IDH Mutation Classifier**
  - 392 IDH-wildtype cases
  - 103 IDH-mutant cases
  - MRI modalities: FLAIR, T1, T1c, and T2
  - Metadata features: sex and age

## Approach

### Exploratory Data Analysis

The EDA examines clinical and molecular characteristics of the dataset, including:

- Tumor grade distribution
- Age distribution
- Sex distribution
- IDH mutation status
- 1p/19q codeletion status

### MRI Preprocessing

For each patient, a 2D MRI slice corresponding to the plane of maximum tumor area is selected using the tumor segmentation mask. The selected MRI modalities are then combined with clinical metadata for model training.

### Train / Validation / Test Split

A patient-level split is used:

- 20% of patients are held out as the final test set
- The remaining patients are divided into training and validation sets

This keeps the final test data separate from model development.

## Models

### Glioblastoma vs. Other Gliomas

A hybrid **2D CNN + metadata** model is used to classify glioblastoma versus lower-grade gliomas.

The CNN extracts features from the MRI images, while a separate fully connected branch processes clinical metadata. The two representations are combined for the final prediction.

### IDH Mutation Classification

A second hybrid CNN model predicts whether a glioma is IDH-wildtype or IDH-mutant. The model uses four MRI modalities together with age and sex.

## Repository Contents

| File | Description |
|---|---|
| `EDA.ipynb` | Exploratory analysis of the UCSF-PDGM metadata |
| `Glioblastoma and IDH mutation.ipynb` | Preprocessing and CNN modeling for glioblastoma and IDH mutation classification |
| `GBM_classifier.pth` | Saved weights for the glioblastoma-vs-others classifier |
| `IDH_classifier.pth` | Saved weights for the IDH mutation classifier |
| `UCSF-PDGM-metadata_v5.csv` | Metadata used in the analysis |

## Group Project

The full team repository contains additional work by the project group, including:

- 3D tumor vs. no-tumor classification
- 2D tumor vs. no-tumor classification
- 2D glioblastoma vs. other gliomas
- 2D IDH mutation classification

Full repository: https://github.com/Erdos-Projects/fall-2025-brain-tumor-diagnosis

### Team Members

- Chris Ewasiuk
- Jacob Johnson
- Wenwen Li
- Suo-Jun Tan

## Notes

This repository is intended as a portfolio of my contributions to the group project. For the complete project structure, additional models, presentation materials, and collaborative work, please refer to the full team repository linked above.

This work is for educational and research purposes and is not intended for clinical diagnosis or medical decision-making.
