Create 3 EC2 instance and install below script
```
#!/bin/bash
curl https://get.docker.com/ | bash
sudo apt-get update && sudo apt-get install -y apt-transport-https curl
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
cat <<EOF | sudo tee /etc/apt/sources.list.d/kubernetes.list
deb https://apt.kubernetes.io/ kubernetes-xenial main
EOF
sudo swapoff -a
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
```
![](https://github.com/caswebxyz/k8s/blob/main/1.PNG)
![](https://github.com/caswebxyz/k8s/blob/main/2.PNG)
```
cat > /etc/docker/daemon.json
```
```
{
"exec-opts": ["native.cgroupdriver=systemd"]
}
```
```
 systemctl daemon-reload
 systemctl restart docker
 systemctl restart kubelet
```
![](https://github.com/caswebxyz/k8s/blob/main/6443.PNG)
```
curl https://docs.projectcalico.org/manifests/calico.yaml -O
```
```
kubectl apply -f calico.yaml
```
![](https://github.com/caswebxyz/k8s/blob/main/m1.PNG)
![](https://github.com/caswebxyz/k8s/blob/main/m2.PNG)

```
kubectl get nodes -o wide
```

![](https://github.com/caswebxyz/k8s/blob/main/m3.PNG)