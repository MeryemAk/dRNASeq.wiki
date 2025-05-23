This usage guide provides instructions on how to use the **dRNASeq** analysis pipeline. It assumes that you have successfully installed all necessary dependencies as described in the [Installation Guide](https://github.com/MeryemAk/dRNASeq/wiki/Installation-Conda).

---

## Pipeline Overview

The dRNASeq pipeline is designed for the analysis of **Nanopore RNA sequencing data**, with the goal of characterizing both host and microbial gene expression. The pipeline includes the following steps:

1. **Configuration file** - Define settings and parameters for the scripts within this file.  
2. **Raw Data Processing** – Quality control and trimming of raw Nanopore reads.
3. **Alignment** – Mapping reads to a reference genome (Homo sapiens, Candida albicans, and selected bacteria).
4. **Counting** – Gene-level quantification.
5. **Taxonomic Classification** – Assigning taxonomic labels to unmapped reads.
6. **Differential Analysis** – Identifying differentially expressed genes (**not yet implemented**).

> **Note**: This usage guide explains how to run the scripts. For detailed parameters and logic, please refer to the [Standard Operating Procedure for scripts](https://github.com/MeryemAk/dRNASeq/wiki/Standard-Operating-Procedure-for-scripts)

---

## Getting Started

### 1. Install and activate the Conda Environment  
Before running the pipeline, install and activate the Conda environment:
```bash
./1.linuxsetup
conda activate dRNAseq  # To deactivate the environment later, use `conda deactivate`
```  

### 2.  **Navigate to the scripts directory:**  
Change into the directory where the pipeline scripts are located:
```bash
cd /path/to/your/cloned/dRNASeq/scripts      # (Replace `/path/to/your/cloned/dRNASeq/scripts` with the actual path to the repository on your system)
```

### 3. Check whether the parameters in the config file are correct.  
Open the configuration file with notepad (or any other text editor). Change the location of folders and files to their correct location before running the scripts.

## Running the Pipeline  
### Step 1. Merging  
Merge all FASTQ files from a single barcode using the 2.merge.sh script:  
```bash
./2.merge.sh <input directory>     #Replace <input_directory> with the path to your raw FASTQ files.
```

### Step 2. Quality Control (QC)  
Perform QC on the merged fastq files.  
```bash
./3.qc.sh
```

### Step 3. Trimming  
Trim full-length nanopore cDNA reads using Pychopper.

```bash
./4.pychoper.sh
```  
(Optional: Re-run `3.qc.sh` after trimming to assess post-trimming quality. Back up the original QC reports before rerunning the script, as they will be overwritten!)

### Step 4. Mapping  
The mapping process follows a cascading approach. First, reads are aligned to the human reference genome using minimap2. Any reads that do not align are then remapped to the Candida albicans genome. The remaining unmapped reads are finally mapped to a reference set of bacterial genomes associated with Bacterial Vaginosis. To run the mapping step, execute:  
```bash
./5.mapping.sh
```

### Step 5. Counting  
Counting the genes is performed with the bambu tool. First the [Docker image of bambu](https://github.com/MeryemAk/dRNASeq/wiki/Installation-Docker) needs to be built. Run the `6.counting.sh` script after.  
```bash
./6.counting.sh
```

### Step 6. (optional): Taxonomic classification of unmapped reads with Kraken2.  
This step will take final unmapped reads and classify them using the VMGC database. This will give the user more insight on which bacteria are present in the sample.  
```bash
./7.kraken.sh
```

### Step 7. Differential gene expression analysis in R (not yet implemented).