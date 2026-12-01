#!/bin/bash
set -euo pipefail

K8S_MINOR="v1.33"

echo "Step 0: Pre-flight checks"
CPUS=$(nproc)
MEM_MB=$(free -m | awk '/^Mem:/{print $2}')
echo "CPUs: $CPUS | Memory: ${MEM_MB} MB"
if [ "$CPUS" -lt 2 ] || [ "$MEM_MB" -lt 1700 ]; then
  echo "ERROR: kubeadm needs at least 2 vCPUs and ~2 GB RAM. Use a t3.medium or larger."
  exit 1
fi

echo "Step 1: Install kubelet, kubeadm, and kubectl (${K8S_MINOR})"

sudo mkdir -p /etc/apt/keyrings
sudo apt-get update -y
sudo apt-get install -y apt-transport-https ca-certificates curl gpg lsb-release

# Kubernetes repo
curl -fsSL "https://pkgs.k8s.io/core:/stable:/${K8S_MINOR}/deb/Release.key" \
  | sudo gpg --dearmor --yes -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/${K8S_MINOR}/deb/ /" \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update -y
# Installs the latest available patch of the chosen minor version
sudo apt-get install -y kubelet kubeadm kubectl vim git wget
sudo apt-mark hold kubelet kubeadm kubectl

echo "Step 2: Swap off and kernel modules setup"
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
sudo swapoff -a
sudo modprobe overlay
sudo modprobe br_netfilter

cat <<EOF | sudo tee /etc/modules-load.d/containerd.conf
overlay
br_netfilter
EOF

cat <<EOF | sudo tee /etc/sysctl.d/kubernetes.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF

sudo sysctl --system

echo "Step 3: Install and configure containerd"

if ! command -v containerd &> /dev/null; then
  echo "containerd not found, installing..."

  curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
    | sudo gpg --dearmor --yes -o /etc/apt/keyrings/docker-archive-keyring.gpg

  echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" \
    | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

  sudo apt-get update -y
  sudo DEBIAN_FRONTEND=noninteractive apt-get install -y \
    -o Dpkg::Options::="--force-confold" \
    --allow-downgrades --allow-change-held-packages containerd.io
else
  echo "containerd is already installed, skipping installation."
fi

sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml > /dev/null
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml

sudo systemctl restart containerd
sudo systemctl enable containerd
sudo systemctl enable kubelet

echo "Step 4: Pull Kubernetes images and initialize the cluster"

sudo kubeadm config images pull --cri-socket unix:///run/containerd/containerd.sock

sudo kubeadm init \
  --pod-network-cidr=10.244.0.0/16 \
  --cri-socket unix:///run/containerd/containerd.sock

# Set up kubeconfig for the current user
mkdir -p "$HOME/.kube"
sudo cp -f /etc/kubernetes/admin.conf "$HOME/.kube/config"
sudo chown "$(id -u):$(id -g)" "$HOME/.kube/config"
export KUBECONFIG="$HOME/.kube/config"

echo "Step 5: Apply Flannel network"

kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml

# Single-node cluster: allow pods to run on the control-plane node
kubectl taint nodes --all node-role.kubernetes.io/control-plane:NoSchedule- || true

echo "Waiting for the node to become Ready..."
kubectl wait --for=condition=Ready node --all --timeout=300s || true

kubectl get nodes
echo "Kubernetes cluster setup is complete!"
