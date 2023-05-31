<!-- GETTING STARTED -->

# genomicSurveillanceR 
Script for bioinformatics of genomic surveillance from GISAID database. In the example, GISAID data from the Brazilian state of Sao Paulo (11-2022 to 04-2023) will be used.

### Installation and pre-requisites
sudo apt-get install mafft

sudo apt-get install fasttree

sudo apt-get install r-base

R libraries are described in the .r file

## Pre-processing
fasta_path="./1684404410482.sequences.fasta"

metadata_path="./1684404410482.metadata.tsv"

aln_path="./1684404410482.sequences.aln"

tree_path="./1684404410482.sequences.tree"

### Alignment
mafft --auto $fasta_path > $aln_path

### Tree
fasttree -nt $aln_path > $tree_path

## Usage
First, execute the pre-processing steps to compute alignement (mafft) and calculate tree (fasttree). Second, follow genomicSurveillanceR.script steps.

#  Analysis
### Number of cases per period and per sex (male/female)

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjedDPO-8KCLf3UMUakjISwwaiXd7v3IF37VsSZMwMm14nQBp3pDbxfrzMKG1C7FvvjW9J6grWG6pxjEXhc9F3ASc1nPo0qX468kePY1KOyqSGoL7i3a9R9oBXS7OW1bcPIuNAz1Ya4ME9EL1Xsvw9icVpeuLZ7q_JFonx8EjT0z3MugoHmw18EXXBc/s900/plot_number_of_cases_per_period.png) 

### Number of cases per age group and per sex (male/female)

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhcFnOG3wJS_gcu7OHf4HeRNCkhCHH2HCrqj6VIbcaUQMVqujNnCvKCzQ5o7uv5mxqUUQk0fbrVmc-3CmY884gHTYrgL8m72nGe4ayWvWIla-o_XIgjCKPiX_ohdp-p94N1vaERq4vJcTfD3la6f5ysE29bZapMS3_X370ahTB1lg9z5sZSAXDxLfaa/s900/plot_number_of_cases_per_age_group.png)

### Number of cases per city and per sex (male/female)

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEglXNfSF0fhWvADQAzV4pY36Rn07dfBNzmDEqXxOqqc-0zkACPUh2eGvSAV90HUhFknAG1Nv6K2hUljfJDS3ALlZ-OCqcVmPjL39QwZuqvSZgS9Vf113S1FzCHQTyFA4OJ9XYcgBQgCiCyjW4dU3okBilX_hAZxkZ-STvuS0agHGyo0F_Bw2QkJ5fIj/s900/plot_Numero%20de_casos_por_cidade.png)

### Temporal distribution of lineages

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjhSFf6-usViD9su19Fmpu0h1kj-f-ZuZ_JCpodF3DaMFea4VQr_4Nen9TuUY57TEARLYg8sIS6amWQzvCyO0rxwJ5Zft6OYmpf1oN7_qJtLXNvn4A7oTjzStW9nHrmoHlGN8Fn-XjXdwiws4JS0jkg1ayokqpu5TVsvATl5hlQciBybu6a7zGNCkWQ/s3000/plot_scheme_of_lineage_distribution.png)

### Scheme for frequency of lineages

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjhSFf6-usViD9su19Fmpu0h1kj-f-ZuZ_JCpodF3DaMFea4VQr_4Nen9TuUY57TEARLYg8sIS6amWQzvCyO0rxwJ5Zft6OYmpf1oN7_qJtLXNvn4A7oTjzStW9nHrmoHlGN8Fn-XjXdwiws4JS0jkg1ayokqpu5TVsvATl5hlQciBybu6a7zGNCkWQ/s3000/plot_scheme_of_lineage_distribution.png)

### Principal component of samples per lineage

### Outlier analyses (possible new variant)


