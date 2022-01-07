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
kubeadm init --pod-network-cidr 192.168.0.0/16 --kubernetes-version v1.23.1

```
```
kubeadm join 172.31.95.127:6443 --token j76nv0.duz93ulyslmfjous --discovery-token-ca-cert-hash sha256:50e0d355a80231f0860e84d915ee3a4b9443f8814d393feb47432b7865a750f6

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
```
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

![](https://github.com/caswebxyz/k8s/blob/main/m1.PNG)
![](https://github.com/caswebxyz/k8s/blob/main/m2.PNG)

```
kubectl get nodes -o wide
```

![](https://github.com/caswebxyz/k8s/blob/main/m3.PNG)

ON WORKER NODE:
```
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
```
kubeadm join 172.31.87.216:6443 --token dfwt46.pleij9rzo4n8ejid --discovery-token-ca-cert-hash sha256:6b65d78e1cc9c4422d3df225ae77e99b31f5f51d982459e527ef7e79076781be
```
`AGAIN ON THE MASTER NODE`

```
kubectl get nodes -o wide
```
![](https://github.com/caswebxyz/k8s/blob/main/m4.PNG)
![](https://github.com/caswebxyz/k8s/blob/main/W1.PNG)

Do this step if you are setting EFK stack
```
sudo apt update
sudo apt install nfs-kernel-server
sudo apt update
sudo apt install nfs-common
sudo systemctl restart nfs-kernel-server

```