# Silva database  
The [silva ARB files](https://www.arb-silva.de/download/arb-files/) are curated rRNA sequence datasets formatted for use with the ARB software, mainly for phylogenetic and taxonomic analysis.

Main datasets:
* SSU Ref NR 99: Non-redundant 16S/18S rRNA sequences (99% identity filtered).  
* SSU Ref: High-quality full-length SSU sequences.  
* LSU Ref NR 99: Non-redundant 23S/28S rRNA sequences.  
* LSU Ref: Full-length LSU sequences.  

> Note:   
> Sufficient RAM is needed. 
> FASTA versions are also available.  

The SSU Ref NR 99 and LSU Ref NR 99 datasets will be used to filter rRNA sequences from the FASTQ files through mapping with minimap2.

### Download through Linux terminal:
#### Step 1: Navigate to the `reference_genomes/` folder and download the zipped fasta files.
```bash
cd $HOME/dRNASeq/reference_genomes/
wget https://www.arb-silva.de/fileadmin/silva_databases/release_138_2/Exports/SILVA_138.2_LSURef_NR99_tax_silva.fasta.gz  
wget https://www.arb-silva.de/fileadmin/silva_databases/release_138_2/Exports/SILVA_138.2_SSURef_NR99_tax_silva.fasta.gz           
```
<img src="https://github.com/user-attachments/assets/164a72aa-bb20-43d2-9fc4-c9fe37c46db4" width="500">

#### Step 2: Unzip the fasta.gz files
```bash
gunzip SILVA_138.2_*
```

#### Step 3: Concatenate both files into one big file and call it `rRNA_database.fasta`
```bash
cat SILVA_138.2_* > rRNA_database.fasta
```

#### Step 4: Activate the Conda environment (if not active already), and index the `rRNA_database.fasta` file with minimap2.
```
conda activate dRNAseq
minimap2 -x map-ont -d rRNA_database.mmi rRNA_database.fasta
```
<img src="https://github.com/user-attachments/assets/f8505679-c6d8-4206-85cc-2ad44473af23" width="500">

***

### Download through the silva website:  
#### Step 1: Go to the silva website and click on `File archive`.  
<img src="https://github.com/user-attachments/assets/a66d6153-46b7-4e11-8878-5b9c92e920aa" width="500">

#### Step 2: Scroll down to find the latest release (at the time of writing: 138.2) and click on it.
<img src="https://github.com/user-attachments/assets/9e5aabdf-ebf8-44a3-92bf-9c1577716609" width="500">

#### Step 3: Click on `Exports`.
<img src="https://github.com/user-attachments/assets/40970c84-fce7-4626-bb3e-3ca8366f2fb6" width="500">

#### Step 4: Find the `fasta.gz` files for SSU and LSU Ref NR 99 and download them by clicking on the link.
<img src="https://github.com/user-attachments/assets/9282678b-df66-42a3-9e94-f32f46c1f585" width="500">

#### Step 5: In the Linux terminal, navigate to the downloads directory. List the contents of the directory, both the SSU and LSU fasta.gz files should be present here.
```bash
cd Downloads/
ls
```
<img src="https://github.com/user-attachments/assets/88572f2a-a4b5-4f0a-9cac-8515bd4506d0" width="500">  

#### Step 6: Unzip both files with:
```bash
gunzip SILVA_138.2_*
```
Now the same files appear but with only a `.fasta` extension.  
<img src="https://github.com/user-attachments/assets/e432fe83-a2ed-4bf9-a538-4d58e8019ec0" width="500">

#### Step 7: Concatenate both files into one big file and call it `rRNA_database.fasta`
```bash
cat SILVA_138.2_* > rRNA_database.fasta
```

#### Step 8: Activate the Conda environment (if not active already), and index the `rRNA_database.fasta` file with minimap2.
```
conda activate dRNAseq
minimap2 -x map-ont -d rRNA_database.mmi rRNA_database.fasta
```
<img src="https://github.com/user-attachments/assets/f8505679-c6d8-4206-85cc-2ad44473af23" width="500">

#### Step 9: Move the indexed file to the `reference_genomes/` directory within the dRNASeq folder.
```
mv rRNA_database.mmi $HOME/dRNASeq/reference_genomes/
```
<img src="https://github.com/user-attachments/assets/c0ea1bc4-8e6c-4731-8512-60ebb305dfe0" width="500">




