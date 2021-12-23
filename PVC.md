```
kops create cluster --name=casweb.xyz --state=s3://casweb.xyz --zones=us-east-1a,us-east-1b,us-east-1c  --node-count=2 --node-size=t2.micro --master-size=t2.small --master-volume-size 20 --node-volume-size 10 --dns-zone=casweb.xyz --yes
```
### emptyDir()

emptyDir are volumes that get created empty when a Pod is created.
While a Pod is running its emptyDir exists. If a container in a Pod crashes the emptyDir content is unaffected. Deleting a Pod deletes all its emptyDirs.There are several ways a Pod can be deleted. Accidental and deliberate. All result in immediate emptyDir deletion. emptyDir are meant for temporary working disk space.

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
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
      - name: utils
        image: srinivaskch/utils:latest
        volumeMounts:
          - name: myemptydirlogs
            mountPath: /etc/myemptydir
      - name: nginx
        image: nginx
        ports:
        - containerPort: 80
        volumeMounts:
            - mountPath: /tmp/myemptydir
              name: myemptydirlogs
      volumes:
        - name: myemptydirlogs
          emptyDir: {}
```


**emptyDir**

_https://kubernetes.io/docs/concepts/storage/volumes/_

An emptyDir volume is first created when a Pod is assigned to a node, and exists as long as that Pod is running on that node. As the name says, the emptyDir volume is initially empty. All containers in the Pod can read and write the same files in the emptyDir volume, though that volume can be mounted at the same or different paths in each container. When a Pod is removed from a node for any reason, the data in the emptyDir is deleted permanently.

Note: A container crashing does not remove a Pod from a node. The data in an emptyDir volume is safe across container crashes.
Some uses for an emptyDir are:

scratch space, such as for a disk-based merge sort
checkpointing a long computation for recovery from crashes
holding files that a content-manager container fetches while a webserver container serves the data

```
 kubectl exec -it nginx-deployment-56848d5788-xqj4t -c utils -- /bin/sh
```
```
cd /etc/myemptydir
```
### **hostPath**

A hostPath volume mounts a file or directory from the host node's filesystem into your Pod. This is not something that most Pods will need, but it offers a powerful escape hatch for some applications.

For example, some uses for a hostPath are:

running a container that needs access to Docker internals; use a hostPath of /var/lib/docker
running cAdvisor in a container; use a hostPath of /sys
allowing a Pod to specify whether a given hostPath should exist prior to the Pod running, whether it should be created, and what it should exist as

```
apiVersion: v1
kind: Pod
metadata:
  name: srini-pod
spec:
  restartPolicy: Never
  containers:
    - image: busybox
      name: mybusybox
      command: ['sh','-c','echo Srinivas@MIS training on HostPath!!! > /srini/k8hostpath.txt && sleep 3600']
      volumeMounts:
        - mountPath: /srini
          name: test-volume
  volumes:
    - name: test-volume
      hostPath:
        # directory location on host
        path: /var/k8s

```

![](https://github.com/caswebxyz/k8s/blob/main/hospath_cont.jpg)
![](https://github.com/caswebxyz/k8s/blob/main/hospath_node.jpg)

### MOUNTING RAW EBS DISK TO POD WITHOUT PV & PVC:
> 1. Create a EBS Volume in the AZ where u want to deploy the POD.``
> 2. Add Tag to the EBS VOlume as below.``

> `Tag Name: KubernetesCluster Value=<YourClusterName>`
> `Eg: EBS Tags => KubernetesCluster: casweb.xyz`

https://stackoverflow.com/questions/47278433/need-help-on-volume-mount-issue-with-kubernetes

> 3. Use below manifest for POD & Deployment and make sure you change the hostname under the node selector as per your cluster.
> 4. If you get below error when you perform kubectl describe pod, reboot the node once.

![](https://github.com/caswebxyz/k8s/blob/main/EBS1.jpg)



```
apiVersion: v1
kind: Pod
metadata:
  name: test-ebs
  labels:
    name: raw-volume-testing
spec:
  containers:
    - image: mongo
      name: mongodb
      imagePullPolicy: Always
      volumeMounts:
        - name: mongodb-data
          mountPath: /data/db
  volumes:
    - name: mongodb-data
      awsElasticBlockStore:
        volumeID: vol-0a6304848fb5148df
        fsType: ext4
  nodeSelector:
    kubernetes.io/hostname: ip-172-20-33-140.ec2.internal
```
volumeid - new EBS volume create in zone 1a and attaching to node in 1a only = this is one of the main constraint with attaching EBS volume
![](https://github.com/caswebxyz/k8s/blob/main/EB2.jpg)
![](https://github.com/caswebxyz/k8s/blob/main/EBS3.jpg)

```
 kubectl exec -it test-ebs -- /bin/sh
 ```
```
mongo
```
mongo to enter to mongo shell
```
 use sriniclass
```
Data actually resided into EBS store which is created
Now delete pod and see if data exist in mongo
```
kubectl delete pod test-ebs
```
Execute deployment file mounted to same folder
```

apiVersion: apps/v1
kind: Deployment
metadata:
  name: mongo-deployment
  labels:
    app: mongodb
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mongodb
      name: mongodb
  template:
    metadata:
      labels:
        app: mongodb
        name: mongodb
    spec:
      containers:
        - image: mongo
          name: mongodb
          imagePullPolicy: Always
          volumeMounts:
            - name: mongodb-data
              mountPath: /data/db
      volumes:
        - name: mongodb-data
          awsElasticBlockStore:
            volumeID: vol-0a6304848fb5148df
            fsType: ext4
      nodeSelector:
        kubernetes.io/hostname: ip-172-20-33-140.ec2.internal
