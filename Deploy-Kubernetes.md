# Setup
A multi-role local cluster will be established for the pi-mesh. This setup combines control plane and worker functionalities on all nodes, functioning as a decentralized Kubernetes cluster.

# Steps
## Install Dependencies
```bash
sudo apt install -y apt-transport-https ca-certificates curl
```
Install Docker
1. install packages
```bash
sudo apt install -y apt-transport-https ca-certificates curl software-properties-common
```
2. Add Docker's Official GPG Key
```bash
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```
3. Add Docker's Repository
```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/debian $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
4. Install Docker
```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io
```
5. Verify the Installation
```bash
docker --version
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