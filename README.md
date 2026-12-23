# tooplates-docker-site
# Tooplate Static Site: Docker + Jenkins CI/CD on AWS

Static website from a Tooplate template, containerised with Nginx and deployed
through a Jenkins pipeline with SonarQube and Trivy scanning.

## Pipeline
GitHub → Jenkins → SonarQube → Trivy → Docker Hub → AWS EC2

## Tech stack
Docker, Nginx, Jenkins, SonarQube, Trivy, AWS EC2

## How to run locally
    docker pull drisyadileep/tooplate:v1
    docker run -d -p 8081:80 drisyadileep/tooplate:v1
Then open http://localhost:8081

## Pipeline stages
1. Clean workspace
2. Checkout code
3. SonarQube analysis and quality gate
4. Docker image build
5. Trivy filesystem scan
6. Trivy image scan
7. Push to Docker Hub
8. Deploy container

## Credits
Template by Tooplate (tooplate.com). DevOps pipeline by Drisya Dileep.
