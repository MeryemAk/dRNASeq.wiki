```bash
nextflow run main.nf --in_dir PATH --out_dir PATH
                         [--barcodes]
                         [--qc][--t_qc]
                         [--trimming] [--t-trimming]
                         [--mapping][--t_mapping]
                         [--kraken] [--t_kraken]
                         [--help]
 
For help: nextflow run main.nf --help
```

## Mandatory parameters
Two parameters are mandatory:
- in_dir: the input directory that contains the data that needed to be analysed
- out_dir: the output directory that will contain the results

Input should look like one of these examples:
  1. A fastq directory containing one subdirectory, which holds the FASTQ files (either in .fastq.gz or .fastq format):
      <img src="images/Tree1.JPG" alt="Beschrijving" width="300" style="display:block; margin-left:auto; margin-right:auto;"/>
  2. A fastq containing multiple subdirectories, each named by a barcode and holding FASTQ files (either in .fastq.gz or .fastq format):
      <img src="images/Tree2.JPG" alt="Beschrijving" width="300" style="display:block; margin-left:auto; margin-right:auto;"/>

## Additional parameters
 * [--barcodes]: (default: none) Comma separated list of barcode numbers that the user wants to analyse if barcodes are present. All barcodes are automatically analysed if barcodes are present but no --barcodes option is provided. Numbers should include the leading 0s. E.g. 03,08,11
 * Parameters related to Quality Control (QC):
    - [--qc]: (default: true) If provided, will perform QC analysis (NanoComp and NanoPlot)
    - [--t_qc]: (default: 4) Number of threads used for QC
 * Parameters related to trimming:
    - [--trimming]: (default: false) If provided, will perform trimming (Pychopper)
    - [--t_trimming]: (default: 4) Number of threads for trimming.
 * Parameters related to mapping:
   - [--mapping]: (default: true) If provided, will map sort and index reads against human, Candida and bacterial reference genomes
   - [--t_mapping]: ((default: 4), minimap2 uses t+1 during mapping) Number of threads used for mapping
 * Parameters related to Kraken2:
   - [--kraken]: (default: ture) If provided, will perform taxonomic classification of reads using Kraken2
   - [--t_kraken]: (default: 4) Number of threads used for Kraken2 taxonomic classification
 * Other:
   - [--ignore_errors] (default: false) Option to continue running the pipeline even if errors occur 
