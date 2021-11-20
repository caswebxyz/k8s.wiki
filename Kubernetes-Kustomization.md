https://www.youtube.com/watch?v=ymaWtoZL32I

**Kustomize lets you lets you create an entire Kubernetes application out of individual pieces**
**without touching the YAML configuration files for the individual component**

Kustomize comes pre bundled with kubectl version 1.14. You can check your version using kubectl version. 
If version is 1.14 or greater there's no need to take any steps.

Create a kustomize directory & base directories under kustomize
```
root@ip-10-50-0-101:~/kustomize# ls -ltr
total 4
drwxr-xr-x 2 root root 4096 Nov 19 23:29 base
```
```
kubectl create ns dev
```
Create deployment.yaml
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  namespace: dev
  labels:
    app: nginx
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.14.2
        ports:
        - containerPort: 80
```
![](https://github.com/caswebxyz/k8s/blob/main/16.jpg)

```
apiVersion: v1
kind: Service
metadata:
  name: my-nginx
  namespace: dev
  labels:
    run: my-nginx
spec:
  type: LoadBalancer
  ports:
  - port: 80
    protocol: TCP
  selector:
    run: nginx
```
```
apiVersion: v1
kind: Namespace
metadata:
  name: dev
```
```
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
metadata:
  name: arbitrary
commonLabels:
  app: nginx
resources:
- namespace.yaml
- deployment.yaml
- service.yaml
```
```
kubens dev
kubectl get all
```

Create one more kustomization file under kustomize folder
```
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: dev
bases:
- ./base/
patchesStrategicMerge:
- replicas-patch.yaml
```
create replicas-patch.yaml
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 2
```