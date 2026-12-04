# CS 4223 Bioinformatics I: soil microbiome, alpha diversity, community similarity, unclassified ASVs and phylogeny

The data are 16S rRNA amplicon results from 25 soil samples (5 parks, 5 samples each). **Data source:** Canvas

Three notebooks make up this part of the project:

- `01_alpha_diversity`: how diverse each sample and park is (observed ASVs, Shannon diversity, differences between parks).
- `02_beta_diversity_community_similarity`: how similar the park communities are (Bray-Curtis distance, within-park versus between-park similarity).
- `03_unclassified_asvs`: what the unclassified ASVs might be (BLAST, alignment, tree, interpretation).

## Folder layout

```
README.md
01_alpha_diversity.ipynb
02_beta_diversity_community_similarity.ipynb
03_unclassified_asvs.ipynb
data/
  raw/         input files
  processed/   tables exported
outputs/
  figures/     final plots and the tree
```

## Inputs (`data/raw/`)

| File | What it is |
|---|---|
| `ASV_counts_25_samples.csv` | ASV count table |
| `ASV_sequences_with_taxonomy.csv` | ASV sequences with taxonomy |
| `sample_metadata.csv` | Sample ID, park and FASTQ |
| `*HitTable*.csv` | BLAST Hit Table (CSV) |
| `reference_hits.fasta` | Sequences of the BLAST hit references |

## Outputs

**01_alpha_diversity**

| File |
|---|
| `data/processed/alpha_diversity.csv` (observed ASV richness and Shannon diversity for each sample) |
| `data/processed/alpha_diversity_by_park.csv` (average richness and Shannon diversity for each park) |
| `outputs/figures/alpha_diversity_by_park.png` (boxplots by park) |

**02_beta_diversity_community_similarity**

| File |
|---|
| `data/processed/bray_curtis_distance_matrix.csv` (Bray-Curtis distance between the 25 samples) |
| `data/processed/pairwise_similarity.csv` (similarity for every pair of samples, within park or between park) |
| `outputs/figures/asv_distance_pca.png` (distances between the most abundant ASVs) |
| `outputs/figures/within_vs_between_park_similarity.png` (within-park versus between-park similarity) |

**03_unclassified_asvs**

| File |
|---|
| `data/processed/blast_settings.csv` (BLAST database, program, settings and run date) |
| `data/processed/curated_blast_hits.csv` (curated BLAST-hit table) |
| `outputs/figures/msa_heatmap.png` (alignment plot) |
| `outputs/figures/unclassified_asvs_tree.nwk` and `unclassified_asvs_tree.png` (phylogenetic tree) |
| `data/processed/asv_identity_interpretation.csv` (interpretation) |

## Setup

- Python 3.9 or newer and Jupyter (a browser-based Jupyter with the Pyodide kernel also works)
- Python packages: `pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`, `scikit-learn` and `biopython`

```
pip install jupyter pandas numpy scipy matplotlib seaborn scikit-learn biopython
```

## Run order

Start Jupyter from the project folder (the folder that contains `data/` and `outputs/`). Both notebooks read and write `data/` and `outputs/` relative to that folder. Run 01 first, then 02, then 03.

### 01_alpha_diversity

Open `01_alpha_diversity.ipynb` and run the cells from top to bottom:

1. **Setup and load data.** Loads the count table and `sample_metadata.csv` from `data/raw/` and puts the samples in the same order.
2. **Alpha diversity.** Calculates observed ASV richness and Shannon diversity for each sample (`alpha_diversity.csv`).
3. **Plots.** Boxplots of both measures by park (`alpha_diversity_by_park.png`).
4. **Park averages.** Gives the average richness and Shannon diversity for each park (`alpha_diversity_by_park.csv`).

### 02_beta_diversity_community_similarity

Open `02_beta_diversity_community_similarity.ipynb` and run the cells from top to bottom:

1. **Setup and load data.** Loads the three input files from `data/raw/` and builds the taxonomy table.
2. **ASV distance plot.** Keeps the 50 most abundant ASVs after filtering rare ones, and plots the distances between ASVs by phylum (`asv_distance_pca.png`).
3. **Sample distances.** Converts counts to relative abundance and computes Bray-Curtis distance and similarity between the samples (`bray_curtis_distance_matrix.csv`).
4. **Park labels and pairs.** Takes each sample's park from `sample_metadata.csv`, then compares every pair of samples as within park or between park (`pairwise_similarity.csv`).
5. **Within versus between parks.** Plots the two groups (`within_vs_between_park_similarity.png`) and runs a Mann-Whitney test.

### 03_unclassified_asvs

Open `03_unclassified_asvs.ipynb` and run the cells from top to bottom:

1. **Setup, load data and check the IDs.** Setup libraries and path. Load data and check IDs.
2. **3.1 Select ASVs.** Picks 20 unclassified ASVs (the 5 most abundant with no kingdom label and the 15 most abundant with no phylum label).
3. **3.2 BLAST.** Run the cell and copy its text output. Go to https://blast.ncbi.nlm.nih.gov/Blast.cgi, choose Nucleotide BLAST and paste the text into the query box. Use the database 16S ribosomal RNA sequences (Bacteria and Archaea), the program Somewhat similar sequences (blastn) and an Expect threshold of 10. When it finishes, use Download All > Hit Table (CSV) and save the file in `data/raw/`.
4. **3.2b Save the BLAST settings.** Check that the run date in the cell is the date you ran BLAST, then run the cell.
5. **3.3 Curated BLAST-hit table.** Reads Hit Table in `data/raw/` and keeps the best 5 hits per ASV.
6. **3.4a and 3.4b Reference sequences.** Run 3.4a and copy its text output. Paste it into the search box at https://www.ncbi.nlm.nih.gov/nuccore/ and click Search. Then use Send to > Complete Record > File > Format: FASTA > Create File, save the file as `data/raw/reference_hits.fasta`, and run 3.4b.
7. **3.5 Alignment, 3.6 tree, 3.7 interpretation.**
