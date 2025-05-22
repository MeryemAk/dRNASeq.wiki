# Download Reference genomes and annotation files for all species
Contents:
- [Download for Homo sapiens](https://github.com/MeryemAk/dRNASeq/wiki/Reference-genomes#download-reference-genome-and-annotation-file-for-Homo-sapiens)
- [Download for Candida albicans](#download-reference-genome-and-annotation-file-for-Candida-albicans)
- [Download for bacteria](https://github.com/MeryemAk/dRNASeq/wiki/Reference-genomes#download-reference-genome-and-annotation-file-for-any-bacteria)

## Download reference genome and annotation file for Homo sapiens  
1. Go to [NCBI](https://www.ncbi.nlm.nih.gov/datasets/genome/). Type `Homo sapiens` in the search bar and hit the `search` button. 
<img src="https://github.com/user-attachments/assets/084382f3-c2fc-4bfe-afe4-21f4754ff35c" width="500">

2. The official reference genome is shown with a verified sign next to it, click on the assembly name.
<img src="https://github.com/user-attachments/assets/884f03df-9e40-42a9-89c9-678546a02fcc" width="500">

3. On the next page click on the `Download` button. A new window will open, here select both the FASTA & GTF file. Click on the `Download` button.
<img src="https://github.com/user-attachments/assets/ffb1cd7f-702c-4286-9145-380b2f6a22da" width="500">

4. A zip file will be downloaded in the `Downloads/` directory of the local machine. Extract the zip file and hit enter on the following window that opens.
<img src="https://github.com/user-attachments/assets/40af714f-1c06-44e2-8959-af3ef59404d1" width="500">

5. Double click on the extracted file and follow the path below. This end directory should contain two files: `genomic.gtf` and `GCF_000001405.40_GRCh38.p14_genomic.fna`. 
```bash
ncbi_dataset > ncbi_dataset > data > GCF_000001405.40/
```

6. Change the names of these two files:
- `genomic.gtf`--> `human_annotation.gtf`
- `GCF_000001405.40_GRCh38.p14_genomic.fna` --> `human_ref.fna`  
![other](https://github.com/user-attachments/assets/7c4c049e-19b9-405c-a7df-0d39c456b715)

5. Move the extracted files to the `reference_genomes` directory in the dRNASeq pipeline.
<img src="https://github.com/user-attachments/assets/467b6bd4-81c5-41d8-addb-d3b6bc9e7e15" width="500">

>Note:  
> If files like `Zone.Identifier` show up, just delete those with:
> ```bash
> find . -name "*Zone.Identifier" -type f -delete
>```

6. The reference genome needs to be indexed for Minimap2. Indexing is necessary because it significantly speeds up alignment and reduces memory usage. To do this execute the following command:
```bash
# General indexing command
minimap2 -x map-ont -d <output_index_file> <input_reference_genome>
* -d → Creates an index
* <output_index_file> → The .mmi file that stores the indexed genome
* <input_reference_genome> → The .fna file containing the reference sequences

# In this situation
minimap2 -x map-ont -d human_ref.mmi human_ref.fna
```
This command creates `human_ref.mmi`, which is necessary for mapping. 

7. (Optional) To save space, delete the `fna_files/` and `gff_files/` directories as well as the `.fna` files
```bash
rm -rf fna_files/ gff_files/ *.fna
```

## Download reference genome and annotation file for Candida albicans  
Follow the same steps from [Homo sapiens](https://github.com/MeryemAk/dRNASeq/wiki/Reference-genomes#download-reference-genome-and-annotation-file-for-Homo-sapiens) for Candida albicans or any other fungi.

## Download reference genome and annotation file for any bacteria 
1. Go to [NCBI](https://www.ncbi.nlm.nih.gov/datasets/genome/). Type `Staphylococcus aureus` (or any other bacteria name) in the search bar and hit the `search` button.  
<img src="https://github.com/user-attachments/assets/55f6e660-b7ce-4052-9b0d-a12e0f39e18d" width="500">  

2. The official reference genome is shown with a verified sign next to it. Copy it's RefSeq number (red square).
<img src="https://github.com/user-attachments/assets/121c317e-faae-4feb-89dc-88df3e7f5fc0" width="500">

3. Navigate to the `reference_genomes/` directory in the terminal and check whether the script `create_bacteria_index.sh` is located there.
```bash
cd $HOME/dRNASeq/reference_genomes/   # Navigate to reference_genomes/ directory
ls                                    # Check contents of this directory
```
![image](https://github.com/user-attachments/assets/beb86ed6-2025-4888-8744-0cdc5103c49f)

4. Open the script in an editor. Here we will be using `nano`, if this doesn't work edit the file in notepad on your Windows Operating System. In the terminal type the command and the nano text editor will open.
```bash
nano -l create_bacteria_index.sh
````
Move down to line 17 and press enter. Add the copied RefSeq number underneath the previous bacteria, following the same format used in other examples within the script.  
<img src="https://github.com/user-attachments/assets/31a37cb9-bc44-4312-a057-5ea15ffc21d4" width="500">

5. Repeat steps 1-4 for any bacteria you want to add. 

6. Save the file with `Ctrl + S` and exit the nano editor with `Ctrl + X`.

7. Download the NCBI genome download tool in the terminal with:
```bash
pip install ncbi-genome-download
```  
<img src="https://github.com/user-attachments/assets/6052f708-4212-499d-b753-9c1bbecd8db2" width="500">


8. Run the script to download all reference genomes and annotation files.
```bash
chmod +X *                    # Make the script executable
./create_bacteria_index.sh    # Run the script
```
<img src="https://github.com/user-attachments/assets/7f027a87-3e73-489c-9a3d-af6afa839b50" width="500">

9. Several files are created after the script is done executing.
- `bacteria_annotation.gff`: annotation files for the selected bacteria, necessary for counting with bambu
- `bacteria_index.mmi`: clustered reference genomes for the selected bacteria, necessary for mapping with Minimap2. These have been indexed with Minimap2
- `bacteria_seq.fna`: reference genomes for the selected bacteria in fasta format (not used for downstream analysis)
- `bacteria_seq_mmseqs_all_seqs.fasta`: contains all sequences from clusterin process, including duplicates (not used for downstream analysis)
- `bacteria_seq_mmseqs_cluster.tsv`: provides information on cluster relationships, showing which sequences belong to which cluster
- `bacteria_seq_mmseqs_rep_seq.fasta`: contains representative sequences from each cluster, this file was used to create `bacteria_index.mmi`
- `fna_files/`: directory containing all fna files for the selected bacteria.
- `gff_files/`: directory containing all GFF files for the selected bacteria.

![image](https://github.com/user-attachments/assets/91737028-ee21-4462-a3c6-856d0b001740)

> Note:  
> To view any file, type: `cat <filename>`  
> To view the contents of any directory, type: `ls <directory name>`  



