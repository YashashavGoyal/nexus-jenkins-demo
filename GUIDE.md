# Sonatype Nexus + Jenkins Integration — Step-by-Step Guide

> ← [Back to Repository Overview](README.md)

![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Sonatype Nexus](https://img.shields.io/badge/Sonatype_Nexus_3-1B1F23?style=for-the-badge&logo=sonatype&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu_24_LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white)

> End-to-end CI/CD artifact management lab demonstrating automated build packaging (`.tar.gz`) and versioned publishing to a Dockerized **Sonatype Nexus 3** raw hosted repository using **Jenkins**, **curl**, and **GitHub Webhooks**.

### Tech Stack & Highlights
- **CI/CD Orchestration:** Jenkins Declarative Pipeline + GitHub Webhook auto-triggers + Jenkins Credentials binding
- **Artifact Repository:** Dockerized Sonatype Nexus 3 (`sonatype/nexus3`) with persistent Docker volume & raw hosted repo
- **Target Infrastructure:** 2 × Ubuntu 24 LTS VMs on AWS EC2 (Jenkins Controller, Nexus Server)
- **Key Files:** `index.html`, `version.txt`, `img/` (step-by-step verification screenshots)

---

## Integration Architecture

```mermaid
flowchart TD
    A["GitHub Repository<br/>App Files (index.html + version.txt)"] --> B["Jenkins Controller (VM 1)<br/>Checkout, Package (.tar.gz) & Upload"]
    B -->|"HTTP :8081 (curl + Credentials)"| C["Sonatype Nexus Server (VM 2)<br/>Central Artifact Repository (raw hosted repo)"]
```

---

## Lab Setup (2 Ubuntu 24 LTS VMs on AWS)

| Role | VM | What's Installed | Security Group Ports |
| :--- | :--- | :--- | :--- |
| **Jenkins Controller** | **VM 1** | Jenkins + Java 21 + Git + `curl` | `22` (SSH), `8080` (Jenkins UI) |
| **Sonatype Nexus Server** | **VM 2** | Docker + Sonatype Nexus 3 *(min 4 GB RAM / `t3.medium`)* | `22` (SSH), `8081` (Nexus UI & Repo API) |

---

## Step 1. Prepare the Sonatype Nexus Server (VM 2)

SSH into **VM 2** and install Docker, then run **Sonatype Nexus 3** on port `8081`:

```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
```

![Docker service running on VM 2](img/docker%20service%20running.png)

Create a persistent volume and start the Nexus container:

```bash
sudo docker volume create nexus-data
sudo docker run -d -p 8081:8081 --name nexus --restart unless-stopped -v nexus-data:/nexus-data sonatype/nexus3
```

Wait ~1–2 minutes for Nexus to initialize, then verify the container is running and get the initial `admin` password:

```bash
sudo docker ps
sudo docker exec nexus cat /nexus-data/admin.password
```

![Docker volume and Nexus container created](img/docker-volume-n-container-create.png)

1. Open **Nexus UI** in your browser: `http://<VM2_PUBLIC_IP>:8081`.
2. Click **Sign in** (top right), enter username `admin` and the password from above.

![Sonatype Nexus UI login](img/01-vm2-nexus-ui.png)

3. Complete the setup wizard and set a new `admin` password.

![Sonatype Nexus Dashboard](img/nexus-dashboard.png)

---

## Step 2. Create a `raw (hosted)` Repository in Nexus

1. In **Nexus UI**, click the **Settings (gear icon)** in the top navigation bar.
2. Go to **Repository → Repositories**.
3. Click **Create repository**.
4. Select **`Raw`** as the format, then select **`Hosted`**.

![Select Raw format](img/02a-nexus-raw-repo-select-format.png)

![Select Hosted repository type](img/02b-nexus-raw-repo-select-hosted.png)

Configure:

| Field | Value |
| :--- | :--- |
| Name | `jenkins-artifacts` |
| Deployment policy | `Allow redeploy` *(handy for testing; or `Disable redeploy` for strict versioning)* |

5. Click **Create repository**.

![Nexus raw hosted repository created](img/02-nexus-raw-repo.png)

---

## Step 3. Add Nexus Credentials in Jenkins (VM 1)

1. Open **Jenkins Dashboard** (`http://<VM1_PUBLIC_IP>:8080`).
2. Go to **Manage Jenkins → Credentials → System → Global credentials (unrestricted)**.
3. Click **Add Credentials**.

Configure:

| Field | Value |
| :--- | :--- |
| Kind | `Username with password` |
| ID | `nexus-creds` |
| Username | `admin` *(or a dedicated Nexus deploy user)* |
| Password | Your Nexus password |

![Jenkins Nexus credentials dialog](img/03a-jenkins-nexus-creds-dialog-box.png)

4. Click **Create**.

![Jenkins Nexus credentials created](img/03-jenkins-nexus-creds-created.png)

---

## Step 4. Create a Sample Project & Push to GitHub

On your local machine (or VM 1), create a simple project directory:

```bash
mkdir nexus-jenkins-demo
cd nexus-jenkins-demo
```

### 4.1 Create `index.html`

```html
<!DOCTYPE html>
<html>
  <head><title>Jenkins + Sonatype Nexus</title></head>
  <body style="font-family: sans-serif; text-align: center; margin-top: 60px;">
    <h1>Artifact Built by Jenkins & Stored in Sonatype Nexus!</h1>
  </body>
</html>
```

### 4.2 Create `version.txt`

```text
1.0.0
```

### 4.3 Push to GitHub

```bash
git init
git add .
git commit -m "Initial app files for Jenkins + Nexus"
git branch -M main
git remote add origin https://github.com/<USERNAME>/nexus-jenkins-demo.git
git push -u origin main
```

Replace `<USERNAME>` with your actual GitHub username.

---

## Step 5. Create Jenkins Pipeline & Configure GitHub Webhook

### 5.1 Create the Pipeline Job

1. Open **Jenkins Dashboard**.
2. Click **New Item**.
3. Enter name: `Nexus-CICD`.
4. Select **Pipeline** and click **OK**.
5. Under **Triggers**, check **GitHub hook trigger for GITScm polling**.
6. Under **Pipeline → Definition**, select **Pipeline script**.
7. Paste this pipeline into the **Script** box (replace `<USERNAME>` with your GitHub username and `<VM2_PRIVATE_IP>` with **VM 2**'s private IP):

```groovy
pipeline {
    agent any

    environment {
        NEXUS_URL  = 'http://<VM2_PRIVATE_IP>:8081'
        NEXUS_REPO = 'jenkins-artifacts'
    }

    stages {
        stage('Git Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/<USERNAME>/nexus-jenkins-demo.git'
            }
        }

        stage('Package Artifact') {
            steps {
                sh '''
                    APP_VERSION=$(cat version.txt | tr -d '[:space:]')
                    tar -czvf app-${APP_VERSION}-build${BUILD_NUMBER}.tar.gz index.html version.txt
                    ls -lh app-${APP_VERSION}-build${BUILD_NUMBER}.tar.gz
                '''
            }
        }

        stage('Upload to Sonatype Nexus') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'nexus-creds',
                    usernameVariable: 'NEXUS_USER',
                    passwordVariable: 'NEXUS_PASS'
                )]) {
                    sh '''
                        APP_VERSION=$(cat version.txt | tr -d '[:space:]')
                        ARTIFACT="app-${APP_VERSION}-build${BUILD_NUMBER}.tar.gz"
                        curl -f -u "${NEXUS_USER}:${NEXUS_PASS}" \
                            --upload-file "${ARTIFACT}" \
                            "${NEXUS_URL}/repository/${NEXUS_REPO}/demo-app/${APP_VERSION}/${ARTIFACT}"
                    '''
                }
            }
        }
    }
}
```

8. Click **Save**.

![Jenkins pipeline configuration](img/04-jenkins-pipeline-config.png)

### 5.2 Add Webhook in GitHub

1. Open your `nexus-jenkins-demo` repository on **GitHub**.
2. Go to **Settings → Webhooks → Add webhook**.

Configure:

| Field | Value |
| :--- | :--- |
| Payload URL | `http://<VM1_PUBLIC_IP>:8080/github-webhook/` |
| Content type | `application/json` |
| Secret | *(Leave blank for lab/demo)* |
| Which events would you like to trigger this webhook? | `Just the push event` |
| Active | Checked |

3. Click **Add webhook**.

> **Important:** Make sure **VM 1's Security Group** allows inbound traffic on port `8080` from `0.0.0.0/0` so GitHub can reach `http://<VM1_PUBLIC_IP>:8080/github-webhook/`, and **VM 2's Security Group** allows inbound traffic on port `8081` from **VM 1** (or the VPC CIDR).

![GitHub webhook delivery successful](img/05-github-webhook-ok.png)

---

## Step 6. Run the Pipeline and Verify in Nexus

1. Run **Build Now** once on `Nexus-CICD` so Jenkins executes the pipeline and registers the GitHub repository URL.

![First manual pipeline run](img/06-jenkins-pipeline-first-run.png)

2. Test the webhook by updating `version.txt` (e.g., to `1.0.1`) and running `git push` — Jenkins will automatically trigger the next build.

![Webhook-triggered pipeline run succeeded](img/07-jenkins-pipeline-webhook-success.png)

3. Open **Sonatype Nexus** (`http://<VM2_PUBLIC_IP>:8081`), go to **Browse → `jenkins-artifacts`**, and verify `demo-app/1.0.0/app-1.0.0-build1.tar.gz` (and `1.0.1`) is stored in Nexus.

![Artifact uploaded in Sonatype Nexus](img/08-nexus-artifact-uploaded.png)
