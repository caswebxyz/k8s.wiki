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
![](https://github.com/caswebxyz/k8s/blob/main/l2.png)

2 PODS on 112 and other on 2nd performance=high server --174


https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/

```
kubectl taint node ip-172-20-101-253.ec2.internal env=temple:NoSchedule
kubectl taint node ip-172-20-41-174.ec2.internal env=factory:NoSchedule
kubectl taint node ip-172-20-87-112.ec2.internal env=madhuloka:NoSchedule
```
Taints and Tolerations
Node affinity is a property of Pods that attracts them to a set of nodes (either as a preference or a hard requirement). Taints are the opposite -- they allow a node to repel a set of pods.

Tolerations are applied to pods, and allow (but do not require) the pods to schedule onto nodes with matching taints.

Taints and tolerations work together to ensure that pods are not scheduled onto inappropriate nodes. One or more taints are applied to a node; this marks that the node should not accept any pods that do not tolerate the taints.

```
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: toltemple
  name: toltemple
spec:
  replicas: 3
  selector:
    matchLabels:
      app: toltemple
  template:
    metadata:
      labels:
        app: toltemple
    spec:
      containers:
      - image: nginx
        name: nginx
      tolerations:
         - key: "env"
           operator: "Equal"
           value: "temple"
           effect: "NoSchedule"
```

```
kubectl create deploy deploy008 --image=nginx
```
![](https://github.com/caswebxyz/k8s/blob/main/l3.png)
![](https://github.com/caswebxyz/k8s/blob/main/l4.png)

```
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: noscheduleex
  name: noscheduleex
spec:
  replicas: 3
  selector:
    matchLabels:
      app: noscheduleex
  template:
    metadata:
      labels:
        app: tolnotnoscheduleextemple
    spec:
      containers:
      - image: nginx
        name: nginx
      tolerations:
         - key: "env"
           operator: "Exists"
           effect: "NoSchedule"
```
```
kubectl taint node ip-172-20-101-253.ec2.internal env=temple:NoSchedule-
kubectl taint node ip-172-20-41-174.ec2.internal env=factory:NoSchedule-
kubectl taint node ip-172-20-87-112.ec2.internal env=madhuloka:NoSchedule-
```

```
kubectl taint node ip-172-20-101-253.ec2.internal env=temple:NoExecute
kubectl taint node ip-172-20-41-174.ec2.internal env=factory:NoExecute
kubectl taint node ip-172-20-87-112.ec2.internal env=madhuloka:NoExecute
```

```
kubectl taint node ip-172-20-101-253.ec2.internal env=temple:NoExecute-
kubectl taint node ip-172-20-41-174.ec2.internal env=factory:NoExecute-
kubectl taint node ip-172-20-87-112.ec2.internal env=madhuloka:NoExecute-
```

New Servers created, so again labels to be added

```
kubectl label node ip-172-20-40-166.ec2.internal
kubectl label node ip-172-20-117-210.ec2.internal
kubectl label node ip-172-20-82-198.ec2.internal environment=preprod
```
```
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    run: preferred-soft
  name: preferred-soft
spec:
  replicas: 2
  selector:
    matchLabels:
      run: preferred-soft
  template:
    metadata:
      labels:
        run: preferred-soft
    spec:
      affinity:
        nodeAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 1
            preference:
              matchExpressions:
              - key: environment
                operator: In
                values:
                - preprod
      containers:
      - image: nginx
        name: deploy01
```
When replicas=2 both of the pods created at 198 server
![](https://github.com/caswebxyz/k8s/blob/main/l8.png)

Now increase the pod count and verify whether all goes to same 198 server. Preferred here means not compulsory
```
kubectl scale deploy preferred-soft --replicas=8
```
As per below S/S - most of the pods go to 198 server but few also went to other server which as expected. when replicas given as 8

![](https://github.com/caswebxyz/k8s/blob/main/l7.png)

Learning: preferredDuringSchedulingIgnoredDuringExecution means max try to deploy on 198 server as the label added to kubectl label node ip-172-20-82-198.ec2.internal environment=preprod... if not pods can be created on another... so not COMPULSORY To be created on 198 server

If needed to make Compulsory - use option - requiredDuringSchedulingIgnoredDuringExecution

```
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    run: required-hard
  name: required-hard
spec:
  replicas: 2
  selector:
    matchLabels:
      run: required-hard
  template:
    metadata:
      labels:
        run: required-hard
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
              - key: environment
                operator: In
                values:
                - preprod
      containers:
      - image: nginx
        name: required-hard
```
![](https://github.com/caswebxyz/k8s/blob/main/l9.png)
```
kubectl scale deploy required-hard --replicas=8
```
When Replicas=2 both pods created on 198 = satisfying required clause making mandatory

When it scaled to 8 = 6 created on 198 but 2 went to pending state bcz it is overloaded 

Now add label to another instance to move 2 pending to running
```
kubectl label node ip-172-20-117-210.ec2.internal environment=preprod
```
![](https://github.com/caswebxyz/k8s/blob/main/l10.png)

```
kubectl label node ip-172-20-117-210.ec2.internal environment-
kubectl label node ip-172-20-82-198.ec2.internal environment-
kubectl label node ip-172-20-40-175.ec2.internal environment-
```
```
kubectl label node ip-172-20-117-210.ec2.internal performance=high
kubectl label node ip-172-20-82-198.ec2.internal performance=high
kubectl label node ip-172-20-40-175.ec2.internal performance=high
```
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-server
spec:
  selector:
    matchLabels:
      cloud: aws
  replicas: 3
  template:
    metadata:
      labels:
        cloud: aws
        performance: high
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchExpressions:
              - key: performance
                operator: In
                values:
                - high
            topologyKey: "topology.kubernetes.io/zone"
      containers:
      - name: web-app
        image: nginx:1.16-alpine
```

![](https://github.com/caswebxyz/k8s/blob/main/l11.png)

1. when replicas=3 , all pods scheduled on 3 diff nodes which is expected for Antiaffinity
2. When replicas count increased to = 8 , all the new pods went to pending because they cannot be arranged on diff nodes.

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-server
spec:
  selector:
    matchLabels:
      cloud: aws
  replicas: 3
  template:
    metadata:
      labels:
        cloud: aws
        performance: high
    spec:
      affinity:
        podAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchExpressions:
              - key: performance
                operator: In
                values:
                - high
            topologyKey: "topology.kubernetes.io/zone"
      containers:
      - name: web-app
        image: nginx:1.16-alpine
```

![](https://github.com/caswebxyz/k8s/blob/main/l12.png)
