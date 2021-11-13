Welcome to the k8s wiki!

Create a KOPS Cluster ( prerequisites install kops and kubectl tools )

# root@ip-10-50-0-101:~# kops create cluster --name=casweb.xyz --state=s3://casweb.xyz --zones=us-east-1a,us-east-1b,us-east-1c  --node-count=2 --node-size=t2.micro --master-size=t2.small --master-volume-size 20 --node-volume-size 10 --dns-zone=casweb.xyz --yes

# root@ip-10-50-0-101:~# kops validate cluster

![ValidateCluster](https://github.com/caswebxyz/k8s/blob/main/1.jpg)

Using cluster from kubectl context: casweb.xyz

Note: Above Message says process set to casweb.xyz cluster, means all the pods or objects will be created in this cluster.