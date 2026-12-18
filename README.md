# Sonatype Nexus + Jenkins Integration

![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Sonatype Nexus](https://img.shields.io/badge/Sonatype_Nexus_3-1B1F23?style=for-the-badge&logo=sonatype&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu_24_LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white)

Automated CI/CD artifact packaging and publishing pipeline using **Jenkins**, **Dockerized Sonatype Nexus 3**, `curl` with Jenkins Credentials, and **GitHub Webhooks** to archive and upload versioned `.tar.gz` builds to a raw hosted repository.

> 📖 **Full Walkthrough:** See [GUIDE.md](GUIDE.md) for complete Docker/Nexus setup, Jenkins credential binding, pipeline code, and step-by-step verification screenshots.

---

## Architecture

```mermaid
flowchart TD
    A["GitHub Repository<br/>App Files (index.html + version.txt)"] --> B["Jenkins Controller (VM 1)<br/>Checkout, Package (.tar.gz) & Upload"]
    B -->|"HTTP :8081 (curl + Credentials)"| C["Sonatype Nexus Server (VM 2)<br/>Central Artifact Repository (raw hosted repo)"]
```

## Lab Overview

| Role | VM | Stack | Ports |
| :--- | :--- | :--- | :--- |
| **Jenkins Controller** | **VM 1** | Jenkins + Java 21 + Git + `curl` | `22` (SSH), `8080` (Jenkins UI) |
| **Sonatype Nexus Server** | **VM 2** | Docker + Sonatype Nexus 3 | `22` (SSH), `8081` (Nexus UI & Repo API) |

## Repository Structure

```text
├── README.md        # Project overview & architecture
├── GUIDE.md         # Complete step-by-step setup & verification guide
├── index.html       # Sample web application file
├── version.txt      # Build version metadata
└── img/             # Verification screenshots
```

## Result Preview

| Jenkins Webhook Pipeline Run | Artifact Uploaded in Nexus |
| :---: | :---: |
| ![Jenkins webhook pipeline success](img/07-jenkins-pipeline-webhook-success.png) | ![Nexus artifact uploaded](img/08-nexus-artifact-uploaded.png) |

👉 **[Read the Full Step-by-Step Guide →](GUIDE.md)**
