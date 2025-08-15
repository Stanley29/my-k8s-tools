# 🛠️ Kubernetes Resource Plugin

This project demonstrates a custom shell script (`kubeplugin`) that retrieves CPU and memory usage for Kubernetes resources using `kubectl top`. It was tested on a local Kind cluster running inside WSL.

---

## 🚀 Setup Instructions

### 1. Install Kind


curl -Lo ./kind https://kind.sigs.k8s.io/dl/latest/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
### 2. Create a Cluster

kind create cluster

Verify with:


kubectl cluster-info --context kind-kind

## 🧪 Deploy Sample Pod

kubectl run nginx --image=nginx
kubectl get pods

Wait until the pod status is Running.

## 📊 Install Metrics Server

kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl patch deployment metrics-server -n kube-system \
  --type='json' -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'

Verify metrics:


kubectl top pods

## 🧩 Run the Plugin

/mnt/d/study/Prometheus/01_DevOps/05_week/my-k8s-tools/scripts/kubeplugin default pods

## 📄 Sample Output
Code
Resource, Namespace, Name, CPU, Memory
pods, default, nginx, 0m, 10Mi