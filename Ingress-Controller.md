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


