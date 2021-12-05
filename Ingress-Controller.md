Load Balancer Service - Issue - more than 50 Load Balancer services not allowed per region in AWS, every service should be having Load Balancer which is costly, to over come these problems Ingress Controller & Ingress solves these problems
* Ingress Controller & Ingress
* TLS termination
* Automatic certificate Rotation using Certmanager & Lets Encrypt
![](https://github.com/caswebxyz/k8s/blob/89f51daa2a1e3643524529265f83bf2f78a555b8/ingressflow.jpg)

![](https://github.com/caswebxyz/k8s/blob/main/Ingress_service.jpg)

Step1: First Ingress controller need to be installed.
```
https://github.com/kubernetes/ingress-nginx
```
Goto change log and pick latest version - from Below table

Support Versions table
Ingress-nginx version	k8s supported version	Alpine Version	Nginx Version
v1.1.0	1.22, 1.21, 1.20, 1.19	3.14.2	1.19.9†
v1.0.5	1.22, 1.21, 1.20, 1.19	3.14.2	1.19.9†

check - https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.1.0/deploy/static/provider/aws/deploy.yaml if this URL exist and returns value

```
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.1.0/deploy/static/provider/aws/deploy.yaml
```
```
namespace/ingress-nginx created
serviceaccount/ingress-nginx created
configmap/ingress-nginx-controller created
clusterrole.rbac.authorization.k8s.io/ingress-nginx created
clusterrolebinding.rbac.authorization.k8s.io/ingress-nginx created
role.rbac.authorization.k8s.io/ingress-nginx created
rolebinding.rbac.authorization.k8s.io/ingress-nginx created
service/ingress-nginx-controller-admission created
service/ingress-nginx-controller created
deployment.apps/ingress-nginx-controller created
ingressclass.networking.k8s.io/nginx created
validatingwebhookconfiguration.admissionregistration.k8s.io/ingress-nginx-admission created
serviceaccount/ingress-nginx-admission created
clusterrole.rbac.authorization.k8s.io/ingress-nginx-admission created
clusterrolebinding.rbac.authorization.k8s.io/ingress-nginx-admission created
role.rbac.authorization.k8s.io/ingress-nginx-admission created
rolebinding.rbac.authorization.k8s.io/ingress-nginx-admission created
job.batch/ingress-nginx-admission-create created
job.batch/ingress-nginx-admission-patch created

```
See if the Ingress pods are created by the above command & exec to see if a service is created
```
kubectl get svc -A
```
![](https://github.com/caswebxyz/k8s/blob/main/18.jpg)

Goto hosted Zones , Create 3 Records - sri, ste , avi
![](https://github.com/caswebxyz/k8s/blob/main/19.jpg)

![](https://github.com/caswebxyz/k8s/blob/main/20.jpg)
![](https://github.com/caswebxyz/k8s/blob/main/21.jpg)

Do nslookup - it should resolve the values
```
nslookup avi.casweb.xyz
```
```
Server:         127.0.0.53
Address:        127.0.0.53#53

Non-authoritative answer:
Name:   avi.casweb.xyz
Address: 35.173.164.18
Name:   avi.casweb.xyz
Address: 52.200.21.119
Name:   avi.casweb.xyz
Address: 34.206.149.253
```
```
nslookup sri.casweb.xyz
```
```
Server:         127.0.0.53
Address:        127.0.0.53#53

Non-authoritative answer:
Name:   sri.casweb.xyz
Address: 35.173.164.18
Name:   sri.casweb.xyz
Address: 52.200.21.119
Name:   sri.casweb.xyz
Address: 34.206.149.253
```
```
nslookup ste.casweb.xyz
```
```
Server:         127.0.0.53
Address:        127.0.0.53#53

Non-authoritative answer:
Name:   ste.casweb.xyz
Address: 35.173.164.18
Name:   ste.casweb.xyz
Address: 52.200.21.119
Name:   ste.casweb.xyz
Address: 34.206.149.253
```
Type the service URL in browser it should say - 404 error - bcz service not create but connected to Ingress controller
means -> Internet -> Route 53 -> DNS-> Ingress controller = Flow 
```
http://sri.casweb.xyz/
```
```
kubectl api-resources
```
```
kubectl api-resources | grep -i ingress
```
Exec above CMD to get the api version used.
```
ingresses                         ing          extensions/v1beta1                     true         Ingress
ingressclasses                                 networking.k8s.io/v1                   false        IngressClass
ingresses                         ing          networking.k8s.io/v1                   true         Ingress

```
```
---
---
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: sri
  name: sri
spec:
  replicas: 2
  selector:
    matchLabels:
      app: sri
  template:
    metadata:
      labels:
        app: sri
    spec:
      containers:
      - image: nginx:latest
        name: sricontainer

---
apiVersion: v1
kind: Service
metadata:
  labels:
    app: sri
  name: sri
spec:
  ports:
  - port: 80
    protocol: TCP
    targetPort: 80
  selector:
    app: sri

---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: sri-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    kubernetes.io/ingress.class: "nginx"
spec:
  rules:
  - host: sri.casweb.xyz
  - http:
      paths:
      - path: /sri
        pathType: Prefix
        backend:
          service:
            name: sri
            port:
              number: 80
```
```
---
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: ste
  name: ste
spec:
  replicas: 2
  selector:
    matchLabels:
      app: ste
  template:
    metadata:
      labels:
        app: ste
    spec:
      containers:
      - image: gcr.io/google_samples/gb-redis-follower:v2
        name: stecontainer

---
apiVersion: v1
kind: Service
metadata:
  labels:
    app: ste
  name: ste
spec:
  ports:
  - port: 80
    protocol: TCP
    targetPort: 80
  selector:
    app: ste

---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ste-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    kubernetes.io/ingress.class: "nginx"
spec:
  rules:
  - host: ste.casweb.xyz
  - http:
      paths:
      - path: /ste
        pathType: Prefix
        backend:
          service:
            name: ste
            port:
              number: 80
```
```
---
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: avi
  name: avi
spec:
  replicas: 2
  selector:
    matchLabels:
      app: avi
  template:
    metadata:
      labels:
        app: avi
    spec:
      containers:
      - image: gcr.io/google_samples/gb-frontend:v5
        name: avicontainer

---
apiVersion: v1
kind: Service
metadata:
  labels:
    app: avi
  name: avi
spec:
  ports:
  - port: 80
    protocol: TCP
    targetPort: 80
  selector:
    app: avi

---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: avi-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    kubernetes.io/ingress.class: "nginx"
spec:
  rules:
  - host: avi.casweb.xyz
  - http:
      paths:
      - path: /avi
        pathType: Prefix
        backend:
          service:
            name: avi
            port:
              number: 80
```
```
kubectl get ingress -A
```
We should be seeing Address values - otherwise it is a error
```
NAMESPACE   NAME          CLASS    HOSTS            ADDRESS                                                                         PORTS   AGE
default     avi-ingress   <none>   avi.casweb.xyz   ad9f31ea34e1f4aeba455df0a6463bb9-ba06a5511f5da2d4.elb.us-east-1.amazonaws.com   80      7m5s
default     sri-ingress   <none>   sri.casweb.xyz   ad9f31ea34e1f4aeba455df0a6463bb9-ba06a5511f5da2d4.elb.us-east-1.amazonaws.com   80      12s
default     ste-ingress   <none>   ste.casweb.xyz   ad9f31ea34e1f4aeba455df0a6463bb9-ba06a5511f5da2d4.elb.us-east-1.amazonaws.com   80      2m19s

```