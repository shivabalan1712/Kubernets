# Kubernetes Scaling and Self-Healing Experiments

This document logs experiments demonstrating Kubernetes' core features: scaling workloads and self-healing.

---

## 1. Scaling the Nginx Deployment

First, we scaled the Nginx deployment from 1 replica to 2 replicas:

```cmd
C:\Users\Shiva Balan K>kubectl scale deployment nginx --replicas=2
deployment.apps/nginx scaled
```

### Monitoring the Scaling Process
Immediately after scaling, we checked pod status:
```cmd
C:\Users\Shiva Balan K>kubectl get pods
NAME                     READY   STATUS              RESTARTS   AGE
nginx-56c45fd5ff-qkvh7   1/1     Running             0          4m30s
nginx-56c45fd5ff-tfbzs   0/1     ContainerCreating   0          3s
```

A few seconds later:
```cmd
C:\Users\Shiva Balan K>kubectl get pods
NAME                     READY   STATUS    RESTARTS   AGE
nginx-56c45fd5ff-qkvh7   1/1     Running   0          4m33s
nginx-56c45fd5ff-tfbzs   1/1     Running   0          6s
```

We verified the ReplicaSet adjusted its targets:
```cmd
C:\Users\Shiva Balan K>kubectl get rs
NAME               DESIRED   CURRENT   READY   AGE
nginx-56c45fd5ff   2         2         2       4m42s
```

---

## 2. Deleting a Pod (Verifying Self-Healing)

We tested self-healing by deleting one of the running pods:

```cmd
C:\Users\Shiva Balan K>kubectl delete pod nginx-56c45fd5ff-tfbzs
pod "nginx-56c45fd5ff-tfbzs" deleted from default namespace
```

### Monitoring Pod Recovery
We watched the pods change status using the `-w` (watch) flag:
```cmd
C:\Users\Shiva Balan K>kubectl get pods -w
NAME                     READY   STATUS    RESTARTS   AGE
nginx-56c45fd5ff-6k62c   1/1     Running   0          8s
nginx-56c45fd5ff-qkvh7   1/1     Running   0          5m20s
```

Checking ReplicaSet status:
```cmd
C:\Users\Shiva Balan K>kubectl get rs
NAME               DESIRED   CURRENT   READY   AGE
nginx-56c45fd5ff   2         2         2       5m33s
```

### What Happened Under the Hood?
```mermaid
graph TD
    A[ReplicaSet Controller] -->|Desired=2, Current=1| B[Detect Out-of-Sync State]
    B -->|Action| C[Create New Pod Request]
    C -->|kube-scheduler| D[Bind to Node]
    D -->|kubelet| E[Start Pod: nginx-56c45fd5ff-6k62c]
```

1. **Detection**: The ReplicaSet Controller periodically runs a reconciliation loop. When `nginx-56c45fd5ff-tfbzs` was deleted, the current count of healthy pods fell to **1**, but the desired count was **2**.
2. **Reconciliation**: To match the desired state, the ReplicaSet immediately issued a creation request for a new pod template.
3. **Creation**: Kubernetes provisioned `nginx-56c45fd5ff-6k62c` in 8 seconds to restore the replica count to **2**.

---

## 3. Inspecting Deployment Details

To understand the controllers driving this behavior, we inspected the deployment:

```cmd
C:\Users\Shiva Balan K>kubectl describe deployment nginx
Name:                   nginx
Namespace:              default
CreationTimestamp:      Sat, 20 Jun 2026 11:07:28 +0530
Labels:                 app=nginx
Annotations:            deployment.kubernetes.io/revision: 1
Selector:               app=nginx
Replicas:               2 desired | 2 updated | 2 total | 2 available | 0 unavailable
StrategyType:           RollingUpdate
MinReadySeconds:        0
RollingUpdateStrategy:  25% max unavailable, 25% max surge
Pod Template:
  Labels:  app=nginx
  Containers:
   nginx:
    Image:         nginx
    Port:          <none>
    Host Port:     <none>
    Environment:   <none>
    Mounts:        <none>
  Volumes:         <none>
  Node-Selectors:  <none>
  Tolerations:     <none>
Conditions:
  Type           Status  Reason
  ----           ------  ------
  Progressing    True    NewReplicaSetAvailable
  Available      True    MinimumReplicasAvailable
OldReplicaSets:  <none>
NewReplicaSet:   nginx-56c45fd5ff (2/2 replicas created)
Events:
  Type    Reason             Age   From                   Message
  ----    ------             ----  ----                   -------
  Normal  ScalingReplicaSet  23m   deployment-controller  Scaled up replica set nginx-56c45fd5ff from 0 to 1
  Normal  ScalingReplicaSet  18m   deployment-controller  Scaled up replica set nginx-56c45fd5ff from 1 to 2
```

The **Events** section clearly shows the deployment scaling events:
1. Initially scaling from 0 to 1.
2. Later scaling from 1 to 2.
