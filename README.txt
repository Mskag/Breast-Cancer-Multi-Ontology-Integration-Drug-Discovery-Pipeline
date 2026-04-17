# Breast Cancer Multi-Ontology Integration & Drug Discovery Pipeline

## 📖 Overview

This project presents a **bioinformatics pipeline** that integrates multiple biomedical ontologies and external drug databases to model relationships between **genes, diseases, phenotypes, and therapies** in breast cancer.

It combines:

* Gene Ontology (GO)
* Disease Ontology (DO)
* Human Phenotype Ontology (HPO)
* ChEMBL drug database
* OWL-based semantic modeling

The pipeline enables **biological insight generation** and **patient-specific drug recommendations**.

---

## Key Features

* Multi-ontology integration (GO, DO, HPO)
* Gene function analysis (BRCA1, TP53, etc.)
* Knowledge graph construction using NetworkX
* Drug-target mapping via ChEMBL API
* Patient variant to drug matching
* OWL ontology creation for semantic representation
* Exportable datasets (CSV, OWL)

---

## Tech Stack

* Python
* Pandas, NumPy
* Pronto (ontology parsing)
* NetworkX (graph modeling)
* Matplotlib / Seaborn (visualization)
* Requests (API calls)
* Owlready2 (ontology modeling)
* Jupyter Notebook

---

## Project Structure

```
Breast_Cancer_Ontology_System/
│
├── Minor IMP.ipynb              # Main pipeline
├── breast_cancer_genes.csv      # Gene dataset
├── patient_drug_matches.csv     # Output results
├── breast_cancer.owl            # OWL ontology
├── README.md
└── requirements.txt
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/Breast_Cancer_Ontology_System.git
cd Breast_Cancer_Ontology_System
```

Install dependencies:

```bash
pip install pronto obonet networkx requests owlready2 pandas matplotlib seaborn
```

---

## Usage

Run the notebook:

```bash
jupyter notebook
```

Open:

```
Minor IMP.ipynb
```

Execute all cells to:

* Load ontologies (GO, DO, HPO)
* Extract breast cancer-related terms
* Map gene functions
* Build knowledge graph
* Fetch drug-target data
* Match patient variants to therapies
* Generate output files

---

## Workflow

1. **Ontology Parsing**

   * Load GO, DO, HPO using `pronto`
   * Extract relevant breast cancer terms

2. Gene Function Mapping

   * Analyze genes like BRCA1, TP53
   * Identify biological processes (DNA repair, cell cycle)

3. **Knowledge Graph**

   * Construct gene → process → disease → phenotype relationships

4. **Drug Integration**

   * Fetch drug data from ChEMBL API
   * Identify gene-targeted therapies

5. **Patient Matching**

   * Map genetic variants to potential drugs
   * Merge with clinical trial data

6. **Ontology Modeling**

   * Build OWL ontology using Owlready2
   * Represent gene-function-phenotype relationships

---

## Outputs

* `breast_cancer_genes.csv` → gene dataset
* `patient_drug_matches.csv` → drug recommendations
* `breast_cancer.owl` → ontology file

---

## Example Insights

* DNA repair pathways are strongly linked to breast cancer (via BRCA1)
* Identified drugs targeting key oncogenes and tumor suppressors
* Patient-specific variants mapped to clinically relevant therapies

---

## Future Improvements

* Integrate TCGA gene expression data
* Add network centrality analysis
* Implement machine learning models
* Build interactive dashboard (Streamlit)
* Expand to multi-disease analysis

---

## Applications

* Precision medicine
* Drug discovery and repurposing
* Clinical decision support
* Biomedical knowledge integration

---

