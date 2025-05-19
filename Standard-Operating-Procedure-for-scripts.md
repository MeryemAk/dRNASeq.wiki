#### 1. start up computer in the lab an log in.  
#### 2. Open Command Prompt, type ubuntu and press enter. A welcome message will appear and the ubuntu account is activated, showing the LBR account as follows: been850@LBR 
#### 3. Move to the home directory with:
```bash
cd
pwd  # Show the current location (=home directory)
```  
![image](https://github.com/user-attachments/assets/57f6aceb-abf1-4780-9721-10e5d6a2e66f)
#### 4. Download the [Kraken database](https://github.com/MeryemAk/dRNASeq/wiki/Kraken-database) first.  
#### 5. Install the [Conda environment](https://github.com/MeryemAk/dRNASeq/wiki/Installation-Conda).  
#### 6. Navigate into the dRNASeq folder with:
```bash
cd           # Navigate to the home directory first
cd dRNASeq   # Navigate to the dRNASeq directory
```  
#### 7. Activate the Conda environment by typing:
```bash
conda activate dRNAseq
```
When activated, (dRNAseq) should appear before the account name.  
![image](https://github.com/user-attachments/assets/4beac9f5-736f-40ce-ae73-27840ce1df06)  
#### 8. Remove the test data from the 1.data folder and move the actual data within this folder:
```bash
rm -rf 1.data/                    # Remove test data
mv /path/to/data /dRNASeq/1.data/ # Move actual data to 1.data folder
```  
> Note: this SOP continues with the test-data.

#### 9. Navigate to the scripts folder and run the merge script:
```bash
cd scripts
./2.merge.sh
```  
![image](https://github.com/user-attachments/assets/bbb35b3a-503c-4d63-9a0e-506991175ac5)  
> **Error**
>```bash
>config.conf: line 7: $'\r': command not found
>```
>Solve by converting to Unix format with:
>```bash
>sudo apt install dos2unix  # If it isn't installed yet, first install it
>dos2unix config.conf
>```
A new folder called `merged/` will be created under `1.data/`. These contain the merged fastq files for every barcode.

#### 10. Run QC with NanoPack
```bash
./3.qc.sh
```  
> **Error**
> ```bash
> ./3.qc.sh: line 29: NanoPlot: command not found
> pip install Nanopack   # Download Nanopack again
> ```

A new folder `2.qc` is created, which holds both the NanoPlot reports per sample as well as the NanoComp report. The NanoPlot report is named `[samplename]_NanoPlot-report.html` and the NanoComp report is named `NanoComp-report.html`