# Sonatype Nexus + Jenkins Integration

![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Sonatype Nexus](https://img.shields.io/badge/Sonatype_Nexus_3-1B1F23?style=for-the-badge&logo=sonatype&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu_24_LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white)

An end-to-end **CI/CD Artifact Management** project demonstrating how **Jenkins** automates build packaging and versioned artifact publishing to a **Dockerized Sonatype Nexus 3** repository. Whenever code or `version.txt` is updated on GitHub, a webhook triggers Jenkins to package the application as a `.tar.gz` archive and upload it securely to Nexus over HTTP using Jenkins Credentials.

> 📖 **Full Step-by-Step Walkthrough:** Looking for complete Docker/Nexus setup commands, raw repository configuration, Jenkins UI screenshots, and webhook setup? See **[GUIDE.md](GUIDE.md)**.

---

## Architecture

```mermaid
flowchart TD
    A["GitHub Repository<br/>App Files (index.html + version.txt)"] --> B["Jenkins Controller (VM 1)<br/>Checkout, Package (.tar.gz) & Upload"]
    B -->|"HTTP :8081 (curl + Credentials)"| C["Sonatype Nexus Server (VM 2)<br/>Central Artifact Repository (raw hosted repo)"]
```

---

## Lab Infrastructure & Networking

| Role | Node | Software Installed | Security Group Ports |
| :--- | :--- | :--- | :--- |
| **Jenkins Controller** | **VM 1** | Jenkins + Java 21 + Git + `curl` | `22` (SSH), `8080` (Jenkins UI & GitHub Webhook) |
| **Sonatype Nexus Server** | **VM 2** | Docker + `sonatype/nexus3` *(min 4 GB RAM / `t3.medium`)* | `22` (SSH), `8081` (Nexus UI & Repo API) |

---

## Pipeline Workflow (`Nexus-CICD`)

The Jenkins Declarative Pipeline automates build versioning and artifact publishing in three stages:

1. **Git Checkout** — Pulls `index.html` and `version.txt` from `main`.
2. **Package Artifact** — Reads the semantic version from `version.txt` and creates a uniquely versioned archive combining the app version and Jenkins build number:
   ```text
   app-${APP_VERSION}-build${BUILD_NUMBER}.tar.gz
   ```
3. **Upload to Sonatype Nexus** — Uses Jenkins `withCredentials` (`usernamePassword` binding for `nexus-creds`) and `curl -f -u` to upload the `.tar.gz` archive into the Nexus raw hosted repository (`jenkins-artifacts`):
   ```text
   http://<VM2_PRIVATE_IP>:8081/repository/jenkins-artifacts/demo-app/<APP_VERSION>/<ARTIFACT>
   ```

---

## Key DevOps Concepts Demonstrated

- **Containerized Artifact Registry:** Running Sonatype Nexus 3 in Docker (`sonatype/nexus3`) backed by a persistent Docker volume (`nexus-data`) so repositories and artifacts survive container restarts.
- **Raw Hosted Repository Management:** Configuring a dedicated `raw (hosted)` repository (`jenkins-artifacts`) for generic tarballs and build outputs.
- **Secure Credential Injection:** Using Jenkins Credentials (`nexus-creds`) with `withCredentials` so Nexus passwords are masked in console logs and never hardcoded in pipeline scripts.
- **Traceable Build Versioning:** Combining `version.txt` with Jenkins `${BUILD_NUMBER}` to produce immutable, traceable release artifacts.
- **Event-Driven CI/CD:** Automatically triggering packaging and Nexus upload on every `git push` via GitHub Webhooks.

---

## Quick Start (High-Level)

1. Provision 2 Ubuntu 24 LTS EC2 instances (`t3.medium` recommended for Nexus) and open ports `8080` (Jenkins) and `8081` (Nexus).
2. Install Docker on **VM 2**, create the `nexus-data` volume, start `sonatype/nexus3` on port `8081`, and create a `raw (hosted)` repository named `jenkins-artifacts`.
3. Add Nexus credentials (`nexus-creds`) in **Jenkins → Manage Credentials**.
4. Create the `Nexus-CICD` Pipeline job, configure the GitHub Webhook, and push a change to `version.txt` or `index.html` to publish a new build artifact.

> 👉 Follow **[GUIDE.md](GUIDE.md)** for the exact commands, Groovy pipeline script, and 14 verification screenshots.

---

## Repository Structure

```text
├── README.md        # Project overview, architecture & pipeline summary
├── GUIDE.md         # Complete step-by-step lab guide with all screenshots
├── index.html       # Sample web application file packaged into the artifact
├── version.txt      # Application version metadata used for artifact naming
└── img/             # Step-by-step verification screenshots
```

---

## Result Preview

| Jenkins Webhook Pipeline Run | Artifact Uploaded in Nexus |
| :---: | :---: |
| ![Jenkins webhook pipeline success](img/07-jenkins-pipeline-webhook-success.png) | ![Nexus artifact uploaded](img/08-nexus-artifact-uploaded.png) |

---

## Author

**Yashashav Goyal** — [@YashashavGoyal](https://github.com/YashashavGoyal)
