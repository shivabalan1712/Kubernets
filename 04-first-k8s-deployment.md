# First Kubernetes Deployment: Nginx

This document details deploying Nginx to the Minikube cluster and exposing it using a service.

---

## 1. Verifying Cluster Core Components

First, we checked that all system namespaces and pods were healthy:

```cmd
C:\Users\Shiva Balan K>kubectl get pods -A
NAMESPACE     NAME                               READY   STATUS    RESTARTS      AGE
kube-system   coredns-7d764666f9-qgrc7           1/1     Running   0             74s
kube-system   etcd-minikube                      1/1     Running   0             80s
kube-system   kube-apiserver-minikube            1/1     Running   0             80s
kube-system   kube-controller-manager-minikube   1/1     Running   0             80s
kube-system   kube-proxy-5wrnc                   1/1     Running   0             74s
kube-system   kube-scheduler-minikube            1/1     Running   0             81s
kube-system   storage-provisioner                1/1     Running   1 (53s ago)   79s
```
All system pods were in the `Running` state.

---

## 2. Deploying Nginx

We created an Nginx deployment:

```cmd
C:\Users\Shiva Balan K>kubectl create deployment nginx --image=nginx
deployment.apps/nginx created
```

Checking status:
```cmd
C:\Users\Shiva Balan K>kubectl get deployments
NAME    READY   UP-TO-DATE   AVAILABLE   AGE
nginx   0/1     1            0           10s
```

After a few seconds, the container was pulled and started successfully:
```cmd
C:\Users\Shiva Balan K>kubectl get pods
NAME                     READY   STATUS    RESTARTS   AGE
nginx-56c45fd5ff-qkvh7   1/1     Running   0          20s
```

---

## 3. Exposing Nginx via Service (NodePort)

To allow external traffic to hit the Nginx pods, we exposed the deployment as a `NodePort` service:

```cmd
C:\Users\Shiva Balan K>kubectl expose deployment nginx --type=NodePort --port=80
service/nginx exposed
```

Listing services:
```cmd
C:\Users\Shiva Balan K>kubectl get svc
NAME         TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
kubernetes   ClusterIP   10.96.0.1       <none>        443/TCP        2m32s
nginx        NodePort    10.111.44.105   <none>        80:30882/TCP   8s
```
Nginx is exposed on cluster IP `10.111.44.105` and mapping container port `80` to high-range node port `30882`.

---

## 4. Accessing the Service on Windows (Docker Driver Tunneling)

Because we used the **Docker driver** on a Windows environment, Minikube runs inside a container, and the node's IP `192.168.49.2` isn't directly reachable from the Windows host network stack without tunneling.

When requesting the service access:
```cmd
C:\Users\Shiva Balan K>minikube service nginx
┌───────────┬───────┬─────────────┬───────────────────────────┐
│ NAMESPACE │ NAME  │ TARGET PORT │            URL            │
├───────────┼───────┼─────────────┼───────────────────────────┤
│ default   │ nginx │ 80          │ http://192.168.49.2:30882 │
└───────────┴───────┴─────────────┴───────────────────────────┘
* Starting tunnel for service nginx.
┌───────────┬───────┬─────────────┬────────────────────────┐
│ NAMESPACE │ NAME  │ TARGET PORT │          URL           │
├───────────┼───────┼─────────────┼────────────────────────┤
│ default   │ nginx │             │ http://127.0.0.1:49683 │
└───────────┴───────┴─────────────┴────────────────────────┘
* Opening service default/nginx in default browser...
! Because you are using a Docker driver on windows, the terminal needs to be open to run it.
* Stopping tunnel for service nginx.
```

> [!TIP]
> To access the application at `http://127.0.0.1:49683`, you must keep the `minikube service nginx` command running in a dedicated terminal window so the tunnel stays open.

---

## 5. Overview of Created Cluster Resources

Executing `kubectl get all` shows the resource hierarchy:

```cmd
C:\Users\Shiva Balan K>kubectl get all
NAME                         READY   STATUS    RESTARTS   AGE
pod/nginx-56c45fd5ff-qkvh7   1/1     Running   0          114s

NAME                 TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
service/kubernetes   ClusterIP   10.96.0.1       <none>        443/TCP        3m44s
service/nginx        NodePort    10.111.44.105   <none>        80:30882/TCP   80s

NAME                    READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/nginx   1/1     1            1           114s

NAME                               DESIRED   CURRENT   READY   AGE
replicaset.apps/nginx-56c45fd5ff   1         1         1       114s
```
* **Deployment** (`deployment.apps/nginx`): Declares the target runtime configuration.
* **ReplicaSet** (`replicaset.apps/nginx-56c45fd5ff`): Ensures the desired number of pod instances are running.
* **Pod** (`pod/nginx-56c45fd5ff-qkvh7`): The actual running Nginx container instances.
* **Service** (`service/nginx`): Provides stable networking and routes external traffic to the pods.
