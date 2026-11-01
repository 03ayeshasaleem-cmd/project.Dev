# Flask Application CI/CD with Git, Docker, Jenkins & Kubernetes

## 1. Project Overview

This project demonstrates an end-to-end DevOps CI/CD pipeline for a Python Flask web application.

The application is developed using Flask, version-controlled with Git and GitHub, containerized using Docker, and deployed to Kubernetes through Jenkins.

### Technologies Used

| Technology | Purpose |
|---|---|
| Python | Application development |
| Flask | Web framework |
| Git | Version control |
| GitHub | Source code repository |
| Docker | Application containerization |
| Docker Hub | Docker image registry |
| Jenkins | CI/CD automation |
| Kubernetes | Container orchestration |

## 2. Project Architecture

```text
Developer
   |
   v
Git
   |
   v
GitHub Repository
   |
   v
Jenkins Pipeline
   |
   |--- Clone Source Code
   |
   |--- Build Docker Image
   |
   |--- Docker Login
   |
   |--- Push Image to Docker Hub
   |
   |--- Deploy to Kubernetes
   |
   v
Kubernetes Cluster
   |
   |--- Deployment
   |
   |--- Pods (2 Replicas)
   |
   |--- Service (NodePort)
   |
   v
Flask Web Application
```

## 3. Project Directory Structure

```text
DevOps-Project/
│
├── app.py
├── requirements.txt
├── Dockerfile
├── Jenkinsfile
├── .gitignore
│
└── k8s/
    ├── deployment.yaml
    └── service.yaml
```

## 4. Create the Flask Application

Create a project directory:

```bash
mkdir DevOps-Project
cd DevOps-Project
```

Create `app.py`:

```python
from flask import Flask, Response
from prometheus_client import Counter, generate_latest, CONTENT_TYPE_LATEST

app = Flask(__name__)

REQUEST_COUNT = Counter(
    'flask_requests_total',
    'Total number of requests'
)

@app.route("/")
def home():
    REQUEST_COUNT.inc()
    return "Hello from Kubernetes!"

@app.route("/metrics")
def metrics():
    return Response(
        generate_latest(),
        mimetype=CONTENT_TYPE_LATEST
    )

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

The application has two endpoints:

- `/` – Displays the application response.
- `/metrics` – Exposes Prometheus metrics.

## 5. Create requirements.txt

Create `requirements.txt`:

```text
Flask==3.0.0
prometheus-client==0.22.1
```

Install dependencies locally:

```bash
pip install -r requirements.txt
```

## 6. Create Dockerfile

Create a file named `Dockerfile` in the project root:

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["python", "app.py"]
```

### Dockerfile Explanation

- `FROM`: Uses Python 3.11 slim as the base image.
- `WORKDIR`: Sets `/app` as the working directory.
- `COPY`: Copies application dependencies.
- `RUN`: Installs Python packages.
- `COPY . .`: Copies application source code.
- `EXPOSE`: Documents the application port.
- `CMD`: Starts the Flask application.

## 7. Test the Application Locally

Run:

```bash
python app.py
```

Open:

```text
http://localhost:5000
```

Expected response:

```text
Hello from Kubernetes!
```

Test the metrics endpoint:

```text
http://localhost:5000/metrics
```

## 8. Create .gitignore

Create `.gitignore`:

```text
__pycache__/
*.pyc
.env
venv/
.venv/
```

This prevents unnecessary files and local environment data from being committed.

## 9. Initialize Git Repository

Initialize Git:

```bash
git init
```

Check repository status:

```bash
git status
```

Add files:

```bash
git add .
```

Commit:

```bash
git commit -m "Initial Flask application"
```

## 10. Push Code to GitHub

Create a GitHub repository named:

```text
DevOps-Project
```

Connect your local repository:

```bash
git remote add origin https://github.com/YOUR_USERNAME/DevOps-Project.git
```

Set the main branch:

```bash
git branch -M main
```

Push:

```bash
git push -u origin main
```

## 11. Build Docker Image

Create a Docker Hub repository named:

```text
myapp
```

Build the Docker image:

```bash
docker build -t YOUR_DOCKERHUB_USERNAME/myapp:v1 .
```

Check the image:

```bash
docker images
```

## 12. Test Docker Container

Run:

```bash
docker run -d -p 5000:5000 --name myapp YOUR_DOCKERHUB_USERNAME/myapp:v1
```

Check running containers:

```bash
docker ps
```

Open:

```text
http://localhost:5000
```

Test metrics:

```text
http://localhost:5000/metrics
```

Stop and remove the test container:

```bash
docker stop myapp
docker rm myapp
```

## 13. Push Docker Image to Docker Hub

Login:

```bash
docker login
```

Push:

```bash
docker push YOUR_DOCKERHUB_USERNAME/myapp:v1
```

Verify the image in your Docker Hub repository.

## 14. Create Kubernetes Deployment

Create the Kubernetes directory:

```bash
mkdir k8s
```

Create `k8s/deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: myapp

spec:
  replicas: 2

  selector:
    matchLabels:
      app: myapp

  template:
    metadata:
      labels:
        app: myapp

    spec:
      containers:
        - name: myapp
          image: YOUR_DOCKERHUB_USERNAME/myapp:v1

          ports:
            - containerPort: 5000
              name: http
```

### Deployment Explanation

- `replicas: 2` creates two application Pods.
- `selector` identifies Pods belonging to this Deployment.
- `labels` connect the Deployment and Pods.
- `image` specifies the Docker Hub image.
- `containerPort` specifies the Flask application port.

Replace `YOUR_DOCKERHUB_USERNAME` with your Docker Hub username.

## 15. Create Kubernetes Service

