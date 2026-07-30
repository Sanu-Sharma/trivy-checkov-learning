# 🔐 DevSecOps Notes: Docker Image Scanning with Trivy

Simple revision notes for scanning Docker images using **Trivy** on an AWS EC2 instance.

---

## 1 EC2 Setup

```bash
# Connect to EC2 instance
MAKE EC2 INSTANCE ON AWS

# Update system
sudo apt update 
```

> ⚠️ **Tip:** Use at least **20 GB** disk size while creating the EC2 instance (default 8 GB is not enough for Trivy's vulnerability database).

---

## 2 Install Docker

```bash
sudo apt install docker.io 
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker $USER
newgrp docker

# Verify
docker --version
```

---

## 3 Install Trivy

```bash
curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sudo sh -s -- -b /usr/local/bin

# Verify
trivy --version
```

---

## 4 Pull a Docker Image

```bash
docker pull nginx
docker images   # confirm image is present
```

## 5 Fixes Trivy's disk quota error by moving temp storage to main disk.
mkdir -p ~/trivy-tmp

echo 'export TMPDIR=~/trivy-tmp' >> ~/.bashrc

source ~/.bashrc

---

## 6 Run Trivy Scan

### Basic scan (shows everything)
```bash
trivy image nginx
```

### Clean scan (recommended — only serious + fixable issues)
```bash
trivy image --severity HIGH,CRITICAL --ignore-unfixed nginx
```

### Other useful scan options
```bash
# Save report as JSON
trivy image -f json -o report.json nginx:latest

# Scan only OS packages
trivy image --vuln-type os nginx

# Scan only app dependencies/libraries
trivy image --vuln-type library nginx

# Fail the pipeline if CRITICAL vulnerabilities found
trivy image --severity CRITICAL --exit-code 1 nginx
```

---

## 7 How to Read the Output

| Column | Meaning |
|---|---|
| **Library** | Which package has the issue |
| **Vulnerability** | CVE ID (unique bug identifier) |
| **Severity** | CRITICAL > HIGH > MEDIUM > LOW |
| **Status** | `fixed` = patch available, blank = no patch yet |
| **Installed Version** | Current version in the image |
| **Fixed Version** | Version to upgrade to (this fixes the issue) |

---

## 8 How to Fix HIGH/CRITICAL Vulnerabilities

**Concept:** Fixing = Updating the outdated package to its patched version.

### Method 1: Upgrade all OS packages
```dockerfile
FROM nginx
RUN apt-get update && apt-get upgrade -y && rm -rf /var/lib/apt/lists/*
```

### Method 2: Upgrade specific package only
```dockerfile
FROM nginx
RUN apt-get update && apt-get install -y --only-upgrade libexpat1 libtiff6
```

### Method 3: Use a lighter/updated base image
```dockerfile
FROM nginx:alpine   # smaller image = fewer vulnerabilities
```

### Rebuild and re-scan
```bash
docker build -t nginx:fixed .
trivy image --severity HIGH,CRITICAL --ignore-unfixed nginx:fixed
```

✅ If count drops (ideally to 0), the vulnerabilities are fixed.

---

## 9 Common Errors & Fixes

| Error | Fix |
|---|---|
| `apt-key: command not found` | Use the official install script instead (apt-key is deprecated) |
| `Permission denied` during install | Run install script with `sudo` |
| `disk quota exceeded` while downloading DB | `/tmp` might be a small tmpfs. Set: `export TMPDIR=~/trivy-tmp` (create the folder first) |
| Disk full overall | Resize EC2 volume in AWS Console → then run `growpart` + `resize2fs` |

### Resize disk after increasing EBS volume in AWS Console
```bash
lsblk                              # check disk name (e.g. nvme0n1)
sudo growpart /dev/nvme0n1 1
sudo resize2fs /dev/nvme0n1p1
df -h                               # confirm new size
```

---

## 🎯 Quick Daily Workflow

```bash
1. trivy image --severity HIGH,CRITICAL --ignore-unfixed <image>:<tag>
2. Check "Fixed Version" column
3. Update Dockerfile with upgrade command
4. docker build -t <image>:fixed .
5. Re-scan to confirm fix
```

---

*Learning DevSecOps step by step — Checkov (IaC scanning) ✅ → Trivy (Image scanning) ✅*
