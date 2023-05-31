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

###  Analysis
# Number of cases per week and per sex (male/female) 

# Number of cases per age group and per sex (male/female)

# Number of cases per city and per sex (male/female)

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjZmLS495qM7rde_wGMpjP71nb0xhTJzbJE4zp6iwV4bDP8U8O0N7cUHzDg9ZBQlwKSWH6lOptX__5bcVE71SYgW2hmSXxyat2YnIlO5ux3ennh3o8JyFD59qVWg3qL6Hhza9GPxx-5VrV8YiGZ4G1vTDfV7b7FUb_7P3sMLkDNTRwOX1O4CjcsTVSQ/s900/plot_Numero%20de_casos_por_cidade.png)

# Temporal distribution of lineages

# Temporal frequency of lineages

# Principal component of samples per lineage

# Outlier analyses (possible new variant)