Create `k8s/service.yaml`:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: myapp-service

spec:
  type: NodePort

  selector:
    app: myapp

  ports:
    - name: http
      port: 80
      targetPort: 5000
      nodePort: 30080
```

### Service Explanation

- `type: NodePort` exposes the application through a Kubernetes node port.
- `port: 80` is the Service port.
- `targetPort: 5000` forwards traffic to Flask.
- `nodePort: 30080` exposes the application on the node.

## 16. Deploy Application to Kubernetes

Check your Kubernetes cluster:

```bash
kubectl cluster-info
```

Apply the Deployment:

```bash
kubectl apply -f k8s/deployment.yaml
```

Apply the Service:

```bash
kubectl apply -f k8s/service.yaml
```

Alternatively, apply both:

```bash
kubectl apply -f k8s/
```

## 17. Verify Kubernetes Deployment

Check Pods:

```bash
kubectl get pods
```

Check Deployment:

```bash
kubectl get deployments
```

Check Services:

```bash
kubectl get services
```

Check Pod details:

```bash
kubectl describe pods
```

Check application logs:

```bash
kubectl logs -l app=myapp
```

Expected result:

- Two Pods should be running.
- Deployment should show 2/2 available replicas.
- Service should be available.

## 18. Access Application

For a NodePort service, try:

```text
http://localhost:30080
```

If your Kubernetes environment does not expose NodePort through localhost, use port-forwarding:

```bash
kubectl port-forward svc/myapp-service 8081:80
```

Open:

```text
http://localhost:8081
```

Expected response:

```text
Hello from Kubernetes!
```

## 19. Create Jenkins Pipeline

Open Jenkins.

Create a new Pipeline job:

```text
DevOps-Pipeline
```

Configure:

1. Select Pipeline from SCM.
2. Select Git.
3. Enter your GitHub repository URL.
4. Select branch `main`.
5. Set Script Path to `Jenkinsfile`.
6. Save the job.

## 20. Configure Jenkins Credentials

Create Docker Hub credentials in:

```text
Manage Jenkins
    → Credentials
    → System
    → Global credentials
    → Add Credentials
```

Use:

- Kind: Username with password
- Username: Your Docker Hub username
- Password: Docker Hub access token
- ID: `docker-creds`

## 21. Create Jenkinsfile

Create `Jenkinsfile` in the project root:

```groovy
pipeline {

    agent any

    environment {
        IMAGE = "YOUR_DOCKERHUB_USERNAME/myapp"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t %IMAGE%:%BUILD_NUMBER% .'
            }
        }

        stage('Docker Login and Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'docker-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {

                    bat 'echo %DOCKER_PASS% | docker login -u %DOCKER_USER% --password-stdin'

                    bat 'docker push %IMAGE%:%BUILD_NUMBER%'
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                bat 'kubectl set image deployment/myapp myapp=%IMAGE%:%BUILD_NUMBER%'
                bat 'kubectl rollout status deployment/myapp'
            }
        }
    }
}
```

## 22. Run Jenkins Pipeline

Open:

```text
Jenkins Dashboard
    → DevOps-Pipeline
    → Build Now
```

Check Console Output.

Expected stages:

1. Checkout
2. Build Docker Image
3. Docker Login and Push
4. Deploy to Kubernetes

After successful execution, check:

```bash
kubectl get pods
```

Check the deployed image:

```bash
kubectl describe deployment myapp
```

## 23. Configure Automatic CI/CD

Configure a GitHub webhook pointing to your Jenkins endpoint.

In Jenkins, enable GitHub hook trigger for GITScm polling.

Now update your Flask application:

```python
return "Hello from DevOps CI/CD!"
```

Commit and push:

```bash
git add .
git commit -m "Update Flask application"
git push origin main
```

GitHub webhook triggers Jenkins.

Jenkins automatically:

1. Checks out the latest source code.
2. Builds a new Docker image.
3. Pushes the image to Docker Hub.
4. Updates the Kubernetes Deployment.
5. Waits for the rollout to complete.

## 24. Useful Kubernetes Troubleshooting Commands

Check Pods:

```bash
kubectl get pods -o wide
```

Check failed Pods:

```bash
kubectl describe pod POD_NAME
```

Check logs:

```bash
kubectl logs POD_NAME
```

Check previous container logs:

```bash
kubectl logs POD_NAME --previous
```

Check Services:

```bash
kubectl get svc
```

Check Deployment rollout:

```bash
kubectl rollout status deployment/myapp
```

Check rollout history:

```bash
kubectl rollout history deployment/myapp
```

Rollback:

```bash
kubectl rollout undo deployment/myapp
```

## 25. Final Project Workflow

```text
Developer writes Flask code
          |
          v
     Git Commit
          |
          v
      GitHub Push
          |
          v
    Jenkins Pipeline
          |
          v
    Docker Image Build
          |
          v
     Docker Hub Push
          |
          v
  Kubernetes Deployment
          |
          v
      Two Pods
          |
          v
   Kubernetes Service
          |
          v
   Flask Application
          |
          v
    Browser Access
```

## 26. Learning Outcomes

After completing this project, you will understand:

- How Git and GitHub manage source code.
- How Docker containerizes a Python application.
- How Docker Hub stores application images.
- How Jenkins automates CI/CD pipelines.
- How Jenkins credentials are used securely.
- How Kubernetes Deployments manage replicas.
- How Kubernetes Services expose applications.
- How Jenkins updates Kubernetes deployments with new image versions.
- How to troubleshoot common Docker and Kubernetes problem

**Important:** This is a learning project. Before production use, add automated tests, image vulnerability scanning, secure secret management, non-root containers, resource requests/limits, and restricted Kubernetes RBAC.
