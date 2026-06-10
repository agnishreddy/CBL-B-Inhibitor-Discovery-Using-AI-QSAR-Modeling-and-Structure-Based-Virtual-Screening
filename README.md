# AI-Powered Small Molecule Intracellular Immunotherapy Discovery Platform

This project demonstrates an end-to-end computational drug discovery workflow for identifying potential small-molecule inhibitors of intracellular immune checkpoint regulators, with an initial focus on CBL-B (Casitas B-lineage Lymphoma-B), a validated target in cancer immunotherapy.

Unlike traditional antibody-based immunotherapies that primarily target extracellular proteins, this platform explores the discovery of small molecules capable of penetrating solid tumors and cellular membranes to modulate intracellular immune signaling pathways.

The workflow integrates public bioactivity databases, protein structure prediction resources, machine learning models, and molecular docking to prioritize candidate compounds for future experimental validation.

## Objectives

* Identify intracellular immunotherapy targets
* Retrieve and curate bioactivity data from ChEMBL
* Build target-specific QSAR models
* Generate and evaluate novel candidate molecules
* Retrieve AlphaFold protein structures
* Perform structure-based virtual screening
* Rank compounds using combined activity and docking scores
* Create a reproducible AI-assisted drug discovery workflow

## Technologies Used

### Data Sources

* ChEMBL
* UniProt
* AlphaFold Database

### Computational Chemistry

* RDKit
* Meeko
* AutoDock Vina

### Machine Learning

* Scikit-Learn
* Random Forest Regressor
* Gradient Boosting Regressor

### Data Processing

* Pandas
* NumPy
* Matplotlib

## Workflow

1. Target Selection (CBL-B)
2. ChEMBL Bioactivity Retrieval
3. Dataset Cleaning and Standardization
4. Molecular Descriptor Generation
5. QSAR Model Training
6. Candidate Molecule Generation
7. AlphaFold Structure Retrieval
8. Ligand Preparation
9. Molecular Docking
10. Candidate Ranking
11. Experimental Validation Planning

## Results

### Dataset Statistics

* Raw bioactivity records: 1,252
* Cleaned molecules: 690
* Active compounds: 453

### Model Performance

* Random Forest Cross-Validation R²: ~0.75
* Random Forest Test R²: ~0.83
* RMSE: ~0.54

### Structure-Based Screening

* AlphaFold structure successfully retrieved
* Docking campaign completed
* Candidate molecules ranked according to predicted activity and binding affinity

## Important Disclaimer

This project does not claim the discovery of a clinically effective drug candidate.

The generated compounds represent computationally prioritized candidates that require:

* Chemical synthesis
* Biophysical binding assays
* Cellular validation
* In vivo efficacy testing
* Safety assessment

before any therapeutic conclusions can be made.

## Future Improvements

* Larger virtual screening libraries
* Molecular dynamics simulations
* ADMET prediction models
* Generative AI molecule design
* Multi-target immunotherapy screening
* Active learning optimization loops

## Research Significance

This project demonstrates how publicly available biomedical datasets and modern AI methods can be integrated into a practical computational drug discovery pipeline for immuno-oncology applications.
