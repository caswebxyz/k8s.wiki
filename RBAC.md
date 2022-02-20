```
kops create cluster --name=casweb.xyz --state=s3://caswebxyz --zones=us-east-1a,us-east-1b,us-east-1c  --node-count=2 --node-size=t2.micro --master-size=t2.small --master-volume-size 20 --node-volume-size 10 --dns-zone=casweb.xyz --yes

```
We can assign following to per Namespace
*  Access to User & Service accounts
*  Resource Limits - CPU and Memory
*  Config Maps
*  Secrets

Kubernetes doesnot have default authentication options. we can achieve this using certificates.

We will go through mainly
* Namespaces
* Users
* Roles & Cluster Roles
* Role Binding & Cluster Role Binding
* Service accounts

```
kubectl api-resources
kubectl api-resources | grep -i true
```

**Create 2 namespaces - Dev and Prod**
```
kubectl create ns development
```

```
kubectl create ns production
```
Next Step to get Key and cert from AWS S3 Bucket -> PKI public key infrastructure
![](https://github.com/caswebxyz/k8s/blob/main/pki_issued_ca_crt_download.JPG)


