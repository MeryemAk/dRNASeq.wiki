## Download Reference genomes and annotation files for all species
Contents:
- [Download for Homo sapiens](https://github.com/MeryemAk/dRNASeq/wiki/Reference-genomes#download-reference-genome-and-annotation-file-for-Homo-sapiens)
- [Download for Candida albicans](#download-reference-genome-and-annotation-file-for-Candida-albicans)
- [Download for bacteria](https://github.com/MeryemAk/dRNASeq/wiki/Reference-genomes#download-reference-genome-and-annotation-file-for-any-bacteria)

### Download reference genome and annotation file for Homo sapiens

### Download reference genome and annotation file for Candida albicans 

### Download reference genome and annotation file for any bacteria 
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
- `bacteria_index.mmi`: reference genomes for the selected bacteria, necessary for mapping with Minimap2. These have been indexed with Minimap2
- `bacteria_seq.fna`: reference genomes for the selected bacteria in fasta format (not used)
- `fna_files/`: directory containing all fna files for the selected bacteria.
- `gff_files/`: directory containing all GFF files for the selected bacteria.
![image](https://github.com/user-attachments/assets/96921c4a-0795-4926-ae50-9ac9c10a55e9)  
> Note:  
> To view any file, type: `cat <filename>`  
> To view the contents of any directory, type: `ls <directory name>`  



