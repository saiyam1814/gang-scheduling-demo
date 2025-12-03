# gang-scheduling-demo
This is for the gang scheduling demo for Kubernetes 1.35 alpha feature.

[Ubuntu Playground](https://labs.iximiuz.com/playgrounds/ubuntu-24-04)

## Install Docker

```
sudo apt-get update
sudo apt-get install -y curl gnupg2 ca-certificates lsb-release
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker "$USER"
newgrp docker
```

## Install Kubectl
```
curl -LO https://dl.k8s.io/release/v1.35.0-beta.0/bin/linux/amd64/kubectl
chmod +x kubectl
sudo mv kubectl /usr/local/bin/kubectl
```

## Install Kind

```
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.30.0/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
```

## Install GO

```
wget https://go.dev/dl/go1.25.3.linux-amd64.tar.gz
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.25.3.linux-amd64.tar.gz
echo 'export GOROOT=/usr/local/go' >> ~/.bashrc
echo 'export GOPATH=$HOME/go' >> ~/.bashrc
echo 'export PATH=$PATH:$GOROOT/bin:$GOPATH/bin' >> ~/.bashrc
source ~/.bashrc
```

## Build Kind image
```
mkdir -p $GOPATH/src/k8s.io
cd $GOPATH/src/k8s.io
git clone https://github.com/kubernetes/kubernetes.git
cd kubernetes
git checkout v1.35.0-beta.0
kind build node-image --image kindest/node:v1.35.0-beta.0
```

## Create Kind Cluster

```
kind create cluster --config kind-gang-demo.yaml

```

## Create Namespace 
```
kubectl create ns gang-demo
```

## Create Workload

```
kubectl apply -f workload.yaml
```

## Create pod
```
kubectl apply -f pod.yaml
```

## Edit pod spec to increate the request
