## Start Jenkins on Windows 11 with Docker Desktop

This repository includes `compose.yaml` and `jenkins/Dockerfile` for a learning setup using Jenkins plus a separate Docker-in-Docker engine.

1. Start Docker Desktop and ensure it is using Linux containers.
2. Open PowerShell in the project root (the folder containing `compose.yaml`).
3. Start the services:
   ```powershell
   docker compose up -d --build
   ```
4. Wait for Jenkins to initialize, then open http://localhost:8080.
5. Get the initial password:
   ```powershell
   docker compose exec jenkins bash -c "cat /var/jenkins_home/secrets/initialAdminPassword"
   ```
6. Unlock Jenkins, choose **Install suggested plugins**, and create your administrator account.
7. The Jenkins image includes the Docker CLI. The Docker daemon is provided by the separate privileged `docker:dind` service. Keep this learning environment local; do not expose its Docker daemon or Jenkins dashboard publicly.

To stop the services without deleting Jenkins data:
```powershell
docker compose down
```
The named volumes preserve Jenkins data. To remove all Jenkins data as well (destructive):
```powershell
docker compose down -v
```

# Task 2 – Simple Jenkins Pipeline for CI/CD

## Objective
Build, test, and deploy a small web application automatically using Jenkins and Docker.

## Project structure
```text
.
├── app.py
├── tests/
│   └── test_app.py
├── requirements.txt
├── Dockerfile
├── Jenkinsfile
└── README.md
```

## Tools
- Git and GitHub
- Jenkins (with Pipeline and GitHub integration)
- Docker
- Python 3.12 (inside the Docker image)

## Run locally with Docker
```bash
docker build -t simple-web-app:latest .
docker run --rm -p 5000:5000 simple-web-app:latest
```
Open http://localhost:5000 and http://localhost:5000/health.

## Pipeline stages
1. **Checkout** – retrieves the repository source code.
2. **Build** – builds the Docker image.
3. **Test** – runs pytest inside a temporary container.
4. **Deploy** – replaces the old application container and starts the new one on port 5000.

## Jenkins setup
1. Install Jenkins and Docker on the Jenkins agent machine. The Jenkins agent must be able to run Docker commands.
2. Install the Jenkins **Pipeline** and **GitHub** plugins.
3. Push this project to a GitHub repository.
4. In Jenkins, choose **New Item → Pipeline**.
5. Under **Pipeline**, choose **Pipeline script from SCM**, select **Git**, enter the repository URL, and set the branch to `*/main` (or your actual default branch). Set **Script Path** to `Jenkinsfile`.
6. Save and select **Build Now** for the first run.
7. For automatic GitHub triggers, configure a webhook in GitHub:
   - Repository → Settings → Webhooks → Add webhook.
   - Payload URL: `http://YOUR_JENKINS_PUBLIC_URL/github-webhook/`
   - Content type: `application/json`
   - Select **Just the push event**.
   - Save. Jenkins must be reachable by GitHub; avoid exposing an unsecured Jenkins instance publicly.
8. In the Jenkins job configuration, enable **GitHub hook trigger for GITScm polling** if available.

## Verify deployment
On the Docker host, run:
```bash
docker ps
curl http://localhost:5000
curl http://localhost:5000/health
```
Expected health response:
```json
{"status":"healthy"}
```

## Important notes
- The Jenkins agent must have Docker installed and permission to execute Docker commands.
- Host port 5000 must be free.
- This is a learning/demo deployment, not a production setup.
- If Jenkins runs inside a container, Docker access must be configured deliberately; installing only the Docker CLI is insufficient.

## Submission checklist
- [ ] Create a separate GitHub repository for Task 2.
- [ ] Upload all project files, including `Jenkinsfile` and this README.
- [ ] Run the pipeline successfully.
- [ ] Capture screenshots of Jenkins stages/console output and the running application.
- [ ] Add screenshots to a `screenshots/` folder in the repository.
- [ ] Submit the GitHub repository URL using the internship submission link.


Automatic Jenkins polling test.