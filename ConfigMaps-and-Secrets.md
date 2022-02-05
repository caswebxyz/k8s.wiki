Configure a Pod to Use a ConfigMap
Many applications rely on configuration which is used during either application initialization or runtime. Most of the times there is a requirement to adjust values assigned to configuration parameters. ConfigMaps is the kubernetes way to inject application pods with configuration data. ConfigMaps allow you to decouple configuration artifacts from image content to keep containerized applications portable. This page provides a series of usage examples demonstrating how to create ConfigMaps and configure Pods using data stored in ConfigMaps

![](https://github.com/caswebxyz/k8s/blob/main/C1.png)

```
kops create cluster --name=casweb.xyz --state=s3://caswebxyz --zones=us-east-1a,us-east-1b,us-east-1c  --node-count=2 --node-size=t2.micro --master-size=t2.small --master-volume-size 20 --node-volume-size 10 --dns-zone=casweb.xyz --yes
```

ConfigMap is an object in Kubernetes used to data stored in Key Value format. 
Mainly used to separate out the configurations inform of ENV variables from PODS or Deployments or other configurations - to make container image portable
Also easy to manage or maintain - changes

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: myconfigmap
data:
  name: srinivas
  surname: c
```
```
kubectl get configmap myconfigmap -o yaml
```
https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/

```
apiVersion: v1
kind: Pod
metadata:
  name: myconfigmap-pod
spec:
  containers:
    - name: test-container
      image: busybox
      command: [ "/bin/sh", "-c", "env" ]
      env:
        - name: NAME_ENV
          valueFrom:
            configMapKeyRef:
              name: myconfigmap
              key: name
```