# Geometric Characterization of Abdominal Aortic Aneurysms with PCA

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pablillo77/geometric-characterization-of-AAA-with-PCA/blob/main/PCA_Shape_Modes_public.ipynb)

A **statistical shape model** of abdominal aortic aneurysms (AAA) built from 3D CT-derived geometry. Instead of analyzing each anatomical measurement in isolation, the model finds the **principal directions of shape variation** across a patient cohort, reducing a high-dimensional geometry problem to a handful of interpretable *shape modes*.

MSc thesis project, *Three-dimensional geometric characterization of AAA in a local population*, defended at Universidad Favaloro (Jun 2025).

---

## What this does

Each aneurysm is summarized by a set of geometric measurements (diameters, lengths, angles). The pipeline turns those raw measurements into a compact, interpretable model of how aneurysm shape varies across patients, and whether that variation clusters into distinct morphological groups.

## Method

1. **Data preparation.** Geometric measurements per patient (15 shape variables: diameters, lengths, angles), one row per patient.
2. **Standardization + PCA.** Variables live in different units (cm vs. degrees), so each is standardized before PCA runs on the correlation matrix, preventing any single variable from dominating by scale.
3. **Dimensionality selection.** A scree plot (per-component and cumulative variance) identifies how many modes to retain. **Five principal components explain ~80% of total shape variance.**
4. **Projection to shape space.** Each patient becomes a point whose coordinates are their shape scores along each mode.
5. **Clustering.** K-Means and Ward hierarchical clustering (with dendrogram) group patients by shape; an interactive 3D scatter (PC1, PC2, PC3) shows the separation.
6. **Morphological profiling.** Per-cluster boxplots reveal which diameters and angles distinguish each group, giving the clusters an anatomical reading.
7. **Shape-mode reconstruction.** Synthetic shapes are reconstructed by moving plus/minus k times sigma along each principal direction from the mean shape, making each abstract component visually interpretable.

## Key result

Five principal components capture roughly 80% of the geometric variance in a cohort of 26 patients, establishing a compact reference framework relevant to **adaptive endograft design** and **clinical simulation**.

![Scree plot: variance per component and cumulative variance](docs/scree_plot.png)

Hierarchical clustering (Ward linkage) on the standardized measurements:

![Dendrogram of patients by aneurysm shape](docs/dendrogram.png)

## Data & privacy

The repository contains **no raw patient data and no CT images**. `data/aaa_geometry_deidentified.csv` holds only the 15 **derived geometric measurements** used by the model, with neutral codes (`P01` to `P26`) in place of any patient identifier.

## Tech stack

Python, NumPy, pandas, scikit-learn (PCA, KMeans, AgglomerativeClustering), SciPy, Matplotlib, Seaborn.

## Run it

Click the **Open in Colab** badge above. No local setup required.

To run locally:

```bash
pip install -r requirements.txt
jupyter notebook PCA_Shape_Modes_public.ipynb
```

---

*Author: Pablo Giménez. MSc Biomedical Engineering, MSc Electronics Engineering.*
