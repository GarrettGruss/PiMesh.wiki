# Setup
A multi-role local cluster will be established for the pi-mesh. This setup combines control plane and worker functionalities on all nodes, functioning as a decentralized Kubernetes cluster.

# Steps
## Install Dependencies
```bash
sudo apt install -y apt-transport-https ca-certificates curl
```
Install Docker
```bash
TBD
```
## Disable Swap
```bash
sudo swapoff -a
sed -i '/ swap / s/^/#/' /etc/fstab
```
## Initialize cluster
Run `kubeadm init` with the necessary flags to configure a multi-role setup.
```bash
kubeadm init --control-plane-endpoint=<cluster-endpoint> --pod-network-cidr=<network-cidr>
```
Replace `<cluster-endpoint>` with a virtual IP or DNS name if using HA, and `<network-cidr>` with the CIDR block for the pod network (e.g., `192.168.0.0/16` for Calico).
## Configure kubectl
```bash
mkdir -p $HOME/.kube
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```
## Install a Pod Network
```bash
kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml
```
## Configure Additional Nodes
### Join the Nodes
```bash
kubeadm token create --print-join-command
```
Run the command on each additional node to join it to the cluster.
### Enable Control Plane on All Nodes
```bash
kubeadm init phase control-plane all --config=/etc/kubernetes/kubeadm-config.yaml
```
### Mark Nodes as Schedulable
```bash
kubectl taint nodes --all node-role.kubernetes.io/control-plane-
```
## Validate the Cluster
```bash
kubectl get nodes
```