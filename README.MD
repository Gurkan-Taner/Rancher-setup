# Before starting

This repo is dedicated for person who want to install RKE2 Server and Rancher with Vagrant VM and UTM provider.
<br/>
If you want to setup another Debian or Ubuntu box with another provider, it is possible, but don't forget to change Vagrantfile and don't worry, it is the only change you need to do.

# Getting Started

For people who use UTM provider (my case) :
```console
vagrant up --provider=utm
```

If you have Virtualbox by default : 
```console
vagrant up
```

Once the VM is setup : 

```console
vagrant ssh
```

You are in the VM, now let's update apt package and install RKE2 server : 
```console
sudo su
apt update && sudo apt upgrade -y
apt install -y curl

curl -sfL https://get.rke2.io | sh -

systemctl enable rke2-server
systemctl start rke2-server

systemctl status rke2-server

# Copy kubectl binary and config to make it easy to use
cp /var/lib/rancher/rke2/bin/kubectl /usr/bin/kubectl
mkdir -p ~/.kube
cp /etc/rancher/rke2/rke2.yaml ~/.kube/config

# Wait Ready state
kubectl get nodes
NAME           STATUS   ROLES                       AGE   VERSION
masterdebian   Ready    control-plane,etcd,master   42m   v1.33.5+rke2r1


# Get the token if you want to setup agent later
cat /var/lib/rancher/rke2/server/node-token
```

Once RKE2 is ready to use, let's install Rancher with associated utilities.

```console
# Install Helm
cd && curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod +x get_helm.sh
./get_helm.sh

helm repo add rancher-stable https://releases.rancher.com/server-charts/stable
helm repo update

kubectl create namespace cattle-system

# Install cert-manager
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.13.0/cert-manager.crds.yaml
helm repo add jetstack https://charts.jetstack.io
helm repo update
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --version v1.13.0

# Waiting to cert-manager setup
kubectl rollout status deployment/cert-manager -n cert-manager --timeout=5m

# Install Rancher, here you can set whatever hostname you want
helm install rancher rancher-stable/rancher \
  --namespace cattle-system \
  --set hostname=masterubuntu.local \
  --set replicas=1

# Waiting Rancher setup
kubectl rollout status deployment/rancher -n cattle-system --timeout=10m

# Get Rancher secret
kubectl get secret --namespace cattle-system bootstrap-secret -o jsonpath={.data.bootstrapPassword} | base64 -d
```

Once everything is installed successfully, go into your host machine and modify your /etc/hosts file : 
```console
192.168.x.x masterubuntu.local
```

Go to https://masterubuntu.local and congrats ! 
