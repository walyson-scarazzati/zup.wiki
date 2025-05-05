
Want to use Docker on Windows without Docker Desktop? This step-by-step guide shows you how to set everything up directly on **WSL 2** (Windows Subsystem for Linux), working with **Bash, Zsh, and PowerShell**.

---

## 1️⃣ Enabling WSL 2

If you haven't set up WSL 2 yet, follow these steps:

### In PowerShell (as Administrator):

```powershell
# Install WSL with Ubuntu
wsl --install -d Ubuntu

# Set WSL 2 as the default version
wsl --set-default-version 2
```

Alternatively, install Ubuntu via the **Microsoft Store**.

### Update the WSL Kernel:

👉 [Download the WSL 2 Kernel Package](https://aka.ms/wsl2kernel)

---

## 2️⃣ Installing Docker in Ubuntu/Debian (WSL)

Open the WSL terminal and run:

### Update the system:

```bash
sudo apt update && sudo apt upgrade -y
```

### Install required packages:

```bash
sudo apt install -y ca-certificates curl gnupg lsb-release
```

### Add Docker’s GPG key:

```bash
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo tee /etc/apt/keyrings/docker.asc > /dev/null
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

### Add the Docker repository:

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
  https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

### Install Docker:

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### Add your user to the Docker group:

```bash
sudo usermod -aG docker $USER
newgrp docker
```

### Test the installation:

```bash
docker --version
```

---

## 3️⃣ Starting Docker in WSL

Docker **does not start automatically** in WSL. Start it manually:

```bash
sudo service docker start
```

Check the status:

```bash
sudo service docker status
```

Test with:

```bash
docker run hello-world
```

---

## 4️⃣ Auto-start Docker in WSL

Avoid starting Docker manually every time. Edit your shell's init file:

```bash
nano ~/.bashrc  # or ~/.zshrc
```

Add this line at the end:

```bash
sudo service docker start > /dev/null 2>&1
```

Save, close, and reload:

```bash
source ~/.bashrc  # or source ~/.zshrc
```

---

## 5️⃣ Run Docker from PowerShell

Run Docker commands directly from PowerShell:

```powershell
wsl -d Ubuntu -- docker ps
```

### Create a PowerShell alias:

```powershell
function docker { wsl -d Ubuntu -- docker $args }
```

Now you can run `docker` in PowerShell as if it were a native command. 🎉

---

## ✅ Wrapping Up

Done! Docker is now running on **WSL 2** without Docker Desktop. Lightweight and ideal for development with better performance and control. 💪🐋

---

> 💡 If this guide helped you, share it with the community!
