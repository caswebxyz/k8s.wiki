```
kops create cluster --name=casweb.xyz --state=s3://casweb.xyz --zones=us-east-1a,us-east-1b,us-east-1c  --node-count=2 --node-size=t2.micro --master-size=t2.small --master-volume-size 20 --node-volume-size 10 --dns-zone=casweb.xyz --yes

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
kubectl create ns dev
```
namespace/dev created
```
kubectl create ns prod
```
namespace/prod created
