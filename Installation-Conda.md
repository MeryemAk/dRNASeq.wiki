This guide provides instructions for setting up the necessary environment and tools for your project on a Linux system. It covers both automated and manual installation methods.

## Table of Contents  
1.  [Automated Installation](#1-automated-installation)
2.  [Manual Installation](#2-manual-installation) - Only necessary if automated installation fails
    * [Miniconda Installation](#21-miniconda-installation)
    * [Conda Environment Setup](#22-conda-environment-setup)
3.  [Conda Environment Creation (Detailed)](#3-conda-environment-creation-detailed) -  Detailed explanation of how Conda environment is created (not necessary for installtation)

## 1. Automated Installation

The `1.linuxsetup.sh` script automates the installation of Miniconda and the setup of the Conda environment.  
1. Before running the script, it's recommended to update your system:
```bash
sudo dnf update
```  
2. Navigate to the scripts directory in your terminal.
```bash
cd $HOME/dRNASeq/scripts
```  
3. Make sure all scripts are executable within this directory, by typing:
```bash
chmod +x *
```  
![image](https://github.com/user-attachments/assets/23c2cd1a-42cb-4617-a14e-c540ca7405b6)  
4. Execute the script:
```bash
./1.linuxsetup.sh
```
![image](https://github.com/user-attachments/assets/4fb5f16f-5227-40f8-953d-e515419ad526) 
>**Error**
>```bash
> error: command 'gcc' failed: No such file or directory
>```
> 1. Install GCC and Build Dependencies:
> ```bash
> sudo apt install build-essential gcc
>```
> 2. Activate Conda env and download mappy
>```bash
>conda activate dRNAseq
>pip install mappy
>```

**Restart your terminal session to apply the changes!!**

5. Initialize Conda and deactivate the base environment. Check whether Conda was installed.
```bash
source ~/miniconda3/bin/activate   # Initialize Conda
conda deactivate                   # Deactivate base environment
conda --version                    # Check if Conda was installed properly
```
![image](https://github.com/user-attachments/assets/403230fd-84cd-4180-92db-a89bd1b246e2)  
> How to use the environment:
>```bash
>conda activate dRNAseq    # Activate the environment
>conda deactivate          # Deactivate the environment
>```  

6. The counting tool bambu is not available through Conda and has to be installed with Docker instead. Execute the **first step** of the [Docker Wiki page](https://github.com/MeryemAk/dRNASeq/wiki/Installation-Docker) to make sure Docker is available on your local machine, afterwards execute the following command:
```bash
sudo docker pull mathiasverbeke/bambu_runner:latest
```  
![image](https://github.com/user-attachments/assets/3c4a0e47-3d34-42f6-a7f1-ef9b31ae0183)   
## 2. Manual Installation

This section details the manual steps to install Miniconda and set up the Conda environment.

### 2.1 Miniconda Installation  
1.  Create a directory for Miniconda:
```bash
mkdir -p ~/miniconda3
```  
2.  Download the Miniconda installer:
```bash
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda3/miniconda.sh
```  
3.  Run the installer:
```bash
bash ~/miniconda3/miniconda.sh -b -u -p ~/miniconda3
```  
4.  Remove the installer script:
```bash
rm ~/miniconda3/miniconda.sh
```  
5.  Refresh the terminal:
```bash
source ~/miniconda3/bin/activate
```  
6.  Initialize Conda:
```bash
conda init --all
```  
* **Verify Installation:** To check if Miniconda is installed, run:
```bash
conda list
```  
If Miniconda is not installed, you'll see the message `bash: conda: command not found`.  
* [More Information](https://www.anaconda.com/docs/getting-started/miniconda/install#linux)

### 2.2 Conda Environment Setup  
1.  Clone the repository:
```bash
git clone https://github.com/MeryemAk/dRNASeq
cd dRNASeq
```  
2.  Check for the environment file:
```bash
ls
```  
3.  Create the Conda environment:
```bash
conda env create -f environment.yml
```  
4.  Activate the environment:
```bash
conda activate dRNAseq
```  

## 3. Conda Environment Creation (Detailed)
This part provides a detailed breakdown of creating the Conda environment and installing the necessary tools.

1. Create and activate the environment:  
```bash
conda create -n dRNAseq
conda activate dRNAseq
conda config --show channels   # Verify channels: bioconda, conda-forge, defaults
```  
2. Install tools:
```bash
pip install nanopack
pip install mmseqs
conda install -c nanoporetech -c conda-forge -c bioconda "nanoporetech::pychopper"
conda install bioconda::minimap2
conda install bioconda::samtools
conda install -c bioconda kraken2
```  
3. Export the Conda environment and remove the prefix.
```bash
conda env export > environment.yml
conda env export | grep -v "^prefix: " > environment.yml
```
This comprehensive guide should help users set up your project effectively!