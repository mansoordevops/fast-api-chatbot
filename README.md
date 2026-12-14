
# FastAPI Chatbot

A containerized FastAPI chatbot application with an automated CI/CD pipeline using Jenkins, SonarQube, Docker Hub, and Kubernetes.

## Technologies

- Python
- FastAPI
- Docker
- Jenkins
- SonarQube
- Kubernetes
- GitHub

## Project Structure

fast-api-chatbot/
├── k8s/
│   ├── Deployment.yaml
│   └── Service.yaml
├── static/
├── .env.example
├── .gitignore
├── Dockerfile
├── Jenkinsfile
├── main.py
├── README.md
└── requirements.txt

## CI/CD Pipeline

1. Checkout source code from GitHub.
2. Perform SonarQube analysis.
3. Build Docker image.
4. Push versioned and latest images to Docker Hub.
5. Update Kubernetes deployment image tag.
6. Push updated Kubernetes manifest to GitHub.

## Docker Image

mandevsecops/fast-api-chatbot

## Application Port

8000

## Kubernetes Service

Port: 80
Target Port: 8000

## Jenkins Configuration

Required Jenkins credentials and tools:

- docker-cred
- github-cred
- sonarqube_env
- sonar-scanner
