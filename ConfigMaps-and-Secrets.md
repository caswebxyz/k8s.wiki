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
