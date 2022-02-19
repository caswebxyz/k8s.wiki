```
kops create cluster --name=casweb.xyz --state=s3://caswebxyz --zones=us-east-1a,us-east-1b,us-east-1c  --node-count=2 --node-size=t2.micro --master-size=t2.small --master-volume-size 20 --node-volume-size 10 --dns-zone=casweb.xyz --yes
```

```
kops edit ig nodes-us-east-1c
```
Change Max and Min values to 1

```
kops update cluster --name casweb.xyz  --yes

```
```
kubectl get nodes
```

ip-172-20-101-253.ec2.internal
ip-172-20-41-174.ec2.internal 
ip-172-20-87-112.ec2.internal 

```
kubectl describe node ip-172-20-101-253.ec2.internal
```
Now want to attach labels as
performance=low ( for one server ) & for other 2 - performance as high
performance=high

```
kubectl label node ip-172-20-101-253.ec2.internal performance=low
kubectl label node ip-172-20-41-174.ec2.internal performance=high
kubectl label node ip-172-20-87-112.ec2.internal performance=high
```
![](https://github.com/caswebxyz/k8s/blob/main/l1.png)

```
apiVersion: apps/v1
kind: Deployment
metadata:
  creationTimestamp: null
  labels:
    app: testlabelhigh
  name: testlabelhigh
spec:
  replicas: 4
  selector:
    matchLabels:
      app: testlabelhigh
  strategy: {}
  template:
    metadata:
      creationTimestamp: null
      labels:
        app: testlabelhigh
    spec:
      containers:
      - image: nginx
        name: nginx
        resources: {}
      nodeSelector:
        performance: high
```