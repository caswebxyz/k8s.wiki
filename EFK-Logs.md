```
kops create cluster --name=casweb.xyz --state=s3://casweb.xyz --zones=us-east-1a,us-east-1b,us-east-1c  --node-count=2 --node-size=t2.micro --master-size=t2.small --master-volume-size 20 --node-volume-size 10 --dns-zone=casweb.xyz --yes
```
Centralized logs with EFK

E - Elastic Search
F - FluentD
K - Kibana

Deploying Prometheus Monitoring and Grafana.

TO validate cluster initially - create a pod & expose - check if it is success

```
kubectl get nodes -o wide
```
```
kubectl get svc
```
```
kubectl run nginx001 --image=srinivaskch/rollingupdate:v1
```
```
kubectl expose pod nginx001 --port=8000 --target-port=80 --type=NodePort
```
`kubectl get pods -o wide`
`Allow all Traffic to Nodes thru AWS Security groups`

![](https://github.com/caswebxyz/k8s/blob/main/podv.PNG)
```
 kubectl logs nginx001 -f

```
Problem Statement is -: Now delete the pod, we will loose all the logs `kubectl delete pod nginx001`

_Now the intention here is to save all these logs to centralized location permanently_
 
`Create a EFS file system`
![](https://github.com/caswebxyz/k8s/blob/main/EFK.PNG)
Use below URL for LAB:
https://medium.com/@chris_linguine/how-to-monitor-distributed-logs-in-kubernetes-with-the-efk-stack-1218a565ce0c

To deploy EFK Stack as per above article, please configure following prior to deploying the the yamls.

* Give the security Groups allow all permissions.
* Deploy the AWS File System.
* Deploy EFS provisioner as Elasticsearch needs persistent volume.
* Check the EFS is proper mounted to the EFS Provisioner. Timeout error in you don't give proper security groups for nodes and efs file system.
* Deploy Elasticsearch First
* Deploy Kibana
* Deploy FluentD
* Deploy a new deployment using srinivaskch/rollingupdate:v5
* kubectl create deploy testing001 --image=srinivaskch/rollingupdate:v5 --replicas 2

Run a curl to the deployment to generate logs and login to kibana . You need to expose kubana on the nodeport.
Enter logstash-* in the field for the index pattern.

```
kind: ClusterRole
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: efs-provisioner-runner
rules:
  - apiGroups: [""]
    resources: ["persistentvolumes"]
    verbs: ["get", "list", "watch", "create", "delete"]
  - apiGroups: [""]
    resources: ["persistentvolumeclaims"]
    verbs: ["get", "list", "watch", "update"]
  - apiGroups: ["storage.k8s.io"]
    resources: ["storageclasses"]
    verbs: ["get", "list", "watch"]
  - apiGroups: [""]
    resources: ["events"]
    verbs: ["create", "update", "patch"]
  - apiGroups: [""]
    resources: ["endpoints"]
    verbs: ["get", "list", "watch", "create", "update", "patch"]
```
`clusterrole.rbac.authorization.k8s.io/efs-provisioner-runner created`
```
kind: ClusterRoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: run-efs-provisioner
subjects:
  - kind: ServiceAccount
    name: efs-provisioner
     # replace with namespace where provisioner is deployed
    namespace: default
roleRef:
  kind: ClusterRole
  name: efs-provisioner-runner
  apiGroup: rbac.authorization.k8s.io
```
``clusterrolebinding.rbac.authorization.k8s.io/run-efs-provisioner created

```
kind: Role
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: leader-locking-efs-provisioner
rules:
  - apiGroups: [""]
    resources: ["endpoints"]
    verbs: ["get", "list", "watch", "create", "update", "patch"]
```
`role.rbac.authorization.k8s.io/leader-locking-efs-provisioner created`

```
kind: RoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: leader-locking-efs-provisioner
subjects:
  - kind: ServiceAccount
    name: efs-provisioner
    # replace with namespace where provisioner is deployed
    namespace: default
roleRef:
  kind: Role
  name: leader-locking-efs-provisioner
  apiGroup: rbac.authorization.k8s.io
```
`rolebinding.rbac.authorization.k8s.io/leader-locking-efs-provisioner created`

```
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: efs-provisioner
  namespace: default
```
`serviceaccount/efs-provisioner created`

```
![](https://github.com/caswebxyz/k8s/blob/main/efk_roles.PNG)
![](https://github.com/caswebxyz/k8s/blob/main/efk_roles2.PNG)
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: efs-provisioner
data:
  file.system.id: fs-0f4bb6707348c692d
  aws.region: us-east-1
  provisioner.name: example.com/aws-efs
  dns.name: ""
```
`Change the filesystem to id you created ..configmap/efs-provisioner created`

```
kind: Deployment
apiVersion: apps/v1
metadata:
  name: efs-provisioner
spec:
  replicas: 1
  selector:
    matchLabels:
      app: efs-provisioner
  strategy:
    type: Recreate
  template:
    metadata:
      labels:
        app: efs-provisioner
    spec:
      serviceAccount: efs-provisioner
      containers:
        - name: efs-provisioner
          image: quay.io/external_storage/efs-provisioner:latest
          env:
            - name: FILE_SYSTEM_ID
              valueFrom:
                configMapKeyRef:
                  name: efs-provisioner
                  key: file.system.id
            - name: AWS_REGION
              valueFrom:
                configMapKeyRef:
                  name: efs-provisioner
                  key: aws.region
            - name: DNS_NAME
              valueFrom:
                configMapKeyRef:
                  name: efs-provisioner
                  key: dns.name
                  optional: true
            - name: PROVISIONER_NAME
              valueFrom:
                configMapKeyRef:
                  name: efs-provisioner
                  key: provisioner.name
          volumeMounts:
            - name: pv-volume
              mountPath: /persistentvolumes
      volumes:
        - name: pv-volume
          nfs:
            server: fs-0f4bb6707348c692d.efs.us-east-1.amazonaws.com
            path: /
```
`deployment.apps/efs-provisioner created`

```
kind: StorageClass
apiVersion: storage.k8s.io/v1
metadata:
  name: aws-efs
provisioner: example.com/aws-efs
```
`storageclass.storage.k8s.io/aws-efs created`

```
kubectl get pods
```


