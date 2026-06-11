# D-EEG Analysis

Analysis code and notebooks for:

> **Heterogeneity of Brain Dynamics in Genetic and Neurodevelopmental Conditions**  
> Dubois et al., 2025  
> Project website: https://dub21.github.io/D-EEG

## Overview

This repository contains the full analysis pipeline used in the paper, from EEG preprocessing to normative modelling and figure generation. Data are stored on Compute Canada; access to individual datasets is described in the paper and on the project website.

## Dependencies

Install the required libraries before running the pipeline:

| Step | Library | Version | Repository |
|------|---------|---------|------------|
| Preprocessing & source reconstruction | PPSPrep | latest | https://github.com/ppsp-team/PPSPrep |
| Feature extraction | Markers | latest | https://github.com/Dub21/Markers |
| Normative modelling | PyNM | v1.0.0b8 | https://github.com/ppsp-team/PyNM |

## Pipeline

### Step 1 — Preprocessing & source reconstruction

EEG preprocessing and eLORETA source reconstruction using PPSPrep:

```bash
bash scripts/01_preprocessing.sh
```

### Step 2 — Feature extraction

Spectral, connectivity, and entropy feature extraction using Markers:

```bash
bash scripts/02_features.sh
```

### Step 3 — Data aggregation & normative modelling

Aggregates feature dataframes across datasets, applies IQR filtering, and fits GAMLSS normative models using PyNM. Also generates normative trajectory PNGs and saves model statistics:

```
notebooks/03_normative_modelling.ipynb
```

### Step 4 — Results & figures

Generates all figures and statistical results reported in the paper:

```
notebooks/04_figures.ipynb
```

## Data access

| Dataset | Access |
|---------|--------|
| HBN | Public: https://fcon_1000.projects.nitrc.org/indi/cmi_healthy_brain_network/ |
| VIP / Simons Searchlight | SFARI Base: https://base.sfari.org/dataset/DS0000050 |
| ABB, ABC-CT, CHUV, CIN, MGF, RDB | Upon reasonable request to the corresponding authors |

## Citation

If you use this code or the normative models, please cite:

```bibtex
@article{Dubois2025heterogeneity,
  title={Heterogeneity of Brain Dynamics in Genetic and Neurodevelopmental Conditions},
  author={Dubois, Adrien E.E. and others},
  journal={},
  year={2025},
  url={https://dub21.github.io/D-EEG}
}
```

## Contact

For questions about the analysis pipeline or to request access to normative models, please contact the corresponding authors or open an issue on this repository.