```
![](https://github.com/caswebxyz/k8s/blob/main/EBS4.jpg)
![](https://github.com/caswebxyz/k8s/blob/main/EBS5.jpg)
![](https://github.com/caswebxyz/k8s/blob/main/EBS6.jpg)

EBS is a persistent block storage with a defined size (It is however possible to change it later). 
It is fully configurable and could be the most performant solution of Amazon. 
The major drawback is that it can be only mounted to one EC2 instance. 
This also means that it can't be shared between multiple pods.
https://kubernetes.io/docs/concepts/storage/persistent-volumes/
https://blog.abyssale.com/shared-storage-volume-on-amazon/
Mapping a RAW Disk
   a. EBS Volume is available in only one AZ.
   b. Developers need knowledge on AWS to create vol or vol-id.
   c. No data protection in case of AZ Failure.
   d. Since EBS is also not shared between the EC2 VM, multiple PODs       cannot      
      write at the same time.

to Over come above problem - need to go for PV and PVC

1. Create 5 Volumes as shown below
![](https://github.com/caswebxyz/k8s/blob/main/PV1.jpg)

### PV & PVC:
* RWO - ReadWriteOnce
* ROX - ReadOnlyMany
* RWX - ReadWriteMany

The access modes are:
* ReadWriteOnce -- the volume can be mounted as read-write by a single node(AWS EBS)
* ReadOnlyMany -- the volume can be mounted read-only by many nodes
* ReadWriteMany -- the volume can be mounted as read-write by many nodes( AWS EFS)

> A volume will be in one of the following phases:
* Available -- a free resource that is not yet bound to a claim
* Bound -- the volume is bound to a claim
* Released -- the claim has been deleted, but the resource is not yet reclaimed by the cluster
* Failed -- the volume has failed its automatic reclamation

![](https://github.com/caswebxyz/k8s/blob/main/PV2.jpg)
```
apiVersion: v1
kind: PersistentVolume
metadata:
  name: aws-pv1
  labels:
    type: aws-pv1
spec:
  storageClassName: gp2
  persistentVolumeReclaimPolicy: Retain
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  awsElasticBlockStore:
    volumeID: vol-02d74d612b1cab680
    fsType: ext4

---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: aws-pv2
  labels:
    type: aws-pv2
spec:
  storageClassName: gp2
  persistentVolumeReclaimPolicy: Retain
  capacity:
    storage: 2Gi
  accessModes:
    - ReadWriteOnce
  awsElasticBlockStore:
    volumeID: vol-025c68d944a20b0b3
    fsType: ext4

---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: aws-pv3
  labels:
    type: aws-pv3
spec:
  storageClassName: gp2
  persistentVolumeReclaimPolicy: Retain
  capacity:
    storage: 3Gi
  accessModes:
    - ReadWriteOnce
  awsElasticBlockStore:
    volumeID: vol-0fe3a20aab3769486
    fsType: ext4

---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: aws-pv4
  labels:
    type: aws-pv4
spec:
  storageClassName: gp2
  persistentVolumeReclaimPolicy: Retain
  capacity:
    storage: 4Gi
  accessModes:
    - ReadWriteOnce
  awsElasticBlockStore:
    volumeID: vol-0d6b446b7d3506e96
    fsType: ext4

---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: aws-pv5
  labels:
    type: aws-pv5
spec:
  storageClassName: gp2
  persistentVolumeReclaimPolicy: Retain
  capacity:
    storage: 5Gi
  accessModes:
    - ReadWriteOnce
  awsElasticBlockStore:
    volumeID: vol-05f6abccc2c6f643e
    fsType: ext4
```

![](https://github.com/caswebxyz/k8s/blob/main/PV3.jpg)

```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: task-pv-claim1
spec:
  storageClassName: gp2
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```
![](https://github.com/caswebxyz/k8s/blob/main/PV4.jpg)

Add Tag KubernetesCluster as casweb.xyz
```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: task-pv-claim2
spec:
  storageClassName: gp2
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 2Gi
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: task-pv-claim3
spec:
  storageClassName: gp2
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 3Gi
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: task-pv-claim4
spec:
  storageClassName: gp2
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 4Gi
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: task-pv-claim5
spec:
  storageClassName: gp2
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
```
```
 kubectl get pv
```
![](https://github.com/caswebxyz/k8s/blob/main/PV5.jpg)

![](https://github.com/caswebxyz/k8s/blob/main/PV6.jpg)
```
kubectl exec -it mongo-deployment-656cb76b5d-qlx4w -- /bin/sh
```
```
df -h
```
![](https://github.com/caswebxyz/k8s/blob/main/PV7.jpg)

To View all the storage classes
```
kubectl get storageclasses.storage.k8s.io
```
```
NAME                      PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
default                   kubernetes.io/aws-ebs   Delete          Immediate              false                  53m
gp2                       kubernetes.io/aws-ebs   Delete          Immediate              false                  53m
kops-ssd-1-17 (default)   kubernetes.io/aws-ebs   Delete          WaitForFirstConsumer   true                   53m
```