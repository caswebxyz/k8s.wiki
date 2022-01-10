Welcome to the k8s wiki!


![](https://github.com/caswebxyz/k8s/blob/main/kubearch.PNG)


Install of all the softwares

```
java -version

apt install -y unzip

cd /usr/local/bin

curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

chmod 777 kubectl

wget https://github.com/ahmetb/kubectx/releases/download/v0.9.4/kubectx_v0.9.4_linux_x86_64.tar.gz

wget https://github.com/ahmetb/kubectx/releases/download/v0.9.4/kubens_v0.9.4_linux_x86_64.tar.gz

tar xzvf kubectx_v0.9.4_linux_x86_64.tar.gz

tar xzvf kubens_v0.9.4_linux_x86_64.tar.gz

```