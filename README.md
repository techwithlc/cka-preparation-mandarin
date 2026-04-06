# 🚀 CKA 備考筆記｜Certified Kubernetes Administrator

> 目標：**2026 年 7 月通過 CKA 考試** 🎯  
> 參考課程：[FreeCodeCamp - Kubernetes Fundamentals and Lab](https://youtu.be/jm2jBW462bU)  
> 環境：macOS (Apple Silicon) + Multipass Ubuntu VM

---

## 📅 備考計畫

| 月份 | 目標 |
|------|------|
| 4 月 | 環境建置、K8s 基礎架構、核心元件 |
| 5 月 | Workloads、Networking、Storage |
| 6 月 | Security、Troubleshooting、模擬考 |
| 7 月 | 衝刺複習 → **考試** 🏆 |

---

## 🖥️ 本地環境建置（macOS → Ubuntu VM）

CRI-O、kubeadm 這些只能跑在 Linux，macOS 用 **Multipass** 起 Ubuntu VM：

```bash
# 安裝 Multipass
arch -arm64 brew install --cask multipass

# 起一個 Ubuntu VM
multipass launch --name k8s-node --cpus 2 --memory 2G --disk 20G

# 進入 VM
multipass shell k8s-node
```

---

## ⚙️ Kubernetes Cluster 建置步驟

### Step 1｜載入 Kernel Modules

```bash
# 寫入設定（開機自動載入）
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

# 立刻載入
sudo modprobe overlay
sudo modprobe br_netfilter
```

| Module | 用途 |
|--------|------|
| `overlay` | 容器分層檔案系統 |
| `br_netfilter` | Pod 間橋接網路流量管控 |

---

### Step 2｜設定網路 sysctl 參數

```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sudo sysctl --system
```

| 參數 | 用途 |
|------|------|
| `bridge-nf-call-iptables` | Pod 流量經過 iptables 管控 |
| `ip_forward` | Node 間封包轉發 |

---

### Step 3｜關閉 Swap

```bash
# 立刻關閉
sudo swapoff -a

# 永久關閉（重開機不復活）
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
```

> ⚠️ K8s 要求關閉 swap，否則 kubelet 拒絕啟動

---

### Step 4｜加入 Kubernetes apt Repository

```bash
# 安裝前置工具
sudo apt-get install -y apt-transport-https ca-certificates curl gpg

# 下載 GPG 簽章金鑰
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.29/deb/Release.key \
  | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

# 加入 K8s apt 來源
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.29/deb/ /" \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list
```

---

### Step 5｜安裝 kubeadm、kubelet、kubectl

```bash
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo systemctl enable --now kubelet
```

---

### Step 6｜初始化 Control Plane

```bash
sudo kubeadm init --pod-network-cidr=10.244.0.0/16
```

> ⏳ 第一次會拉 images（kube-apiserver、etcd、coredns 等），需要 5-10 分鐘

---

### Step 7｜設定 kubeconfig

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

---

### Step 8｜移除 Control Plane Taint（單機 Lab 用）

```bash
kubectl taint nodes --all node-role.kubernetes.io/control-plane-
```

> 單機環境需要這步，讓 control-plane node 也能跑一般 Pod

---

### Step 9｜安裝 Flannel CNI

```bash
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```

---

### ✅ 確認 Cluster 正常

```bash
kubectl get nodes
# NAME       STATUS   ROLES           AGE   VERSION
# k8s-node   Ready    control-plane   Xm    v1.29.x
```

---

## 🐛 常見錯誤排查

| 錯誤 | 原因 | 解法 |
|------|------|------|
| `Unable to locate package kubelet` | 忘記 `apt update` | `sudo apt-get update` 後重裝 |
| `connection refused :8080` | kubeconfig 未設定 | 重跑 Step 7 |
| `connection refused :6443` | apiserver 還沒起來 | 等 1-2 分鐘，或查 `sudo crictl ps -a` |
| `NotReady` | CNI 未安裝 | 裝 Flannel（Step 9）|
| `CrashLoopBackOff` | 容器一直崩潰重啟 | `kubectl logs <pod> --previous` 查原因 |

---

## 📚 學習資源

- [Kubernetes 官方文件](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/) — 考試可查
- [FreeCodeCamp CKA 課程](https://youtu.be/jm2jBW462bU)
- 考試允許查：`kubernetes.io/docs` 和 `kubernetes.io/blog`

---

## 📝 考試資訊

- **考試時間**：2 小時
- **題型**：實作題（command line）
- **及格分數**：66 分
- **開書考**：可查 kubernetes.io

---

*Lawrence｜Cloud/SRE Engineer｜Dublin 🇮🇪*
# cka-preparation-mandarin
