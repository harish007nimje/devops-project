# DevOps Project

## Project Overview
This project demonstrates an end-to-end CI/CD pipeline using GitHub, Jenkins, Docker, Kubernetes, and AWS EC2.

## Architecture

GitHub -> Jenkins -> Docker -> Kubernetes -> Application

## Technologies Used

- Git & GitHub
- Jenkins
- Docker
- Kubernetes
- AWS EC2
- Linux

## Project Setup

### Clone Repository

```bash
git clone https://github.com/harish007nimje/devops-project.git
cd devops-project
```

### Build Docker Image

```bash
docker build -t harishnimje/devops-project .
```

### Run Container

```bash
docker run -d -p 80:80 harishnimje/devops-project
```

### Deploy to Kubernetes

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

## CI/CD Workflow

1. Developer pushes code to GitHub.
2. Jenkins pulls latest code.
3. Docker image is built.
4. Image is pushed to Docker Hub.
5. Jenkins updates Kubernetes deployment.
6. Kubernetes performs rolling update.

## Kubernetes Resources

- Deployment
- Service (NodePort)
- Pods (2 Replicas)

## Application Access

```text
http://<K8S-PUBLIC-IP>:30080
```

## Author

Harish Nimje
