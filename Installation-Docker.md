1) Set up Docker on Linux:
```bash
# Install Docker
sudo dnf install docker

# Start & enable Docker
sudo systemctl start docker
sudo systemctl enable docker

# Verify if docker is running correctly
sudo systemctl status docker      # --> active (running)
```
<img src="https://github.com/MeryemAk/dRNASeq/blob/master/images/docker_status.png" alt="docker status" width="500" style="display:block; margin-left:auto; margin-right:auto;"/>

2) Clone the Github repository.

3) Build the Docker images for nanocomp and nanopack.
```bash
# Build Docker image for nanocomp
# Move into the nanocomp folder
cd dRNASeq/nanocomp
# Execute the following command to build the Docker image
docker build -t nanocomp:v1 .       # Takes approximately 30 minutes

# Build Docker image for nanopack
# Move into the nanopack folder
cd dRNASeq/nanopack
# Execute the following command to build the Docker image
docker build -t nanopack:v1 .       # Takes approximately 45 minutes
```

4) The data to be analyzed must also be placed in the dRNASeq folder. For details on the required input folder structure, refer to the mandatory parameters under [Usage Nextflow](https://github.com/MeryemAk/dRNASeq/wiki/Usage-Nextflow).

5) Before running the workflow for the first time, pull the Nextflow Docker image from Docker Hub. If you have already downloaded the image, you can skip this step and proceed to step 4.
```bash
docker pull nextflow/nextflow:21.04.3
```
6) Start the nextflow container. Don't forget to replace "nameoffolder" with your own folder name.
```bash
docker run -it --workdir $PWD -v /var/run/docker.sock:/var/run/docker.sock -v $HOME/"nameoffolder":$HOME/"nameoffolder" nextflow/nextflow:21.04.3 /bin/bash 
```
7) You are now inside the Nextflow container, and the workflow is ready to be executed. Each tool runs in its own separate container, which will be automatically pulled if it is not already available locally when the corresponding process in Nextflow starts.