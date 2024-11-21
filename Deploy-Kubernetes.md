# Setup
A multi-role local cluster will be established for the pi-mesh. This setup combines control plane and worker functionalities on all nodes, functioning as a decentralized Kubernetes cluster.

# Steps
## Install Dependencies
```bash
sudo apt install -y apt-transport-https ca-certificates curl
```
Install Docker (optional - might need to remove)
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
## Set up virtual IP (VIP)
`keepalived` ensures the VIP is active on one of the control plane nodes at all times. If the node hosting the VIP fails, it will move to another node.
1. Install `keepalived` On all control plane nodes
```bash
sudo apt install keepalived -y
```
2. Configure keepalived
## Initialize cluster
```bash
sudo nano /etc/keepalived/keepalived.conf
```
3. Use the following example configuration:
```bash
vrrp_instance VI_1 {
    state MASTER  # Set to BACKUP on other nodes
    interface eth0  # Replace with your network interface name
    virtual_router_id 51
    priority 100  # Use lower priority (e.g., 90) on other nodes
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass 1234
    }
    virtual_ipaddress {
        192.168.1.100  # Replace with your desired VIP
    }
}
```
4. Start keepalived
```bash
sudo systemctl enable keepalived
sudo systemctl start keepalived
```
5: Test the VIP
Run `ip addr` on the active node to verify the VIP is assigned.
Stop `keepalived` on the active node and ensure the VIP migrates to a backup node.
## Install k3s
1. Install k3s on the Master Node:
```bash
curl -sfL https://get.k3s.io | sh -s - server --node-external-ip=192.168.1.100 --disable traefik
```
* Flags:
   * node-external-ip: Assign the VIP as the external IP.
   * disable traefik: Disable the default ingress controller (optional).
2. Check Cluster Status
```bash
sudo k3s kubectl get nodes
```
3. Configure `kubectl` on Your System:
```bash
mkdir -p $HOME/.kube
sudo cp /etc/rancher/k3s/k3s.yaml $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```
Run `kubeadm init` with the necessary flags to configure a multi-role setup.
```bash
kubeadm init --control-plane-endpoint=192.168.1.100:6443 --pod-network-cidr=10.244.0.0/16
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