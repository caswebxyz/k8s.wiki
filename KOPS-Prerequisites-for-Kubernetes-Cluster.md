KOPS is a tool for deploying and managing Kubernetes cluster at Infra level - means how many masters or nodes to be there
ONLY Needed when there is a change in the Infra like adding a Node etc.

KUBECTL - used for deploying and Managing the Kubernetes operations

1. AWS Account Admin Rights
2. Ubuntu Management Server
3. Download and copy kops & kubectl at /usr/local/bin
4. Buy a domain in godaddy Rs 150
5. Generate SSH keypair
6. Use KOPS to Deploy a cluster with 1 master and 2 Nodes

![](https://github.com/caswebxyz/k8s/blob/main/A1.png)
![](https://github.com/caswebxyz/k8s/blob/main/A2.png)
![](https://github.com/caswebxyz/k8s/blob/main/A3.png)
![](https://github.com/caswebxyz/k8s/blob/main/A4.png)
![](https://github.com/caswebxyz/k8s/blob/main/A5.png)

```
ubuntu@ip-172-31-31-186:~$ sudo su -
root@ip-172-31-31-186:~#
```
```
apt update && apt install -y unzip jq
```
```
cd /usr/local/bin
```
```
wget https://github.com/kubernetes/kops/releases/download/v1.22.3/kops-linux-amd64
```
```
 mv kops-linux-amd64 kops
```
```
chmod 777 kops
```
```
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
```
```
chmod 777 kubectl
```
```
ssh-keygen
```
