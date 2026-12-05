# Bioinformatics and Network Medicine Projects

This repository contains two MSc-level network medicine studies that use protein-protein interaction (PPI) networks and gene-disease association (GDA) data to identify putative disease genes and evaluate drug-repurposing opportunities.

## Projects

| Project | Disease | Main methods | Outputs |
|---|---|---|---|
| [Renal cell carcinoma](renal-cell-carcinoma/) | Renal cell carcinoma (RCC) | Interactome reconstruction, DIAMOnD, DiaBLE, Random Walk with Restart, cross-validation, enrichment analysis, DGIdb and clinical-trial screening | Ranked putative genes, algorithm comparisons, enrichment overlap, network plots and drug candidates |
| [Steatohepatitis](steatohepatitis/) | Non-alcoholic steatohepatitis / NASH | Interactome reconstruction, DIAMOnD, DIAble and diffusion-based network ranking | Putative-gene lists and Cytoscape diffusion results |

## Repository structure

```text
.
├── README.md
├── renal-cell-carcinoma/
│   ├── renal_cell_carcinoma_analysis.ipynb
│   ├── README.md
│   ├── Report.pdf
│   └── results/
└── steatohepatitis/
    ├── Main - Project.ipynb
    ├── DIAble.py
    ├── README.md
    ├── Report.pdf
    └── Results/
```

## Methods

Both projects follow the same general network-medicine workflow:

1. Collect disease-associated genes from curated GDA sources.
2. Download human PPI data and construct a filtered interactome.
3. Extract the largest connected component for downstream analysis.
4. Apply seed-based or diffusion-based network algorithms to prioritize genes.
5. Compare candidate rankings and assess reproducibility or enrichment.
6. Map prioritized genes to known drug targets and assess repurposing candidates.

### Renal cell carcinoma

The RCC notebook reconstructs a disease-specific interactome and compares several network-based ranking methods using cross-validation. It also:

- reports precision, recall, F1 score and accuracy across algorithm thresholds;
- generates degree and betweenness network plots;
- performs functional and pathway-overlap analysis;
- ranks drugs that target the leading putative RCC genes;
- provides links for checking relevant ClinicalTrials.gov studies.

Open [the RCC notebook](renal-cell-carcinoma/Bioinformatics_Network_Medicine_Final_Project_Putative_disease_gene_identification_and_drug_repurposing_for_Renal_cell_carcinoma.ipynb) for the complete analysis. The result tables and figures are stored in [renal-cell-carcinoma/results](renal-cell-carcinoma/results/).

### Steatohepatitis

The NASH project builds a filtered human PPI network from BioGRID and starts with NASH-associated seeds from DisGeNET. It compares candidate gene lists produced by DIAMOnD, DIAble and diffusion at multiple thresholds. The standalone [DIAble.py](steatohepatitis/DIAble.py) module contains the DIAble implementation used in the notebook.

Open [the NASH notebook](steatohepatitis/Main%20-%20Project.ipynb) for the complete workflow and [steatohepatitis/Results](steatohepatitis/Results/) for generated gene lists.

## Software requirements

The notebooks were developed in Python and Jupyter. A typical environment includes:

- Python 3.9 or newer
- Jupyter Notebook or JupyterLab
- `pandas`
- `numpy`
- `scipy`
- `networkx`
- `scikit-learn`
- `matplotlib`
- `seaborn`
- `requests`

Install the main dependencies with:

```bash
python -m pip install notebook pandas numpy scipy networkx scikit-learn matplotlib seaborn requests
```

Some notebooks also use optional packages or download data through external APIs. Package names and imports should be checked in the relevant notebook before running it on a fresh environment.

## Running the projects

Clone the repository and start Jupyter from the repository root:

```bash
git clone <repository-url>
cd bioinformatics-and-networked-medicine
jupyter notebook
```

Then open:

- `renal-cell-carcinoma/Bioinformatics_Network_Medicine_Final_Project_Putative_disease_gene_identification_and_drug_repurposing_for_Renal_cell_carcinoma.ipynb`
- `steatohepatitis/Main - Project.ipynb`

Run the notebook cells from top to bottom. Update local file paths and external download endpoints if the source datasets are no longer available at the paths configured in the notebooks.

For standalone DIAble execution in the steatohepatitis project, use the command documented by the script:

```bash
cd steatohepatitis
python DIAble.py <network_file> <seed_file> <n> [alpha] [outfile_name]
```

The network file must contain an interaction pair in the first two columns, and the seed file must contain one seed gene per row.

## Data sources

Depending on the project and analysis stage, the notebooks use data from:

- BioGRID
- DisGeNET
- DISEASES
- DGIdb
- Enrichr
- ClinicalTrials.gov

The notebooks demonstrate research workflows and repurposing hypotheses. Generated rankings are not clinical recommendations and should be validated experimentally and clinically before use.

## Reports

Detailed methods and discussion are available in:

- [Renal cell carcinoma report](renal-cell-carcinoma/Report.pdf)
- [Steatohepatitis report](steatohepatitis/Report.pdf)

## License

Add a license file before distributing or reusing this repository. If the repository is intended for academic use, include the dataset and third-party-service terms applicable to your source data.
