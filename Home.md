Welcome to the k8s wiki!

Create a KOPS Cluster ( prerequisites install kops and kubectl tools )

# root@ip-10-50-0-101:~# kops create cluster --name=casweb.xyz --state=s3://casweb.xyz --zones=us-east-1a,us-east-1b,us-east-1c  --node-count=2 --node-size=t2.micro --master-size=t2.small --master-volume-size 20 --node-volume-size 10 --dns-zone=casweb.xyz --yes

# root@ip-10-50-0-101:~# kops validate cluster
Using cluster from kubectl context: casweb.xyz

Validating cluster casweb.xyz

INSTANCE GROUPS
NAME                    ROLE    MACHINETYPE     MIN     MAX     SUBNETS
master-us-east-1a       Master  t2.small        1       1       us-east-1a
nodes-us-east-1a        Node    t2.micro        1       1       us-east-1a
nodes-us-east-1b        Node    t2.micro        1       1       us-east-1b
nodes-us-east-1c        Node    t2.micro        0       0       us-east-1c

NODE STATUS
NAME                            ROLE    READY
ip-172-20-36-74.ec2.internal    master  True
ip-172-20-48-55.ec2.internal    node    True
ip-172-20-66-24.ec2.internal    node    True

Your cluster casweb.xyz is ready

