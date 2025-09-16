1) Set up Docker on Ubuntu (only has to be done once):
```bash
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update

# Install the latest version of Docker
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin    # When asked 'Do you want to continue', type Y and enter

# Verify that the installation is successful by running the hello-world image
sudo docker run hello-world

# Check if Docker is active
sudo systemctl status docker #--> exit this page by entering 'q'.
```
More [Information](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository) about downloading Docker on Ubuntu.
![image](https://github.com/user-attachments/assets/a32c6048-c1f7-43ce-97d7-9a7a7bf40ef3)  