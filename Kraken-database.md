# Downloading the Vaginal Microbiome Genome Collection database

The **Vaginal Microbiome Genome Collection (VMGC)** is a comprehensive reference genome resource focused on the human vaginal microbiome. This collection contains over 33,000 genomes from various microbial groups, including prokaryotes, fungi, and viruses. For this guide, we will specifically cover downloading the **prokaryotic database**, which consists of 786 genomes.  

## Source Repositories
- **GitHub Repository**: [VMGC](https://github.com/RChGO/VMGC)  
- **Dataset Download**: [Zenodo Record](https://zenodo.org/records/10457006)  

## Get started  
### 1. Clone the GitHub repository 
Clone the GitHub repository and move into the dRNASeq directory. In the dRNASeq directory, create a new directory called `7.kraken` and move into the folder.  
```bash
git clone https://github.com/MeryemAk/dRNASeq
cd dRNASeq
mkdir 7.kraken
cd 7.kraken
```  
![image](https://github.com/user-attachments/assets/1768eb4d-2f2b-4f1c-bbc3-ed1f09fbf46e)  
### 2. Download the Kraken database
Download the VMGC Kraken dataset inside the newly created `7.kraken` folder. This takes ±8 minutes to download.
```bash
wget --content-disposition https://zenodo.org/records/10457006/files/VMGC_prokaryote_SGB_KrakenDB.tar.gz?download=1
```  
![image](https://github.com/user-attachments/assets/2e5491d0-0f95-46b1-bec0-b8b1bbae82ef)  
> Note: if the link doesn't work, navigate to [Zenodo](https://zenodo.org/records/10457006) and choose `VMGC_prokaryote_SGB_KrakenDB.tar.gz`
### 3. Extract the database
After downloading, extract the database. This should only take a few minutes.
```bash
tar -xvf VMGC_prokaryote_SGB_KrakenDB.tar.gz
```  
![image](https://github.com/user-attachments/assets/afc3a93d-9d7e-477a-85de-204ae4e9fbe1)  
### 4. Structure of the database  
The database includes the following files:
```bash
VMGC_prokaryote_SGB_KrakenDB/
      ├── database150mers.kmer_distrib
      ├── database150mers.kraken
      ├── database.kraken
      ├── hash.k2d
      ├── library
      │   └── added
      │       ├── nFPH00iyWZ.fna
      │       ├── nFPH00iyWZ.fna.masked
      │       ├── prelim_map.txt
      │       └── prelim_map_ZLPtIxoxoZ.txt
      ├── opts.k2d
      ├── seqid2taxid.map
      ├── taxo.k2d
      └── taxonomy
          ├── db.accession2taxid
          ├── names.dmp
          ├── nodes.dmp
          └── prelim_map.txt
```  
Additional Notes
- Make sure you have sufficient storage space before downloading (±2GB).  
- Ensure a stable internet connection to prevent incomplete downloads.  
- For more details on the database, refer to the [official VMGC Nature article](https://www.nature.com/articles/s41564-024-01751-5).