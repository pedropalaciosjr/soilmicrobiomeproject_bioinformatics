# CS 4223 Bioinformatics I: soil microbiome, unclassified ASVs and phylogeny

Questions:

3. Why do some ASVs (amplicon sequence variants) remain unclassified?
4. Can sequence similarity (BLAST) and phylogeny help identify them?

The data are 16S rRNA amplicon results from 25 soil samples (5 parks, 5 samples each). **Data source:** [Canvas/Class Provided]

## Folder layout

```
03_unclassified_asvs.ipynb
README.md
data/
  raw/         original and downloaded input files (never edited)
  processed/   tables exported by the notebook
outputs/
  figures/     final plots and the tree
```

## Inputs (`data/raw/`)

| File | What it is | Where it comes from |
|---|---|---|
| `ASV_counts_25_samples.csv` | ASV count table | Project data |
| `ASV_sequences_with_taxonomy.csv` | ASV sequences with taxonomy | Project data |
| `sample_metadata.csv` | Sample ID, park and FASTQ | Project data |
| `*HitTable*.csv` | BLAST Hit Table (CSV) |
| `reference_hits.fasta` | Sequences of the BLAST hit references |

## Outputs

| File | What it is |
|---|---|
| `data/processed/blast_settings.csv` (BLAST database, program, settings and run date) |
| `data/processed/curated_blast_hits.csv` (curated BLAST-hit table) |
| `data/processed/unclassified_asvs_msa.fasta` and `unclassified_asvs_msa_full.fasta` |
| `outputs/figures/msa_heatmap.png` (alignment plot) |
| `outputs/figures/unclassified_asvs_tree.nwk` and `unclassified_asvs_tree.png` (phylogenetic tree) |
| `data/processed/asv_identity_interpretation.csv` (cautious identity interpretation) |

## Setup

- Python 3.9 or newer and Jupyter (a browser-based Jupyter with the Pyodide kernel)
- Python packages: `pandas`, `numpy`, `scipy`, `matplotlib`, `biopython`

## Run order

Open `03_unclassified_asvs.ipynb` from the project folder :

1. **Setup, load data and check the IDs.** Setup libraries and path. Load data and check IDs
2. **3.1 Select ASVs.** Picks 20 unclassified ASVs (the 5 most abundant with no kingdom label and the 15 most abundant with no phylum label).
3. **3.2 BLAST.** Run the cell and copy its text output. Go to https://blast.ncbi.nlm.nih.gov/Blast.cgi, choose Nucleotide BLAST and paste the text into the query box. Use the database **16S ribosomal RNA sequences (Bacteria and Archaea)**, the program **Somewhat similar sequences (blastn)** and an Expect threshold of 10. When it finishes, use **Download All > Hit Table (CSV)** and save the file in `data/raw/` 
4. **3.2b Save the BLAST settings.** Type the date you ran BLAST into `BLAST_RUN_DATE`
5. **3.3 Curated BLAST-hit table.** Reads Hit Table in `data/raw/` and keeps the best 5 hits per ASV.
6. **3.4a and 3.4b Reference sequences.** Run 3.4a and copy its text output. Paste it into the search box at https://www.ncbi.nlm.nih.gov/nuccore/ and click Search. Then use **Send to > Complete Record > File > Format: FASTA > Create File**, save the file as `data/raw/reference_hits.fasta`, and run 3.4b.
7. **3.5 Alignment, 3.6 tree, 3.7 interpretation.**
