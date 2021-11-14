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
![](https://github.com/caswebxyz/k8s/blob/main/13.jpg)

verify all the pods labels by using below command 
```
kubectl get pods --show-labels -A
```
## Scenario 2
### Create 3 deployments and 3 services

```yaml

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
```
```
kubectl get svc -A
```
![](https://github.com/caswebxyz/k8s/blob/main/10.jpg)

Connect to alphautils pod and try the below command
```
kubectl exec -it -n alpha alphautils -- bash
```
** Connect to alphanginx01 service and see if you are able to get response

```
curl http://alphanginx01.alpha.svc.cluster.local:8000
```
![](https://github.com/caswebxyz/k8s/blob/main/11.jpg)

try this command from Bravo utils - 
```
kubectl exec -it -n bravo bravoutils -- bash
```
** Connect to charlienginx01 service and see if you are able to get response
```
curl http://charlienginx01.charlie.svc.cluster.local:8000
```

try this command from Charlie utils 
```
kubectl exec -it -n charlie charlieutils -- bash
```
```
curl http://bravonginx01.bravo.svc.cluster.local:8000
```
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
```

Scenario 3: Create mysql db and connect only from few pods

```
kubectl create ns mysqldb
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql
  namespace: mysqldb
spec:
  ports:
  - port: 3306
  selector:
    app: mysql
  clusterIP: None
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql
  namespace: mysqldb
spec:
  selector:
    matchLabels:
      app: mysql
  strategy:
    type: Recreate
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - image: mysql:5.6
        name: mysql
        env:
        - name: MYSQL_ROOT_PASSWORD
          value: MyMIS@123456
        ports:
        - containerPort: 3306
          name: mysql
        volumeMounts:
        - name: mysql-persistent-storage
          mountPath: /var/lib/mysql
      volumes:
      - name: mysql-persistent-storage
        emptyDir: {}

```
```
kubectl get svc -n mysqldb
```
```
kubens mysqldb
```
