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
Kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.1.0/deploy/static/provider/aws/deploy.yaml
```