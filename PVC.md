````
kops create cluster --name=casweb.xyz --state=s3://casweb.xyz --zones=us-east-1a,us-east-1b,us-east-1c  --node-count=2 --node-size=t2.micro --master-size=t2.small --master-volume-size 20 --node-volume-size 10 --dns-zone=casweb.xyz --yes
```
Storage
PV PVC
EBS RAW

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
emptyDir are volumes that get created empty when a Pod is created.
While a Pod is running its emptyDir exists. If a container in a Pod crashes the emptyDir content is unaffected. Deleting a Pod deletes all its emptyDirs.There are several ways a Pod can be deleted. Accidental and deliberate. All result in immediate emptyDir deletion. emptyDir are meant for temporary working disk space.
