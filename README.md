# Hands-on Kubernetes & DevOps Learning Repository

Welcome to your local Kubernetes study and experimentation repository. This workspace documents setting up a local cluster using WSL 2, Docker, Minikube, and `kubectl` on Windows 11.

---

## 💻 Environment Specification
* **Processor**: Intel Core i5-13420H (x64)
* **RAM**: 16 GB DDR5
* **Operating System**: Windows 11 Home Single Language
* **Hypervisor**: Windows Subsystem for Linux (WSL 2)
* **Container Runtime**: Docker Desktop (WSL 2 Integration)

---

## 📂 Step-by-Step Documentation Index

To view the detailed logs and notes for each phase of the setup and experimentation, click on the corresponding links below:

1. **[01-wsl-ubuntu-setup.md](file:///C:/Users/Shiva%20Balan%20K/OneDrive/Documents/Kubernets/01-wsl-ubuntu-setup.md)**
   * WSL 2 installation check.
   * Installing the Ubuntu distribution (`wsl --install -d Ubuntu`).
   * UNIX username/password setup and version verification.

2. **[02-docker-desktop-setup.md](file:///C:/Users/Shiva%20Balan%20K/OneDrive/Documents/Kubernets/02-docker-desktop-setup.md)**
   * Installing Docker Desktop for Windows (x64 / AMD64 release).
   * Enabling WSL 2 backend and Ubuntu distro integration.
   * Verifying client and engine version status (`docker version`).

3. **[03-minikube-setup-troubleshooting.md](file:///C:/Users/Shiva%20Balan%20K/OneDrive/Documents/Kubernets/03-minikube-setup-troubleshooting.md)**
   * Solving memory mismatch error: `Docker Desktop has only 7802MB memory but you specified 8192MB`.
   * Restructuring resource limits to `4096MB`.
   * Starting Minikube node successfully and checking cluster readiness.

4. **[04-first-k8s-deployment.md](file:///C:/Users/Shiva%20Balan%20K/OneDrive/Documents/Kubernets/04-first-k8s-deployment.md)**
   * Deploying Nginx server image.
   * Exposing deployment via NodePort services.
   * Tunneling on Windows (`minikube service nginx`) and resources structure (Deployment → ReplicaSet → Pods).

5. **[05-k8s-experiments-self-healing.md](file:///C:/Users/Shiva%20Balan%20K/OneDrive/Documents/Kubernets/05-k8s-experiments-self-healing.md)**
   * Scaling Nginx deployment replicas to 2.
   * Pod deletion simulation & observation of ReplicaSet recovery.
   * Explanation of self-healing mechanisms and reconciliation loops.

---

## 🏗️ Architecture Diagram
Below is the deployment schema built during these exercises:

```mermaid
graph TD
    User([External Browser]) -->|Tunnel: http://127.0.0.1:49683| NodePort[Service: NodePort 30882]
    subgraph Minikube Node [Kubernetes Node]
        NodePort -->|Port 80| Pod1[Pod: nginx-56c45fd5ff-qkvh7]
        NodePort -->|Port 80| Pod2[Pod: nginx-56c45fd5ff-6k62c]
        
        subgraph Controllers [Kubernetes Controllers]
            Deployment[Deployment: nginx] -->|Manages| ReplicaSet[ReplicaSet: nginx-56c45fd5ff]
            ReplicaSet -->|Maintains 2 Replicas| Pod1
            ReplicaSet -->|Maintains 2 Replicas| Pod2
        end
    end
```

---

## 🛠️ Quick Command Reference

| Action | Command |
| :--- | :--- |
| **Start Minikube** | `minikube start --driver=docker --cpus=4 --memory=4096 --disk-size=30g` |
| **Cluster Info** | `kubectl cluster-info` |
| **Get All Resources** | `kubectl get all` |
| **Create Deployment** | `kubectl create deployment <name> --image=<image-name>` |
| **Scale Deployment** | `kubectl scale deployment <name> --replicas=<count>` |
| **Expose NodePort Service** | `kubectl expose deployment <name> --type=NodePort --port=<port>` |
| **Access Service (Tunnel)** | `minikube service <service-name>` |
| **Monitor Pod Status** | `kubectl get pods -w` |
| **Stop Minikube** | `minikube stop` |
| **Delete Cluster** | `minikube delete` |
