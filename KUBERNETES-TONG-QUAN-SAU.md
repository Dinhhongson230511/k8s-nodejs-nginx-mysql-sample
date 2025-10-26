# Kubernetes Tổng Quan Sâu - Architecture Deep Dive

## 📚 Mục Lục
1. [Kubernetes Architecture Overview](#kubernetes-architecture-overview)
2. [Control Plane Deep Dive](#control-plane-deep-dive)
3. [Worker Node Deep Dive](#worker-node-deep-dive)
4. [Networking Architecture](#networking-architecture)
5. [Storage Architecture](#storage-architecture)
6. [Security Architecture](#security-architecture)
7. [Scheduling và Resource Management](#scheduling-và-resource-management)
8. [Kết hợp với Project Thực Tế](#kết-hợp-với-project-thực-tế)

---

## 🏗️ Kubernetes Architecture Overview

### Tổng quan kiến trúc
```
┌─────────────────────────────────────────────────────────────┐
│                    KUBERNETES CLUSTER                       │
├─────────────────────────────────────────────────────────────┤
│  🧠 CONTROL PLANE (Master Nodes)                           │
│  ┌─────────────┬─────────────┬─────────────┬─────────────┐  │
│  │ API Server  │    etcd     │ Controller  │  Scheduler  │  │
│  │             │             │  Manager    │             │  │
│  └─────────────┴─────────────┴─────────────┴─────────────┘  │
├─────────────────────────────────────────────────────────────┤
│  💪 WORKER NODES (Compute Nodes)                           │
│  ┌─────────────────────────────────────────────────────────┐│
│  │ Node 1          │ Node 2          │ Node 3              ││
│  │ ┌─────────────┐ │ ┌─────────────┐ │ ┌─────────────┐     ││
│  │ │   kubelet   │ │ │   kubelet   │ │ │   kubelet   │     ││
│  │ │ kube-proxy  │ │ │ kube-proxy  │ │ │ kube-proxy  │     ││
│  │ │   runtime   │ │ │   runtime   │ │ │   runtime   │     ││
│  │ │             │ │ │             │ │ │             │     ││
│  │ │   PODS      │ │ │   PODS      │ │ │   PODS      │     ││
│  │ └─────────────┘ │ └─────────────┘ │ └─────────────┘     ││
│  └─────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────┘
```

**Luồng hoạt động cơ bản:**
1. **User** → `kubectl apply` → **API Server**
2. **API Server** → lưu vào **etcd** → thông báo **Controllers**
3. **Controllers** → phát hiện thay đổi → tạo **Pods**
4. **Scheduler** → chọn **Node** phù hợp → gán **Pod**
5. **kubelet** → nhận thông báo → tạo **Container**

---

## 🧠 Control Plane Deep Dive

### 1. kube-apiserver - "Cổng vào duy nhất"
```yaml
# API Server là trung tâm giao tiếp
# Mọi thành phần đều phải qua API Server

┌─────────────┐    HTTP/gRPC    ┌─────────────┐
│   kubectl   │ ──────────────→ │ API Server  │
└─────────────┘                 └─────────────┘
┌─────────────┐    HTTP/gRPC    ┌─────────────┐
│  kubelet    │ ←──────────────→ │ API Server  │
└─────────────┘                 └─────────────┘
┌─────────────┐    HTTP/gRPC    ┌─────────────┐
│ Controller  │ ←──────────────→ │ API Server  │
└─────────────┘                 └─────────────┘
```

**Chức năng chi tiết:**
- **Authentication**: Xác thực user/service account
- **Authorization**: Kiểm tra quyền (RBAC)
- **Admission Control**: Validate/mutate requests
- **API Versioning**: Quản lý nhiều phiên bản API
- **Watch API**: Theo dõi thay đổi real-time

**Ví dụ API call:**
```bash
# Tạo Deployment
POST /apis/apps/v1/namespaces/nodejs-app/deployments
{
  "apiVersion": "apps/v1",
  "kind": "Deployment",
  "metadata": {"name": "mysql-deployment"},
  "spec": {...}
}

# Watch Pods
GET /api/v1/namespaces/nodejs-app/pods?watch=true
# → Stream of events: ADDED, MODIFIED, DELETED
```

### 2. etcd - "Bộ não lưu trữ"
```yaml
# etcd = Distributed key-value store
# Lưu trữ toàn bộ cluster state

Key Structure:
/registry/deployments/nodejs-app/mysql-deployment
/registry/pods/nodejs-app/mysql-deployment-abc123
/registry/services/nodejs-app/mysql-service
/registry/secrets/nodejs-app/mysql-secret
```

**Đặc điểm quan trọng:**
- **Consistency**: Strong consistency (CP trong CAP theorem)
- **RAFT Algorithm**: Leader election, log replication
- **Watch**: Thông báo thay đổi real-time
- **Backup**: Cần backup thường xuyên (cluster state)

**etcd trong project của chúng ta:**
```bash
# Khi bạn chạy: kubectl apply -f mysql-deployment.yaml
# etcd lưu:
{
  "key": "/registry/deployments/nodejs-app/mysql-deployment",
  "value": {
    "apiVersion": "apps/v1",
    "kind": "Deployment",
    "spec": {"replicas": 1, ...},
    "status": {"readyReplicas": 1, ...}
  }
}
```

### 3. kube-controller-manager - "Người giám sát"
```yaml
# Chứa nhiều controllers, mỗi controller quản lý 1 loại resource

Controllers bao gồm:
├── Deployment Controller    # Quản lý Deployments
├── ReplicaSet Controller   # Quản lý ReplicaSets  
├── Service Controller      # Quản lý Services
├── Endpoint Controller     # Quản lý Endpoints
├── Namespace Controller    # Quản lý Namespaces
├── PV Controller          # Quản lý PersistentVolumes
└── Node Controller        # Quản lý Nodes
```

**Control Loop Pattern:**
```go
// Pseudo code của Deployment Controller
for {
    // 1. Observe - Quan sát trạng thái hiện tại
    currentReplicas := getCurrentPodCount("mysql-deployment")
    desiredReplicas := getDesiredReplicas("mysql-deployment") // từ etcd
    
    // 2. Analyze - So sánh với mong muốn
    if currentReplicas < desiredReplicas {
        // 3. Act - Hành động để đạt mong muốn
        createPod("mysql-deployment")
    } else if currentReplicas > desiredReplicas {
        deletePod("mysql-deployment")
    }
    
    // 4. Sleep và lặp lại
    sleep(30 * time.Second)
}
```

**Ví dụ thực tế với MySQL Deployment:**
```yaml
# Bạn tạo Deployment với replicas: 1
# Deployment Controller:
1. Tạo ReplicaSet với replicas: 1
2. ReplicaSet Controller tạo 1 Pod
3. Pod chạy MySQL container
4. Nếu Pod bị xóa → Controller tạo Pod mới
5. Nếu bạn scale replicas: 3 → Controller tạo thêm 2 Pod
```

### 4. kube-scheduler - "Người phân công"
```yaml
# Scheduler quyết định Pod chạy ở Node nào

Scheduling Process:
1. Filtering (Lọc)    # Loại bỏ Node không phù hợp
2. Scoring (Chấm điểm) # Xếp hạng Node còn lại  
3. Binding (Gán)      # Gán Pod vào Node tốt nhất
```

**Filtering Predicates:**
```yaml
# Node phải thỏa mãn:
- NodeResourcesFit      # Đủ CPU/Memory
- NodeAffinity         # Node selector/affinity
- PodAffinity          # Pod affinity/anti-affinity  
- VolumeBinding        # Volume có thể mount được
- Taints/Tolerations   # Node taints vs Pod tolerations
```

**Scoring Functions:**
```yaml
# Chấm điểm Node (0-100):
- NodeResourcesFit     # Node có nhiều resource free → điểm cao
- BalancedAllocation   # Cân bằng CPU/Memory usage
- ImageLocality        # Node đã có image → điểm cao
- InterPodAffinity     # Gần Pod liên quan → điểm cao
```

**Ví dụ scheduling MySQL Pod:**
```yaml
# MySQL Pod cần: 512Mi memory, 0.5 CPU, PVC
# Node1: 2Gi memory free, 1 CPU free, có PV → Score: 85
# Node2: 1Gi memory free, 0.3 CPU free, không PV → Score: 20  
# Node3: 4Gi memory free, 2 CPU free, có PV → Score: 95
# → Chọn Node3
```

---

## 💪 Worker Node Deep Dive

### 1. kubelet - "Agent trên Node"
```yaml
# kubelet = "Quản lý nhà" trên mỗi Node
# Nhiệm vụ chính:

┌─────────────────────────────────────────┐
│              KUBELET                    │
├─────────────────────────────────────────┤
│ • Pod Lifecycle Management              │
│ • Container Runtime Interface (CRI)     │  
│ • Volume Management                     │
│ • Node Status Reporting                 │
│ • Health Checks (Probes)               │
│ • Resource Monitoring                   │
└─────────────────────────────────────────┘
```

**Pod Lifecycle Management:**
```yaml
# Kubelet nhận PodSpec từ API Server
# Thực hiện các bước:

1. Pull Image        # Tải Docker image
2. Create Container  # Tạo container từ image
3. Start Container   # Khởi động container
4. Monitor Health    # Chạy liveness/readiness probes
5. Restart if needed # Restart nếu container die
6. Report Status     # Báo cáo trạng thái lên API Server
```

**Container Runtime Interface (CRI):**
```yaml
# kubelet không tạo container trực tiếp
# Gọi Container Runtime qua CRI

kubelet → CRI → Container Runtime (Docker/containerd/CRI-O)
                        ↓
                   Linux Containers
```

### 2. kube-proxy - "Quản lý mạng"
```yaml
# kube-proxy quản lý Service networking trên mỗi Node

Modes:
├── iptables mode (default)  # Dùng iptables rules
├── ipvs mode               # Dùng IPVS (hiệu suất cao hơn)
└── userspace mode          # Legacy, ít dùng
```

**iptables mode hoạt động:**
```bash
# Khi tạo Service mysql-service:
# kube-proxy tạo iptables rules trên mỗi Node:

# Rule 1: Intercept traffic đến Service IP
-A KUBE-SERVICES -d 10.96.1.100/32 -p tcp --dport 3306 -j KUBE-SVC-MYSQL

# Rule 2: Load balance đến Pod IPs  
-A KUBE-SVC-MYSQL -m statistic --mode random --probability 0.5 -j KUBE-SEP-POD1
-A KUBE-SVC-MYSQL -j KUBE-SEP-POD2

# Rule 3: DNAT đến Pod IP
-A KUBE-SEP-POD1 -p tcp -j DNAT --to-destination 10.244.1.5:3306
-A KUBE-SEP-POD2 -p tcp -j DNAT --to-destination 10.244.1.6:3306
```

**Traffic Flow với Service:**
```yaml
# Client Pod gọi mysql-service:3306
1. DNS resolve: mysql-service → 10.96.1.100
2. Packet gửi đến 10.96.1.100:3306
3. iptables rule intercept packet
4. Random load balance: 50% → Pod1, 50% → Pod2
5. DNAT: 10.96.1.100:3306 → 10.244.1.5:3306
6. Packet đến MySQL Pod
7. Response quay lại theo route ngược
```

### 3. Container Runtime
```yaml
# Container Runtime chạy containers thực tế

Popular Runtimes:
├── containerd (CNCF, default trong nhiều distro)
├── Docker Engine (qua dockershim, deprecated)  
├── CRI-O (Red Hat)
└── gVisor (Google, security-focused)
```

**Container Lifecycle:**
```yaml
# Runtime nhận request từ kubelet:
1. Pull Image     # docker pull mysql:8.0
2. Create Container # docker create --name mysql-xxx mysql:8.0
3. Start Container  # docker start mysql-xxx  
4. Monitor         # docker stats, docker logs
5. Stop Container  # docker stop mysql-xxx
6. Remove Container # docker rm mysql-xxx
```

---

## 🌐 Networking Architecture

### 1. Cluster Networking Model
```yaml
# Kubernetes Networking Requirements:
1. Pod-to-Pod communication (without NAT)
2. Node-to-Pod communication  
3. Pod-to-Service communication
4. External-to-Service communication
```

**Network Namespaces:**
```yaml
# Mỗi Pod có network namespace riêng
Pod1 (netns1): eth0 → 10.244.1.5/24
Pod2 (netns2): eth0 → 10.244.1.6/24  
Pod3 (netns3): eth0 → 10.244.2.10/24

# Containers trong cùng Pod share network namespace
MySQL Container + Sidecar Container → cùng IP 10.244.1.5
```

### 2. CNI (Container Network Interface)
```yaml
# CNI Plugins cung cấp Pod networking:

Popular CNI:
├── Flannel    # Simple overlay network
├── Calico     # L3 networking + Network Policies
├── Weave      # Mesh networking
├── Cilium     # eBPF-based, advanced features
└── AWS VPC CNI # AWS-specific
```

**CNI Workflow:**
```yaml
1. kubelet tạo Pod
2. kubelet gọi CNI plugin
3. CNI plugin:
   - Tạo network namespace
   - Tạo veth pair
   - Assign IP address
   - Setup routing
4. Pod có network connectivity
```

### 3. Service Networking Deep Dive
```yaml
# Service Types và cách hoạt động:

ClusterIP Service:
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│    Pod A    │───→│   Service   │───→│   Pod B     │
│10.244.1.5   │    │10.96.1.100  │    │10.244.2.10  │
└─────────────┘    └─────────────┘    └─────────────┘
                          │
                    iptables rules
                    kube-proxy
```

**NodePort Service:**
```yaml
# NodePort = ClusterIP + External Access
External Client → Node IP:30080 → Service IP:80 → Pod IP:80

# iptables rules:
-A KUBE-NODEPORTS -p tcp --dport 30080 -j KUBE-SVC-NGINX
-A KUBE-SVC-NGINX -j KUBE-SEP-POD1  # → 10.244.1.5:80
```

**LoadBalancer Service:**
```yaml
# LoadBalancer = NodePort + Cloud LB
Internet → Cloud LB → Node IP:30080 → Service IP:80 → Pod IP:80

# AWS Example:
External LB (ELB) → EC2 Nodes:30080 → nginx Pods:80
```

---

## 💾 Storage Architecture

### 1. Volume Types Hierarchy
```yaml
# Volume Types từ tạm thời đến bền vững:

Ephemeral Volumes:
├── emptyDir        # Tồn tại cùng Pod lifecycle
└── configMap/secret # Mount config/secrets

Persistent Volumes:  
├── hostPath        # Local node storage
├── nfs            # Network File System
├── cephfs         # Ceph distributed storage
├── awsElasticBlockStore # AWS EBS
└── gcePersistentDisk    # GCP Persistent Disk
```

### 2. Storage Classes
```yaml
# StorageClass = "Template" để tạo PV tự động
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: kubernetes.io/aws-ebs  # Cloud provider
parameters:
  type: gp3              # EBS volume type
  iops: "3000"          # IOPS
  encrypted: "true"      # Encryption
reclaimPolicy: Delete   # Xóa PV khi PVC bị xóa
volumeBindingMode: WaitForFirstConsumer  # Chờ Pod schedule
```

### 3. Dynamic Provisioning
```yaml
# Workflow tạo storage tự động:

1. User tạo PVC với storageClassName: fast-ssd
2. PVC Controller thấy không có PV phù hợp
3. Controller gọi Provisioner (aws-ebs)
4. Provisioner tạo EBS volume trên AWS
5. Controller tạo PV mapping với EBS volume
6. Bind PVC với PV mới tạo
7. Pod mount PVC → access EBS volume
```

**Ví dụ với MySQL trong project:**
```yaml
# PVC yêu cầu storage
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pvc
spec:
  storageClassName: gp2    # AWS EBS gp2
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 20Gi

# Kết quả:
# → AWS tạo EBS volume 20GB
# → K8s tạo PV mapping với EBS
# → MySQL Pod mount và sử dụng
```

---

## 🔐 Security Architecture

### 1. Authentication & Authorization
```yaml
# Authentication (Ai đang truy cập?)
Methods:
├── X.509 Certificates    # Client certificates
├── Service Account Tokens # Pod authentication  
├── OIDC Tokens          # External identity providers
└── Webhook              # Custom authentication

# Authorization (Được phép làm gì?)
Modes:
├── RBAC (Role-Based)    # Phổ biến nhất
├── ABAC (Attribute-Based) # Phức tạp hơn
├── Webhook              # Custom authorization
└── AlwaysAllow/Deny     # Testing only
```

### 2. RBAC Deep Dive
```yaml
# RBAC Components:
Role/ClusterRole → Permissions (verbs + resources)
RoleBinding/ClusterRoleBinding → User/Group + Role

# Ví dụ: Developer role
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: nodejs-app
  name: developer
rules:
- apiGroups: [""]           # Core API group
  resources: ["pods", "services", "configmaps"]
  verbs: ["get", "list", "create", "update", "delete"]
- apiGroups: ["apps"]       # apps API group  
  resources: ["deployments"]
  verbs: ["get", "list", "create", "update"]

---
# Bind role với user
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: developer-binding
  namespace: nodejs-app
subjects:
- kind: User
  name: john@company.com
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: developer
  apiGroup: rbac.authorization.k8s.io
```

### 3. Pod Security
```yaml
# Pod Security Standards (PSS):
├── Privileged   # Không hạn chế (dangerous)
├── Baseline     # Hạn chế cơ bản
└── Restricted   # Hạn chế nghiêm ngặt (recommended)

# Pod Security Context
securityContext:
  runAsNonRoot: true        # Không chạy root
  runAsUser: 1000          # User ID
  runAsGroup: 1000         # Group ID  
  fsGroup: 1000            # File system group
  seccompProfile:          # Seccomp profile
    type: RuntimeDefault
  capabilities:            # Linux capabilities
    drop: ["ALL"]
    add: ["NET_BIND_SERVICE"]
```

### 4. Network Security
```yaml
# Network Policies = Firewall cho Pods
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: mysql-netpol
  namespace: nodejs-app
spec:
  podSelector:             # Áp dụng cho Pod nào
    matchLabels:
      app: mysql
  policyTypes: ["Ingress", "Egress"]
  
  ingress:                 # Traffic vào
  - from:                  # Chỉ cho phép từ:
    - podSelector:         # Pod có label app=nodejs
        matchLabels:
          app: nodejs
    ports:                 # Chỉ port 3306
    - protocol: TCP
      port: 3306
      
  egress:                  # Traffic ra
  - to: []                 # Chặn tất cả traffic ra ngoài
    ports: []
```

---

## ⚖️ Scheduling và Resource Management

### 1. Resource Requests vs Limits
```yaml
# Resource Model trong K8s:
resources:
  requests:              # "Đặt chỗ" - Minimum guarantee
    memory: "256Mi"      # Scheduler dùng để chọn Node
    cpu: "250m"          # 0.25 CPU core
  limits:                # "Giới hạn" - Maximum allowed  
    memory: "512Mi"      # OOMKilled nếu vượt
    cpu: "500m"          # CPU throttling nếu vượt
```

**QoS Classes:**
```yaml
# K8s tự động gán QoS class dựa trên requests/limits:

1. Guaranteed (Cao nhất):
   - requests = limits cho tất cả containers
   - Ít bị evict nhất

2. Burstable (Trung bình):  
   - Có requests nhưng requests < limits
   - Hoặc chỉ có 1 trong 2

3. BestEffort (Thấp nhất):
   - Không có requests và limits
   - Bị evict đầu tiên khi Node thiếu resource
```

### 2. Node Affinity & Anti-Affinity
```yaml
# Node Affinity = "Ưu tiên Node nào"
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:  # PHẢI thỏa mãn
      nodeSelectorTerms:
      - matchExpressions:
        - key: kubernetes.io/arch
          operator: In
          values: ["amd64"]        # Chỉ chạy trên Node amd64
        - key: node-type
          operator: In  
          values: ["compute"]      # Node có label node-type=compute
          
    preferredDuringSchedulingIgnoredDuringExecution: # ƯU TIÊN
    - weight: 100                  # Trọng số (1-100)
      preference:
        matchExpressions:
        - key: zone
          operator: In
          values: ["us-west-1a"]   # Ưu tiên zone us-west-1a
```

### 3. Pod Affinity & Anti-Affinity
```yaml
# Pod Affinity = "Gần Pod nào"
# Pod Anti-Affinity = "Tránh xa Pod nào"

affinity:
  podAffinity:             # Muốn gần Pod khác
    requiredDuringSchedulingIgnoredDuringExecution:
    - labelSelector:
        matchLabels:
          app: redis         # Gần Pod redis (cùng Node/Zone)
      topologyKey: kubernetes.io/hostname  # Cùng Node
      
  podAntiAffinity:         # Muốn tránh xa Pod khác  
    preferredDuringSchedulingIgnoredDuringExecution:
    - weight: 100
      podAffinityTerm:
        labelSelector:
          matchLabels:
            app: mysql       # Tránh xa Pod mysql khác
        topologyKey: kubernetes.io/hostname  # Khác Node
```

**Ví dụ thực tế:**
```yaml
# MySQL Deployment với Anti-Affinity
spec:
  replicas: 3
  template:
    spec:
      affinity:
        podAntiAffinity:   # 3 MySQL Pod chạy trên 3 Node khác nhau
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchLabels:
                app: mysql
            topologyKey: kubernetes.io/hostname
```

### 4. Taints và Tolerations
```yaml
# Taints = "Nhãn cấm" trên Node
# Tolerations = "Giấy phép" của Pod

# Taint Node (chỉ Pod có toleration mới schedule được)
kubectl taint nodes node1 key=value:NoSchedule
kubectl taint nodes node2 gpu=true:NoExecute

# Pod Tolerations
tolerations:
- key: "key"
  operator: "Equal"
  value: "value"  
  effect: "NoSchedule"        # Cho phép schedule
- key: "gpu"
  operator: "Equal"
  value: "true"
  effect: "NoExecute"         # Cho phép chạy
  tolerationSeconds: 3600     # Chạy tối đa 1h nếu taint được thêm
```

**Use Cases:**
```yaml
# 1. Dedicated Nodes
kubectl taint nodes gpu-node1 dedicated=gpu:NoSchedule
# Chỉ Pod có toleration dedicated=gpu mới chạy được

# 2. Node Maintenance  
kubectl taint nodes node1 maintenance=true:NoExecute
# Evict tất cả Pod không có toleration

# 3. Special Hardware
kubectl taint nodes ssd-node disk=ssd:NoSchedule  
# Chỉ Pod cần SSD mới chạy trên node này
```

---

## 🔗 Kết hợp với Project Thực Tế

### 1. Luồng Deploy Complete
```yaml
# Khi bạn chạy: kubectl apply -f k8s/

Step 1: API Server nhận requests
├── 00-namespace.yaml → Tạo namespace "nodejs-app"
├── 01-secret-configmap.yaml → Tạo Secret + ConfigMap  
├── 02-mysql-pvc.yaml → Tạo PVC (chờ binding)
├── 03-mysql-deployment.yaml → Tạo Deployment
├── 04-mysql-service.yaml → Tạo Service
├── 05-node-deployment.yaml → Tạo Node.js Deployment
├── 06-node-service.yaml → Tạo Node.js Service
├── 07-nginx-configmap.yaml → Tạo Nginx ConfigMap
├── 08-nginx-deployment.yaml → Tạo Nginx Deployment
└── 09-nginx-service.yaml → Tạo Nginx Service (NodePort)

Step 2: Controllers xử lý
├── Deployment Controller → Tạo ReplicaSets
├── ReplicaSet Controller → Tạo Pods
├── Service Controller → Tạo Endpoints
├── PV Controller → Bind PVC với PV
└── Endpoint Controller → Update Service endpoints

Step 3: Scheduler phân bổ Pods
├── MySQL Pod → Node có storage phù hợp
├── Node.js Pods → Load balance across Nodes  
└── Nginx Pod → Node có resource available

Step 4: kubelet trên các Node
├── Pull images (mysql:8.0, node:18-alpine, nginx:alpine)
├── Create containers với env vars từ Secrets/ConfigMaps
├── Mount volumes (PVC cho MySQL, ConfigMap cho Nginx)
├── Start containers và monitor health
└── Report status về API Server

Step 5: kube-proxy setup networking
├── Tạo iptables rules cho Services
├── Load balance traffic giữa Pod replicas
└── Enable NodePort access cho Nginx Service
```

### 2. Traffic Flow Analysis
```yaml
# User request: http://localhost:30080/api/users

1. Browser → Node IP:30080 (NodePort)
   iptables: DNAT 30080 → nginx-service ClusterIP:80

2. nginx-service:80 → nginx Pod:80  
   kube-proxy load balance đến nginx Pod IP

3. Nginx container nhận request
   nginx.conf: proxy_pass http://node-service:3000

4. node-service:3000 → node.js Pod:3000
   kube-proxy load balance giữa 2 node.js Pods

5. Node.js container xử lý /api/users
   Kết nối MySQL: mysql-service:3306

6. mysql-service:3306 → mysql Pod:3306
   Direct connection đến MySQL Pod

7. MySQL trả data → Node.js → Nginx → User
```

### 3. Failure Scenarios & Recovery
```yaml
# Scenario 1: MySQL Pod bị crash
1. kubelet phát hiện container exit
2. kubelet restart container (restartPolicy: Always)
3. Nếu restart fail → kubelet tạo Pod mới
4. Deployment Controller đảm bảo 1 replica running
5. Data vẫn còn vì PersistentVolume

# Scenario 2: Node.js Pod bị xóa
1. ReplicaSet Controller phát hiện thiếu Pod
2. Tạo Pod mới để đạt replicas: 2
3. Scheduler chọn Node phù hợp
4. kubelet tạo container mới
5. Service tự động route traffic đến Pod mới

# Scenario 3: Node bị down
1. Node Controller phát hiện Node NotReady
2. Pods trên Node đó được mark Terminating
3. Scheduler tạo Pods mới trên Node khác
4. PVC được mount vào Pod mới (nếu storage support)
5. Service endpoints được update tự động

# Scenario 4: etcd corruption
1. Cluster state bị mất
2. Cần restore từ etcd backup
3. Tất cả Pods/Services được recreate từ backup
4. → Tầm quan trọng của etcd backup!
```

### 4. Monitoring & Observability
```yaml
# Metrics Collection
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   kubelet   │───→│ Prometheus  │───→│  Grafana    │
│  (metrics)  │    │  (storage)  │    │ (dashboard) │
└─────────────┘    └─────────────┘    └─────────────┘
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│kube-proxy   │───→│   Alerts    │───→│ PagerDuty   │
│ (metrics)   │    │ (rules)     │    │(notification)│
└─────────────┘    └─────────────┘    └─────────────┘

# Key Metrics để monitor:
Node Level:
├── CPU/Memory utilization
├── Disk I/O và space
├── Network traffic
└── Pod count per Node

Pod Level:  
├── Container CPU/Memory usage
├── Restart count
├── Ready/Not Ready status
└── Resource requests vs actual usage

Application Level:
├── HTTP request rate/latency
├── Database connection pool
├── Error rate
└── Business metrics
```

### 5. Scaling Strategies
```yaml
# Horizontal Pod Autoscaler (HPA)
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: nodejs-hpa
  namespace: nodejs-app
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: node-deployment
  minReplicas: 2              # Tối thiểu 2 Pods
  maxReplicas: 10             # Tối đa 10 Pods
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70  # Scale khi CPU > 70%
  - type: Resource  
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80  # Scale khi Memory > 80%

# Vertical Pod Autoscaler (VPA) - Tự động adjust requests/limits
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: mysql-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: mysql-deployment
  updatePolicy:
    updateMode: "Auto"        # Tự động update Pod
  resourcePolicy:
    containerPolicies:
    - containerName: mysql
      maxAllowed:             # Giới hạn tối đa
        cpu: 2
        memory: 4Gi
      minAllowed:             # Giới hạn tối thiểu
        cpu: 100m
        memory: 128Mi
```

### 6. Security Best Practices trong Project
```yaml
# 1. Service Account cho từng component
apiVersion: v1
kind: ServiceAccount
metadata:
  name: mysql-sa
  namespace: nodejs-app
---
# 2. RBAC cho Service Account
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: mysql-role
  namespace: nodejs-app
rules:
- apiGroups: [""]
  resources: ["secrets"]
  verbs: ["get"]              # Chỉ đọc secrets
---
# 3. Pod Security Context
spec:
  serviceAccountName: mysql-sa
  securityContext:
    runAsNonRoot: true
    runAsUser: 999            # mysql user
    fsGroup: 999
  containers:
  - name: mysql
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: false  # MySQL cần ghi /tmp
      capabilities:
        drop: ["ALL"]
        add: ["CHOWN", "DAC_OVERRIDE", "SETGID", "SETUID"]

# 4. Network Policy isolation
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: nodejs-app
spec:
  podSelector: {}             # Áp dụng cho tất cả Pod
  policyTypes: ["Ingress", "Egress"]
  # Không có rules → Deny all traffic
---
# 5. Specific allow rules
apiVersion: networking.k8s.io/v1  
kind: NetworkPolicy
metadata:
  name: allow-nodejs-to-mysql
spec:
  podSelector:
    matchLabels:
      app: mysql              # Áp dụng cho MySQL Pod
  policyTypes: ["Ingress"]
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: nodejs         # Chỉ cho phép từ Node.js Pod
    ports:
    - protocol: TCP
      port: 3306
```

---

## 🎯 Advanced Topics

### 1. Custom Resources & Operators
```yaml
# Custom Resource Definition (CRD)
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: databases.example.com
spec:
  group: example.com
  versions:
  - name: v1
    served: true
    storage: true
    schema:
      openAPIV3Schema:
        type: object
        properties:
          spec:
            type: object
            properties:
              engine:         # mysql, postgres, etc.
                type: string
              version:
                type: string
              storage:
                type: string
  scope: Namespaced
  names:
    plural: databases
    singular: database
    kind: Database

# Sử dụng Custom Resource
apiVersion: example.com/v1
kind: Database
metadata:
  name: my-mysql
  namespace: nodejs-app
spec:
  engine: mysql
  version: "8.0"
  storage: "20Gi"
```

### 2. Admission Controllers
```yaml
# Validating Admission Webhook
# Kiểm tra request trước khi lưu vào etcd

apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionWebhook
metadata:
  name: validate-resources
webhooks:
- name: validate.example.com
  clientConfig:
    service:
      name: validation-webhook
      namespace: kube-system
      path: "/validate"
  rules:
  - operations: ["CREATE", "UPDATE"]
    apiGroups: ["apps"]
    apiVersions: ["v1"]
    resources: ["deployments"]
  admissionReviewVersions: ["v1"]

# Webhook sẽ reject Deployment không có resource limits
```

### 3. Multi-Cluster Management
```yaml
# Cluster Federation
# Quản lý nhiều cluster như 1 cluster

Clusters:
├── Production Cluster (us-west-2)
├── Staging Cluster (us-east-1)  
└── Development Cluster (local)

# Cross-cluster Service Discovery
# Service trong cluster A có thể gọi Service trong cluster B
```

---

## 📊 Performance Tuning

### 1. etcd Optimization
```yaml
# etcd Performance Tuning:
--quota-backend-bytes=8589934592    # 8GB quota
--max-request-bytes=33554432        # 32MB max request
--grpc-keepalive-min-time=30s       # Keepalive
--grpc-keepalive-interval=60s
--grpc-keepalive-timeout=20s

# etcd Monitoring:
etcd_server_proposals_failed_total   # Failed proposals
etcd_server_proposals_pending        # Pending proposals  
etcd_disk_wal_fsync_duration_seconds # Disk latency
```

### 2. API Server Tuning
```yaml
# API Server Performance:
--max-requests-inflight=400         # Concurrent requests
--max-mutating-requests-inflight=200 # Mutating requests
--request-timeout=60s               # Request timeout
--enable-priority-and-fairness=true # Request prioritization

# Rate Limiting:
--enable-admission-plugins=Priority,ResourceQuota
```

### 3. kubelet Optimization
```yaml
# kubelet Performance:
--max-pods=110                      # Max Pods per Node
--pods-per-core=10                  # Pods per CPU core
--kube-api-qps=50                   # API requests per second
--kube-api-burst=100                # Burst requests
--serialize-image-pulls=false       # Parallel image pulls
--registry-qps=10                   # Registry requests per second
```

---

## 🎓 Tổng Kết Kiến Thức Sâu

### Kubernetes Architecture Summary
```yaml
# Control Plane (Bộ não):
├── API Server    # Cổng vào, xác thực, ủy quyền
├── etcd         # Cơ sở dữ liệu cluster state  
├── Controller   # Đảm bảo desired state
└── Scheduler    # Phân bổ Pod lên Node

# Worker Node (Tay chân):
├── kubelet      # Agent quản lý Pod
├── kube-proxy   # Quản lý Service networking
└── Runtime      # Chạy container thực tế

# Networking:
├── CNI          # Pod-to-Pod communication
├── Service      # Service discovery & load balancing
└── Ingress      # External access

# Storage:  
├── Volume       # Temporary storage
├── PV/PVC       # Persistent storage
└── StorageClass # Dynamic provisioning

# Security:
├── RBAC         # Role-based access control
├── PSP/PSS      # Pod security policies
└── NetworkPolicy # Network segmentation
```

### Key Takeaways
1. **Declarative Model**: Bạn khai báo "muốn gì", K8s lo "làm thế nào"
2. **Controller Pattern**: Liên tục so sánh desired vs actual state
3. **API-Driven**: Mọi thứ đều thông qua API Server
4. **Extensible**: CRD, Operators, Admission Controllers
5. **Self-Healing**: Tự động phục hồi khi có lỗi
6. **Scalable**: Horizontal và Vertical scaling
7. **Portable**: Chạy được trên mọi môi trường

### Project của chúng ta minh họa:
- **Multi-tier Architecture**: Nginx → Node.js → MySQL
- **Service Discovery**: Services tự động tìm thấy nhau
- **Persistent Storage**: MySQL data không mất khi Pod restart
- **Load Balancing**: Traffic được phân bổ đều
- **Configuration Management**: Secrets và ConfigMaps
- **Health Monitoring**: Liveness và Readiness probes
- **External Access**: NodePort cho user truy cập

Kubernetes không chỉ là "container orchestrator" - nó là một **platform để xây dựng distributed systems** một cách đáng tin cậy và có thể mở rộng! 🚀
