Create 3 EC2 instance and install below script
```
#!/bin/bash
curl https://get.docker.com/ | bash

curl https://get.docker.com/ | bash
sudo apt-get update && sudo apt-get install -y apt-transport-https curl
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
cat <<EOF | sudo tee /etc/apt/sources.list.d/kubectlbernetes.list
deb https://apt.kubectlbernetes.io/ kubectlbernetes-xenial main
EOF
sudo swapoff -a
sudo apt-get update
sudo apt-get install -y kubectlbelet kubectlbeadm kubectlbectl
```
![](https://github.com/caswebxyz/k8s/blob/main/1.PNG)
![](https://github.com/caswebxyz/k8s/blob/main/2.PNG)