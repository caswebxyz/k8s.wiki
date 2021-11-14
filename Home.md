Welcome to the k8s wiki!

Create a KOPS Cluster ( prerequisites install kops and kubectl tools )

```
kops create cluster --name=casweb.xyz --state=s3://casweb.xyz --zones=us-east-1a,us-east-1b,us-east-1c  --node-count=2 --node-size=t2.micro --master-size=t2.small --master-volume-size 20 --node-volume-size 10 --dns-zone=casweb.xyz --yes
```
```
kops validate cluster
```

![ValidateCluster](https://github.com/caswebxyz/k8s/blob/main/1.jpg)

Using cluster from kubectl context: casweb.xyz

Note: Above Message says process set to casweb.xyz cluster, means all the pods or objects will be created in this cluster.

Install Calico - Network policy
Install Calico
Install the Tigera Calico operator and custom resource definitions.
```kops
kubectl create -f https://docs.projectcalico.org/manifests/tigera-operator.yaml
```
Install Calico by creating the necessary custom resource. For more information on configuration options available in this manifest, see the installation reference.
```
kubectl create -f https://docs.projectcalico.org/manifests/custom-resources.yaml
```
Note: Before creating this manifest, read its contents and make sure its settings are correct for your environment. For example, you may need to change the default IP pool CIDR to match your pod network CIDR.
3.	Confirm that all of the pods are running with the following command.
```
watch kubectl get pods -n calico-system
```
Wait until each pod has the STATUS of Running.

```
kubectl get nodes -o wide
```

## Scenario 1: create 3 namespaces & pods in those names and establish connection b/w all the 3 utils pods.
> 1. Block Traffic from  2 & 3 pods to pod 1.. should be able to ping from pod 1 to pod2 ,3 but cannot establish ping from 2,3 to pod 1
> 2. Block traffic b/w all the 3 pods so that pod to pod communication cannot be established.

## Create 3 Namespaces and its corresponding pods ( utilspod )
## Creating Namespaces 
```
kubectl create ns alpha
kubectl create ns bravo
kubectl create ns charlie
```
![](https://github.com/caswebxyz/k8s/blob/main/2.jpg)

### Create 3 Utils pods for each Namespace

```
kubectl run -n alpha alphautils --image=srinivaskch/utils -l ns=alpha
kubectl run -n bravo bravoutils --image=srinivaskch/utils -l ns=bravo
kubectl run -n charlie charlieutils --image=srinivaskch/utils --labels ns=charlie
```
![](https://github.com/caswebxyz/k8s/blob/main/3.jpg)

![](https://github.com/caswebxyz/k8s/blob/main/1.deploy_ns.yml)
## Test connection b/w pods
## Get pods ip by using command 
```
kubectl get pods -A -o wide
```
![](https://github.com/caswebxyz/k8s/blob/main/4.jpg)

Connect to alphautils  and ping to bravoutils & charlieutils
```kubectl exec -it -n alpha alphautils -- bash```  

Connect to bravoutils and ping to alphautils  & charlieutils
```kubectl exec -it -n bravo bravoutils -- bash ```

Connect to charlieutils and ping to alphautils  & bravoutils 
 ```kubectl exec -it -n charlie charlieutils -- bash  ```

![](https://github.com/caswebxyz/k8s/blob/main/6.jpg)

Above screen shot shows- Able to ping to Alpha from bravo and Charlie

Apply network policy :  to say no pods will be able to reach alphautils ( note above -1 ns=alpha ..... label as ns=alpha)

```yaml
kind: NetworkPolicy
apiVersion: networking.k8s.io/v1
metadata:
  name: alpha-deny-all
  namespace: alpha
spec:
  podSelector:
    matchLabels:
      ns: alpha
  ingress: []
```
![](https://github.com/caswebxyz/k8s/blob/main/8.jpg)

Block Traffic b/w all the pods

#Blocking Traffic Between The Util Pods
```yaml
kind: NetworkPolicy
apiVersion: networking.k8s.io/v1
metadata:
  name: alpha-deny-all
  namespace: alpha
spec:
  podSelector:
    matchLabels:
      ns: alpha
  ingress: []

---
kind: NetworkPolicy
apiVersion: networking.k8s.io/v1
metadata:
  name: bravo-deny-all
  namespace: bravo
spec:
  podSelector:
    matchLabels:
      ns: bravo
  ingress: []

---
kind: NetworkPolicy
apiVersion: networking.k8s.io/v1
metadata:
  name: charlie-deny-all
  namespace: charlie
spec:
  podSelector:
    matchLabels:
      ns: charlie
  ingress: []
```

![](https://github.com/caswebxyz/k8s/blob/main/9.jpg)

Above screenshot clearly says - Traffic is blocked between all the pods. 

<html>
<p font=red)
root@ip-10-50-0-101:~# kubectl exec -it -n alpha alphautils -- bash
root@alphautils:/# ping 192.168.173.1
PING 192.168.173.1 (192.168.173.1) 56(84) bytes of data.

^C
--- 192.168.173.1 ping statistics ---
7 packets transmitted, 0 received, 100% packet loss, time 6149ms

root@alphautils:/# exit
exit
command terminated with exit code 1
root@ip-10-50-0-101:~# kubectl exec -it -n bravo bravoutils -- bash
root@bravoutils:/# ping 192.168.173.2
PING 192.168.173.2 (192.168.173.2) 56(84) bytes of data.

^C
--- 192.168.173.2 ping statistics ---
6 packets transmitted, 0 received, 100% packet loss, time 5123ms
</P>
</html>

## Scenario 2
### Create 3 deployments and 3 services

```
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: alphanginx01
  name: alphanginx01
  namespace: alpha
spec:
  replicas: 2
  selector:
    matchLabels:
      app: alphanginx01
  template:
    metadata:
      labels:
        app: alphanginx01
    spec:
      containers:
      - image: nginx:latest
        name: rollingupdate
---
apiVersion: v1
kind: Service
metadata:
  labels:
    app: alphanginx01
  name: alphanginx01
  namespace: alpha
spec:
  ports:
  - port: 8000
    protocol: TCP
    targetPort: 80
  selector:
    app: alphanginx01

---
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: bravonginx01
  name: bravonginx01
  namespace: bravo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: bravonginx01
  template:
    metadata:
      labels:
        app: bravonginx01
    spec:
      containers:
      - image: nginx:latest
        name: rollingupdate

---
apiVersion: v1
kind: Service
metadata:
  labels:
    app: bravonginx01
  name: bravonginx01
  namespace: bravo
spec:
  ports:
  - port: 8000
    protocol: TCP
    targetPort: 80
  selector:
    app: bravonginx01

---
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: charlienginx01
  name: charlienginx01
  namespace: charlie
spec:
  replicas: 2
  selector:
    matchLabels:
      app: charlienginx01
  template:
    metadata:
      labels:
        app: charlienginx01
    spec:
      containers:
      - image: nginx:latest
        name: rollingupdate
---
apiVersion: v1
kind: Service
metadata:
  labels:
    app: charlienginx01
  name: charlienginx01
  namespace: charlie
spec:
  ports:
  - port: 8000
    protocol: TCP
    targetPort: 80
  selector:
    app: charlienginx01

### kubectl get svc -A
```

![](https://github.com/caswebxyz/k8s/blob/main/10.jpg)

root@alphautils:/# curl http://alphanginx01.alpha.svc.cluster.local:8000
![](https://github.com/caswebxyz/k8s/blob/main/11.jpg)

try this command from Bravo utils - root@bravoutils:/# curl http://charlienginx01.charlie.svc.cluster.local:8000

try this command from Charlie utils - curl http://bravonginx01.bravo.svc.cluster.local:8000
![](https://github.com/caswebxyz/k8s/blob/main/12.jpg)
Connection will be in place 
#Allow Traffic Only Between UtilsPod and The Deployment.

```yaml
kind: NetworkPolicy
apiVersion: networking.k8s.io/v1
metadata:
  name: allow-utils-pod
  namespace: alpha
spec:
  podSelector:
    matchLabels:
      app: alphanginx01
  ingress:
  - from:
      - podSelector:
          matchLabels:
            ns: alpha

---
kind: NetworkPolicy
apiVersion: networking.k8s.io/v1
metadata:
  name: allow-utils-pod
  namespace: bravo
spec:
  podSelector:
    matchLabels:
      app: bravonginx01
  ingress:
  - from:
      - podSelector:
          matchLabels:
            ns: bravo

---
kind: NetworkPolicy
apiVersion: networking.k8s.io/v1
metadata:
  name: allow-utils-pod
  namespace: charlie
spec:
  podSelector:
    matchLabels:
      app: charlienginx01
  ingress:
  - from:
      - podSelector:
          matchLabels:
            ns: charlie
