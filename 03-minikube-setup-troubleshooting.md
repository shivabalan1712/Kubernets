# Minikube Installation & Memory Troubleshooting

This document details the startup commands used for Minikube, a memory allocation error encountered, and the resolution.

---

## 1. Initial Attempt and Memory Allocation Issue

When starting Minikube with `8192 MB` memory, the startup exited because Docker Desktop had restricted RAM allocations.

```cmd
C:\Users\Shiva Balan K>minikube start --driver=docker --cpus=4 --memory=8192 --disk-size=30g
* minikube v1.38.1 on Microsoft Windows 11 Home Single Language 25H2
* Using the docker driver based on user configuration
! Starting v1.39.0, minikube will default to "containerd" container runtime. See #21973 for more info.

X Exiting due to MK_USAGE: Docker Desktop has only 7802MB memory but you specified 8192MB
```

### Analysis of the Error
* **The Cause**: The user's Docker Desktop was configured to limit container consumption to ~7.8 GB of RAM. The request of `8192 MB` (8 GB) exceeded this limit, causing Minikube to fail immediately with an `MK_USAGE` error.
* **Troubleshooting Options**:
  1. Increase the resources allocated to WSL/Docker Desktop under **Docker Desktop settings** → **Resources** to 10-12 GB.
  2. Reduce the Minikube memory parameters to fit within the existing Docker limits (e.g., 4096 MB).

---

## 2. Resolving the Issue (Using 4096 MB Memory)

For local learning purposes, `4096 MB` (4 GB) of RAM is highly sufficient. Minikube was restarted with optimized limits:

```cmd
C:\Users\Shiva Balan K>minikube start --driver=docker --cpus=4 --memory=4096 --disk-size=30g
* minikube v1.38.1 on Microsoft Windows 11 Home Single Language 25H2
* Using the docker driver based on user configuration
! Starting v1.39.0, minikube will default to "containerd" container runtime. See #21973 for more info.
* Using Docker Desktop driver with root privileges
* Starting "minikube" primary control-plane node in "minikube" cluster
* Pulling base image v0.0.50 ...
* Downloading Kubernetes v1.35.1 preload ...
    > preloaded-images-k8s-v18-v1...:  272.45 MiB / 272.45 MiB  100.00% 8.43 Mi
    > gcr.io/k8s-minikube/kicbase...:  519.58 MiB / 519.58 MiB  100.00% 7.92 Mi
* Creating docker container (CPUs=4, Memory=4096MB) ...
* Preparing Kubernetes v1.35.1 on Docker 29.2.1 ...
* Configuring bridge CNI (Container Networking Interface) ...
* Verifying Kubernetes components...
  - Using image gcr.io/k8s-minikube/storage-provisioner:v5
* Enabled addons: storage-provisioner, default-storageclass
* Done! kubectl is now configured to use "minikube" cluster and "default" namespace by default
```

---

## 3. Post-Setup Cluster Node Verification

With Minikube running, the nodes were queried:

```cmd
C:\Users\Shiva Balan K>kubectl get nodes
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   36s   v1.35.1
```

The master control plane `minikube` node was successfully created in a **Ready** status running Kubernetes **v1.35.1**.
