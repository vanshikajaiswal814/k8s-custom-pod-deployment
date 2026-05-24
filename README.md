# Kubernetes Pod Deployment - DevOps Learning Hub

This project demonstrates a basic Kubernetes Pod deployment using a custom Docker image hosted on DockerHub and deployed locally on a Minikube Kubernetes cluster.

The goal of this project is to understand Kubernetes fundamentals from scratch using Pods.

---

# Project Overview

In this project:

* A custom Docker image is pulled from DockerHub
* A Kubernetes Pod is created using a YAML manifest
* The Pod runs inside a Minikube cluster
* Kubernetes commands like logs, describe, and get pods are executed for learning and troubleshooting

---

# Tech Stack

* Kubernetes
* Minikube
* Docker
* DockerHub
* kubectl
* YAML

---

# Project Structure

```text
DevOps-Learning-Hub-Pod/
│
├── pod.yaml
├── output.txt
└── README.md
```

---

# Docker Image Used

```bash
vanshikamod/devops-learning-hub:v1
```

DockerHub Pull Command:

```bash
docker pull vanshikamod/devops-learning-hub:v1
```

---

# Kubernetes Pod YAML

File: `pod.yaml`

```yaml
apiVersion: v1

kind: Pod

metadata:
  name: devops-learning-hub-pod

  labels:
    app: devops-learning-hub-app

spec:
  containers:
  - name: devops-learning-hub-container
    image: vanshikamod/devops-learning-hub:v1

    ports:
    - containerPort: 8000
```

---

# Understanding Kubernetes Pod YAML

## apiVersion

```yaml
apiVersion: v1
```

Defines the Kubernetes API version used to create the object.

---

## kind

```yaml
kind: Pod
```

Specifies the Kubernetes object type.

Here we are creating a Pod.

---

## metadata

```yaml
metadata:
  name: devops-learning-hub-pod
```

Contains information about the Pod like:

* Pod name
* labels
* annotations

---

## labels

```yaml
labels:
  app: devops-learning-hub-app
```

Labels help identify and group Kubernetes resources.

---

## spec

```yaml
spec:
```

Defines the actual configuration of the Pod.

---

## containers

```yaml
containers:
```

Defines the container running inside the Pod.

---

## image

```yaml
image: vanshikamod/devops-learning-hub:v1
```

Docker image pulled from DockerHub.

---

## containerPort

```yaml
containerPort: 8000
```

Application listens on port 8000 inside the container.

---

# Start Minikube

```bash
minikube start
```

---

# Verify Cluster

```bash
kubectl get nodes
```

Expected Output:

```bash
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   xxm   v1.xx.x
```

---

# Deploy Pod

```bash
kubectl apply -f pod.yaml
```

Expected Output:

```bash
pod/devops-learning-hub-pod created
```

---

# Verify Pod Status

```bash
kubectl get pods
```

Expected Output:

```bash
NAME                      READY   STATUS    RESTARTS   AGE
devops-learning-hub-pod   1/1     Running   0          xxm
```

---

# Describe Pod

```bash
kubectl describe pod devops-learning-hub-pod
```

Used for:

* Debugging
* Events
* Container details
* Pod information

---

# View Pod Logs

```bash
kubectl logs devops-learning-hub-pod
```

Used to check:

* Application logs
* Startup issues
* Runtime logs

---

# Execute Inside Pod

```bash
kubectl exec -it devops-learning-hub-pod -- sh
```

Used to:

* Access container shell
* Debug inside container
* Verify files and processes

---

# Port Forwarding

```bash
kubectl port-forward pod/devops-learning-hub-pod 8000:8000
```

Access application locally:

```text
Endpoint to access application: /webapp
http://localhost:8000/webapp
```

---

# Delete Pod

```bash
kubectl delete pod devops-learning-hub-pod
```

---

# Kubernetes Concepts Learned

This project covers:

* Kubernetes Pod
* YAML manifests
* kubectl commands
* Container deployment
* DockerHub integration
* Pod lifecycle
* Logs and debugging
* Port forwarding
* Minikube local cluster

---

# Important kubectl Commands

## Get Pods

```bash
kubectl get pods
```

---

## Get Detailed Pod Information

```bash
kubectl describe pod devops-learning-hub-pod
```

---

## View Logs

```bash
kubectl logs devops-learning-hub-pod
```

---

## Execute Shell Inside Pod

```bash
kubectl exec -it devops-learning-hub-pod -- sh
```

---

## Delete Pod

```bash
kubectl delete pod devops-learning-hub-pod
```

---

# Learning Outcome

By completing this project, I learned:

* How to deploy applications using Kubernetes Pods
* How Kubernetes pulls images from DockerHub
* How to manage Pods using kubectl
* How to debug Kubernetes workloads
* How Minikube works as a local Kubernetes cluster

---

# Author

Vanshika Jaiswal

DevOps | Kubernetes | Docker | Cloud | Automation
