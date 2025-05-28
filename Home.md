Welcome to the dRNASeq wiki!  
Clone this wiki with: `git clone https://github.com/MeryemAk/dRNASeq.wiki.git`  
Questions: meryem191101@gmail.com

## What is dRNASeq?

dual RNA sequencing (dRNASeq) analysis is designed to enable researchers to identify differentially expressed genes in both the host and pathogen at the same time. The host in this project is the Homo sapiens and the pathogens are yeast cells causing vulvovaginal candidiasis and bacteria causing bacterial vaginosis. The data used in this pipeline are vaginal swabs sequencing through Nanopore sequencing.

## Getting Started

This GitHub repository contains two ways of executing the pipeline. 1) A fully automated Nextflow script within Docker or 2) Individual scripts that have to be executed manually within a Conda environment.

**Explore the Documentation for Nextflow:**  
    * **[Installation of Docker](https://github.com/MeryemAk/dRNASeq/wiki/Installation-Docker):** Learn how to install Docker on your system.  
    * **[Usage of Nextflow script](https://github.com/MeryemAk/dRNASeq/wiki/Usage-Nextflow):** Find detailed instructions and examples on how to run the Nextflow pipeline.  
    * **[Standard Operating Procedure for Nextflow](https://github.com/MeryemAk/dRNASeq/wiki/Standard-Operating-Procedure-for-Nextflow):** Discover practical use cases and step-by-step tutorials demonstrating the Nextflow script.

**Explore the Documentation for the scripts:**  
    * **[Standard Operating Procedure for scripts](https://github.com/MeryemAk/dRNASeq/wiki/Standard-Operating-Procedure-for-scripts):** Start with the step-by-step tutorials demonstrating the scripts.  
    * **[Installation of Conda](https://github.com/MeryemAk/dRNASeq/wiki/Installation-Conda):** Learn how to install Conda on your system and set up the Conda environment.  
    * **[Usage of scripts](https://github.com/MeryemAk/dRNASeq/wiki/Usage-scripts):** Find detailed instructions and examples on how to run the scripts.  

**Requirements:**  
    * **[Kraken database](https://github.com/MeryemAk/dRNASeq/wiki/Kraken-database):** Before running the script, download the Kraken database.  
    * **[Reference genomes and annotation files](https://github.com/MeryemAk/dRNASeq/wiki/Reference-genomes):** Before mapping or counting, the reference genomes and annotation files need to be downloaded.  
    * **[rRNA silva database](https://github.com/MeryemAk/dRNASeq/wiki/Silva-database):** For the removal of rRNA from the sample, download the silva database
 