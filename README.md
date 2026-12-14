# Mapping Brain Regions Associated with OCD Using Neurosynth Data


**Name:** Lucia Carrasco Larios

**Date completed:** 14 December 2026

**Neurosynth concept:**

- [OCD](https://neurosynth.org/analyses/terms/ocd/)

This project visualizes brain regions that are reported in fMRI studies related to obsessive-compulsive disorder (OCD), using a meta-analysis map from Neurosynth. The statistical map is overlad on top of an Anatomical brain image to show where the significant voxels are located. A histogram of the z-values then shows how many voxels fall in each z value range.

## Table of contents
| Item | Description |
|---|---|
| homeassigment.ipynb | The Jupyter notebook with all the code and documentation |
| ocd_uniformity-test_z_FDR_0.01.nii | Neurosynth uniformity test map for the term "ocd", thresholded with FDR at 0.01 |
| anatomical.nii | Anatomical brain image used as the background 

## Python packages used
- nibabel
- nilearn
- matplotlib
- os 
- glob
