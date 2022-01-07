Create a KOPS Cluster ( prerequisites install kops and kubectl tools )

TO Create NLB service go over below Link https://www.poeticoding.com/create-a-high-availability-kubernetes-cluster-on-aws-with-kops/
```
kops create cluster --name=casweb.xyz --state=s3://casweb.xyz --zones=us-east-1a,us-east-1b,us-east-1c  --node-count=2 --node-size=t2.micro --master-size=t2.small --master-volume-size 20 --node-volume-size 10 --dns-zone=casweb.xyz --yes
```
`With this single command kops knows everything about the cluster we want to build.`

`--state is the S3 bucket, where kops stores the state files`

`--zones we specify two availability zones in the same region, us-east-1d and us-east-1f`

`--master-count the number of masters must be odd (1,3,5…), so if we want to have a HA cluster we need at least 3 masters. Since for simplicity we’ve chosen to use just two AZ, one of the two zones will have two masters.`

`--master-size this is the type of EC2 Instance for the master servers. For a medium size cluster I usually use C4/C5.large masters, but for this example t2.micro works well. You find t2 instances pricing here.`

`--node-count and --node-size in this example we just need two nodes, which in this case are two t2.micro instances.`

`--name the name of our cluster, which is also a real subdomain which will be created on route53.`

`The nodes are the kubernetes workers, the servers where we run our containers. Usually these servers are much bigger than the masters, since is where most of the load located.`

`If you run the command without --yes, kops prints the list of the whole actions is going to do on your AWS account. Creation of IAM roles, security groups, Volumes, EC2 instances etc.`

`It’s usually a good practice to take a look at what kops is going to do, before running the command with the --yes option.`

Important. When configuring the IAM user, we need to add the AdministratorAccess permissions policy. In this way the kops command, running on your local computer, will be able to create all the resources it needs.
Add Administrator access once the Cluster is up & running

![](https://github.com/caswebxyz/k8s/blob/main/s1.PNG)
![](https://github.com/caswebxyz/k8s/blob/main/s2.PNG)

Add all Traffic and TCp ports at Security group
![](https://github.com/caswebxyz/k8s/blob/main/s3.PNG)

Now we are ready to configure our 1st service = Network Load Balancer

```
kind: Deployment
apiVersion: apps/v1
metadata:
  name: nginx
  namespace: default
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
        image: nginx:1.15
        ports:
        - containerPort: 80
```
Configure service
```
kind: Service
apiVersion: v1
metadata:
  name: nginx-elb
  namespace: default
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
spec:
  type: LoadBalancer
  selector:
    app: nginx
  ports:
    - name: http
      port: 80
      targetPort: 80
```

Verify the Loadbalancer is created at AWS and KOPS

```
kubectl get pods
```
```
kubectl get svc
```
![](https://github.com/caswebxyz/k8s/blob/main/s4.PNG)
![](https://github.com/caswebxyz/k8s/blob/main/s5.PNG)
![](https://github.com/caswebxyz/k8s/blob/main/s6.PNG)

Now access using EXTERNAL-IP at browser, should be able to see nginx index page
![](https://github.com/caswebxyz/k8s/blob/main/s7.PNG)

Create a Replicaset
```
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: frontend
  labels:
    app: guestbook
    tier: frontend
spec:
  # modify replicas according to your case
  replicas: 3
  selector:
    matchLabels:
      tier: frontend
  template:
    metadata:
      labels:
        tier: frontend
    spec:
      containers:
      - name: php-redis
        image: gcr.io/google_samples/gb-frontend:v3
```
Create a deployment
```
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: nginxdeploy01
  name: nginxdeploy01
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginxdeploy01
  strategy: {}
  template:
    metadata:
      creationTimestamp: null
      labels:
        app: nginxdeploy01
    spec:
      containers:
      - image: nginx
        name: nginx
```

Cluster IP
```
Cluster-IP Service
apiVersion: v1
kind: Service
metadata:
  labels:
    run: nginx
  name: nginx
spec:
  ports:
  - port: 8000 #This is the port the service listens.
    protocol: TCP
    targetPort: 80  #Application Port Running on the container.
  selector:
    run: testpod1
```

LoadBalancer - Creates an Azure/AWS/GCP load balancer resource, configures an external IP address, and connects the requested pods to the load balancer backend pool. To allow customers' traffic to reach the application, load balancing rules are created on the desired ports.

```
#Below code will deploy aws classic LB with K8s version v1.18.12
apiVersion: v1
kind: Service
metadata:
  labels:
    run: deploy01
  name: deploy01
spec:
  ports:
  - port: 80
    protocol: TCP
    targetPort: 80
  selector:
    run: deploy01
  type: LoadBalancer

```
NLB
```
Below code will deploy aws Network LB with K8s version v1.18.12
apiVersion: v1
kind: Service
metadata:
  labels:
    run: deploy01
  name: awsnlb-deploy01
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: nlb
spec:
  ports:
  - port: 80
    protocol: TCP
    targetPort: 80
  selector:
    run: deploy01
  type: LoadBalancer
```