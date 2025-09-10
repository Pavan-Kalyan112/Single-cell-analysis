# Single-cell-analysis-
collection of collection of my hands-on experience working as a research intern in the field of system pharmacology and bioinformatics 

## Project Overview: Single-Cell Analysis

This repository contains two major workflows for analyzing single-cell data, each addressing different aspects of cellular heterogeneity and organization:

### 1. **Spatial Biology Analysis (Scanpy Workflow)**
This notebook demonstrates a full pipeline for spatial transcriptomics analysis using the Scanpy library. The workflow includes:
- **Data Loading:** Uses a built-in spatial transcriptomics dataset (human lymph node).
- **Quality Control:** Identifies mitochondrial genes, calculates QC metrics, and visualizes distributions of total counts and gene counts per cell.
- **Filtering:** Removes low-quality cells and genes based on count thresholds and mitochondrial content.
- **Normalization & Feature Selection:** Normalizes data, applies log transformation, and selects highly variable genes.
- **Dimensionality Reduction & Clustering:** Performs PCA, computes neighbors, applies UMAP for visualization, and clusters cells using the Leiden algorithm.
- **Spatial Visualization:** Plots spatial distribution of gene counts and clusters on tissue images.
- **Marker Gene Analysis:** Identifies and visualizes marker genes for each cluster.

**Scientific Significance:**
This workflow enables researchers to explore the spatial organization of cell types within tissue sections, identify cell clusters, and discover marker genes. It is valuable for understanding tissue heterogeneity, cell-cell interactions, and uncovering novel cell populations in spatial transcriptomics studies.

### 2. **Autoencoder for Gene Analysis (PyTorch Workflow)**
This notebook applies a neural network-based autoencoder to single-cell gene expression data for dimensionality reduction and cell clustering. The workflow includes:
- **Data Preparation:** Loads gene expression data, splits into training and validation sets.
- **Model Definition:** Implements an autoencoder with encoder and decoder modules using PyTorch.
- **Training:** Trains the autoencoder to learn compressed representations of the gene data.
- **Feature Extraction:** Extracts encoded features and visualizes them using UMAP.
- **Clustering & Visualization:** Groups cells based on their encoded features, revealing distinct cell populations. Uses metadata to annotate and visualize cell types.

**Scientific Significance:**
This approach helps reduce the complexity of high-dimensional gene expression data, making it easier to visualize and identify novel cell populations. The integration of gene and protein expression data (if available) further enhances clustering accuracy and biological insight.

---

## Summary
Together, these analyses provide a powerful toolkit for single-cell research:
- The **spatial biology workflow** reveals how cells are organized and interact within tissues.
- The **autoencoder workflow** uncovers hidden cell populations by reducing data dimensionality and enabling clear visualization and clustering.

These methods are essential for modern single-cell studies, helping researchers understand cellular diversity, tissue architecture, and the molecular basis of health and disease.
Spatial biology analysis: Using scanpy library to spatially visualize the single-cell information
## Detailed Explanation: Spatial Biology Analysis with Scanpy

This notebook demonstrates a comprehensive workflow for analyzing spatial transcriptomics data using the Scanpy library. The main steps and their purposes are as follows:

### 1. **Setup and Library Installation**
- Installs required Python packages (`scanpy`, `leidenalg`).
- Imports essential libraries: Scanpy, Pandas, Matplotlib, Seaborn.

### 2. **Data Loading and Quality Control**
- Loads a sample spatial transcriptomics dataset (`V1_Human_Lymph_Node`) using Scanpy's built-in datasets.
- Ensures gene names are unique and identifies mitochondrial genes.
- Calculates quality control (QC) metrics, such as total counts, number of genes per cell, and percentage of mitochondrial gene counts.

### 3. **Visualization of QC Metrics**
- Uses Seaborn and Matplotlib to plot distributions of total counts and gene counts per cell, helping to assess data quality and detect outliers.

### 4. **Filtering and Preprocessing**
- Filters cells based on minimum and maximum counts, and removes cells with high mitochondrial content (>20%).
- Filters genes to retain those expressed in at least 10 cells.

### 5. **Normalization and Feature Selection**
- Normalizes total counts per cell and applies log transformation.
- Identifies highly variable genes using the Seurat method (top 2000 genes).

### 6. **Dimensionality Reduction and Clustering**
- Performs Principal Component Analysis (PCA) for dimensionality reduction.
- Computes nearest neighbors and applies UMAP for visualization.
- Clusters cells using the Leiden algorithm, storing cluster labels.

### 7. **Spatial Visualization**
- Visualizes spatial distribution of total counts, gene counts, and clusters on tissue images using Scanpy's spatial plotting functions.

### 8. **Marker Gene Analysis**
- Identifies marker genes for each cluster using t-test ranking.
- Visualizes top marker genes for a selected cluster with a heatmap.

### **Purpose and Applications**
This workflow enables researchers to:
- Explore spatial organization of cell types in tissue sections.
- Identify cell clusters and their marker genes.
- Visualize gene expression patterns in spatial context.
It is useful for understanding tissue heterogeneity, cell-cell interactions, and discovering novel cell populations in spatial transcriptomics studies.

Autoencoder for gene analysis: Implement autoencoder based on pytorch framework to reduce the dimensionality of gene dataset. Use UMAP to visualize the result and group different type of cell based on UMAP1 UMAP2 feature. 
