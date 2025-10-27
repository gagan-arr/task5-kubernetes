# 🧩 Task 5 — Deploying an Application on a Local Kubernetes Cluster using Minikube

## 📘 Objective
To set up a local single-node Kubernetes cluster using **Minikube**, deploy a sample **nginx** application, expose it using a **NodePort service**, scale the deployment, and verify all operations using `kubectl` commands.

---

## ⚙️ Tools and Versions Used
- **Operating System:** Windows 10 / 11  
- **Container Runtime:** Docker Desktop (WSL2 backend)  
- **Minikube:** v1.34.0  
- **kubectl (Kubernetes CLI):** v1.32.0  
- **Kubernetes Cluster:** Single-node cluster (control plane only)

---

## 🚀 Steps Performed

### 1️⃣ Install Prerequisites
- Installed **Docker Desktop** and verified using:
  ```powershell
  docker --version
Installed kubectl and verified:

powershell
Copy code
kubectl version --client=true
Installed Minikube using the official installer and verified:

powershell
Copy code
minikube version
2️⃣ Start the Minikube Cluster
Start the cluster with Docker as the driver:

powershell
Copy code
minikube start --driver=docker
Verify cluster status:

powershell
Copy code
minikube status
kubectl cluster-info
kubectl get nodes
3️⃣ Create Kubernetes Manifests
a) Deployment
Created deployment.yaml with the following configuration:

yaml
Copy code
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx-demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx-demo
  template:
    metadata:
      labels:
        app: nginx-demo
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
Applied the deployment:

powershell
Copy code
kubectl apply -f deployment.yaml
Checked deployment and pod status:

powershell
Copy code
kubectl get deployments
kubectl get pods
b) Service
Created service.yaml to expose the application using NodePort:

yaml
Copy code
apiVersion: v1
kind: Service
metadata:
  name: nginx-nodeport
spec:
  type: NodePort
  selector:
    app: nginx-demo
  ports:
  - port: 80
    targetPort: 80
Applied the service:

powershell
Copy code
kubectl apply -f service.yaml
Verified service creation:

powershell
Copy code
kubectl get svc
4️⃣ Access the Application
Opened the deployed nginx service in a web browser:

powershell
Copy code
minikube service nginx-nodeport
This command printed a URL (e.g., http://127.0.0.1:52000) which loaded the “Welcome to nginx!” page in the browser.

5️⃣ Scale the Deployment
Scaled the deployment from 2 replicas to 4 replicas:

powershell
Copy code
kubectl scale deployment nginx-deployment --replicas=4
Verified scaling:

powershell
Copy code
kubectl get pods
6️⃣ View Pod Details and Logs
Described one of the pods:

powershell
Copy code
kubectl describe pod <pod-name>
Viewed logs for the pod:

powershell
Copy code
kubectl logs <pod-name>
7️⃣ Rolling Update (Optional Advanced Step)
Updated the nginx image to a newer version:

powershell
Copy code
kubectl set image deployment/nginx-deployment nginx=nginx:1.23
kubectl rollout status deployment/nginx-deployment
Checked rollout history and rollback if needed:

powershell
Copy code
kubectl rollout history deployment/nginx-deployment
kubectl rollout undo deployment/nginx-deployment
8️⃣ Stop and Delete the Cluster
After testing, stopped and deleted the cluster to free resources:

powershell
Copy code
minikube stop
minikube delete
🧠 Key Learnings
Understood how Minikube runs a local single-node Kubernetes cluster.

Learned how to deploy applications using Deployments and expose them with Services.

Practiced scaling, viewing logs, describing resources, and performing rolling updates.

Gained hands-on experience with kubectl commands and YAML manifests.

📂 Repository Structure
Copy code
task5-minikube/
│
├── deployment.yaml
├── service.yaml
├── README.md
└── screenshots/
✅ Verification Checklist
 Minikube cluster started successfully

 Deployment and service created

 Application accessible via NodePort

 Deployment scaled to multiple replicas

 Verified pod logs and descriptions

Author: Gagan R
Task: DevOps – Task 5
Subject: Kubernetes with Minikube