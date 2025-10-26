# Hướng Dẫn Sâu - Kubernetes Deep Dive

## 📚 Mục Lục
1. [Kubernetes Core Concepts](#kubernetes-core-concepts)
2. [Labels và Selectors](#labels-và-selectors)
3. [Deployment Deep Dive](#deployment-deep-dive)
4. [Service Discovery](#service-discovery)
5. [Storage và Volumes](#storage-và-volumes)
6. [ConfigMap và Secrets](#configmap-và-secrets)
7. [Networking](#networking)
8. [Best Practices](#best-practices)

---

## 🧠 Kubernetes Core Concepts

### Pod - Đơn vị nhỏ nhất
```yaml
# Pod là "căn hộ" nhỏ nhất trong K8s
# 1 Pod có thể chứa 1 hoặc nhiều container (thường là 1)
# Các container trong cùng 1 Pod:
# - Chia sẻ network (cùng IP)
# - Chia sẻ storage volumes
# - Được schedule cùng nhau trên cùng 1 node
```

### ReplicaSet vs Deployment
```yaml
# ReplicaSet: Đảm bảo số lượng Pod
# Deployment: Quản lý ReplicaSet + Rolling Updates
# 
# Deployment → ReplicaSet → Pods
#     ↓           ↓         ↓
#   Strategy   Replicas   Containers
```

---

## 🏷️ Labels và Selectors

### Labels - Hệ thống "nhãn dán"
```yaml
metadata:
  labels:
    app: mysql              # Loại ứng dụng
    version: "8.0"          # Phiên bản
    environment: production # Môi trường
    tier: database         # Tầng trong kiến trúc
    team: backend          # Team phụ trách
```

**Giải thích sâu:**
- Labels như "sticker" dán lên các object
- Key-value pairs để phân loại và tìm kiếm
- Không ảnh hưởng đến hoạt động, chỉ để tổ chức
- Có thể thêm/sửa/xóa bất kỳ lúc nào

### Selectors - Cách "tìm kiếm"
```yaml
# 1. Equality-based selector (bằng nhau)
selector:
  matchLabels:              # Tìm Pod có CHÍNH XÁC các label này
    app: mysql              # app PHẢI = "mysql"
    version: "8.0"          # version PHẢI = "8.0"
    # Logic: app=mysql AND version=8.0

# 2. Set-based selector (tập hợp)
selector:
  matchExpressions:         # Điều kiện phức tạp hơn
  - key: app
    operator: In            # app thuộc tập {mysql, postgres}
    values: ["mysql", "postgres"]
  - key: environment
    operator: NotIn         # environment KHÔNG thuộc {test, dev}
    values: ["test", "dev"]
  - key: tier
    operator: Exists        # Phải có label "tier" (không quan tâm value)
```

**Tại sao cần Selectors?**
- Service cần biết gửi traffic đến Pod nào
- Deployment cần biết quản lý Pod nào
- Như "bộ lọc" để tìm đúng đối tượng

---

## 🚀 Deployment Deep Dive

### Cấu trúc chi tiết
```yaml
apiVersion: apps/v1           # API version cho Deployment
kind: Deployment              # Loại resource
metadata:                     # Thông tin về Deployment
  name: mysql-deployment      # Tên Deployment
  namespace: nodejs-app       # Namespace chứa Deployment
  labels:                     # Labels của chính Deployment
    app: mysql
    component: database
spec:                         # Đặc tả mong muốn
  replicas: 1                 # Số Pod mong muốn
  strategy:                   # Chiến lược update
    type: RollingUpdate       # Cập nhật từng Pod một
    rollingUpdate:
      maxUnavailable: 0       # Tối đa 0 Pod down cùng lúc
      maxSurge: 1             # Tối đa 1 Pod thêm trong quá trình update
  selector:                   # Cách tìm Pod để quản lý
    matchLabels:              # Tìm Pod có labels này
      app: mysql              # Chỉ quản lý Pod có app=mysql
  template:                   # Template để tạo Pod mới
    metadata:                 # Metadata cho Pod
      labels:                 # Labels sẽ gán cho Pod
        app: mysql            # PHẢI khớp với selector.matchLabels
        version: "8.0"
    spec:                     # Đặc tả Pod
      containers:             # Danh sách containers trong Pod
      - name: mysql           # Tên container
        image: mysql:8.0      # Docker image
        ports:                # Ports container expose
        - containerPort: 3306 # Port MySQL lắng nghe
          name: mysql         # Tên port (để reference)
          protocol: TCP       # Giao thức
        env:                  # Biến môi trường
        - name: MYSQL_ROOT_PASSWORD
          valueFrom:          # Lấy value từ nguồn khác
            secretKeyRef:     # Từ Secret
              name: mysql-secret
              key: mysql-root-password
        resources:            # Giới hạn tài nguyên
          requests:           # Tài nguyên tối thiểu cần
            memory: "256Mi"
            cpu: "250m"       # 0.25 CPU core
          limits:             # Tài nguyên tối đa được dùng
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:        # Kiểm tra container có sống không
          exec:
            command:
            - mysqladmin
            - ping
            - -h
            - localhost
          initialDelaySeconds: 30  # Chờ 30s sau khi start
          periodSeconds: 10        # Kiểm tra mỗi 10s
        readinessProbe:       # Kiểm tra container sẵn sàng nhận traffic
          exec:
            command:
            - mysql
            - -h
            - localhost
            - -e
            - "SELECT 1"
          initialDelaySeconds: 5
          periodSeconds: 2
        volumeMounts:         # Gắn volumes vào container
        - name: mysql-storage # Tên volume (phải khớp với volumes)
          mountPath: /var/lib/mysql  # Đường dẫn trong container
      volumes:                # Định nghĩa volumes cho Pod
      - name: mysql-storage   # Tên volume
        persistentVolumeClaim: # Loại volume
          claimName: mysql-pvc # Tên PVC đã tạo
```

**Giải thích sâu về Template:**
- `template` là "khuôn mẫu" để tạo Pod
- Mỗi khi cần Pod mới, K8s dùng template này
- `template.metadata.labels` PHẢI chứa tất cả labels trong `selector.matchLabels`
- Nếu không khớp → Deployment không thể quản lý Pod

**Deployment Controller Logic:**
```
1. Đọc spec.replicas (mong muốn 1 Pod)
2. Dùng selector tìm Pod hiện tại (tìm thấy 0 Pod)
3. Cần tạo thêm 1 Pod
4. Dùng template tạo Pod mới
5. Gán labels từ template.metadata.labels
6. Lặp lại kiểm tra mỗi vài giây
```

---

## 🌐 Service Discovery

### Service - "Điện thoại bàn" của K8s
```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql-service         # Tên service = DNS name
  namespace: nodejs-app       # Namespace
spec:
  selector:                   # Tìm Pod để gửi traffic
    app: mysql                # Gửi đến Pod có label app=mysql
  ports:                      # Mapping ports
  - name: mysql               # Tên port
    port: 3306                # Port của Service (port ảo)
    targetPort: 3306          # Port thật của Pod
    protocol: TCP
  type: ClusterIP             # Loại Service
  sessionAffinity: None       # Không sticky session
```

**Service Types chi tiết:**

1. **ClusterIP** (mặc định):
```yaml
type: ClusterIP
# - Chỉ truy cập được từ trong cluster
# - Có IP ảo nội bộ (10.96.x.x)
# - DNS: mysql-service.nodejs-app.svc.cluster.local
```

2. **NodePort**:
```yaml
type: NodePort
ports:
- port: 80                    # Port của Service
  targetPort: 80              # Port của Pod
  nodePort: 30080             # Port trên mỗi Node (30000-32767)
# - Truy cập qua <NodeIP>:30080
# - Tự động tạo ClusterIP
```

3. **LoadBalancer**:
```yaml
type: LoadBalancer
# - Tạo Load Balancer bên ngoài (AWS ELB, GCP LB)
# - Có External IP
# - Tự động tạo NodePort + ClusterIP
```

**Service Discovery hoạt động như thế nào:**
```bash
# Trong Pod, bạn có thể gọi:
curl http://mysql-service:3306              # Cùng namespace
curl http://mysql-service.nodejs-app:3306   # Khác namespace
curl http://mysql-service.nodejs-app.svc.cluster.local:3306  # FQDN

# K8s DNS tự động resolve:
mysql-service → 10.96.1.100:3306 (ClusterIP)
```

**Endpoints - Cầu nối Service và Pod:**
```yaml
# K8s tự động tạo Endpoints object
apiVersion: v1
kind: Endpoints
metadata:
  name: mysql-service         # Cùng tên với Service
subsets:
- addresses:                  # Danh sách IP của Pod
  - ip: 10.244.1.5           # IP của mysql Pod
    targetRef:
      kind: Pod
      name: mysql-deployment-abc123
  ports:
  - port: 3306
    protocol: TCP
```

---

## 💾 Storage và Volumes

### Volume Types
```yaml
# 1. emptyDir - Thư mục tạm
volumes:
- name: temp-storage
  emptyDir: {}                # Tạo thư mục trống
  # - Tồn tại cùng với Pod
  # - Mất khi Pod bị xóa
  # - Dùng cho cache, temp files

# 2. hostPath - Thư mục trên Node
volumes:
- name: host-storage
  hostPath:
    path: /data/mysql         # Đường dẫn trên Node
    type: DirectoryOrCreate   # Tạo nếu chưa có
  # - Dữ liệu tồn tại sau khi Pod chết
  # - Chỉ truy cập được trên Node đó
  # - Không phù hợp cho production

# 3. PersistentVolume - Storage bền vững
```

### PersistentVolume (PV) vs PersistentVolumeClaim (PVC)
```yaml
# PV = "Ổ cứng thật" do admin tạo
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mysql-pv
spec:
  capacity:
    storage: 5Gi              # Dung lượng
  accessModes:
  - ReadWriteOnce             # Chỉ 1 Pod ghi được
  persistentVolumeReclaimPolicy: Retain  # Giữ lại khi PVC bị xóa
  storageClassName: standard  # Class của storage
  hostPath:                   # Loại storage (ví dụ)
    path: /data/mysql

---
# PVC = "Đơn xin cấp ổ cứng" do user tạo
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pvc
spec:
  accessModes:
  - ReadWriteOnce             # Yêu cầu quyền ghi
  resources:
    requests:
      storage: 1Gi            # Yêu cầu 1GB (≤ PV)
  storageClassName: standard  # Phải khớp với PV
```

**Binding Process:**
```
1. User tạo PVC (yêu cầu 1Gi, ReadWriteOnce)
2. K8s tìm PV phù hợp (≥1Gi, ReadWriteOnce, cùng storageClass)
3. Bind PVC với PV
4. Pod mount PVC
5. Dữ liệu được lưu vào PV
```

**Access Modes:**
- `ReadWriteOnce` (RWO): 1 Pod ghi, nhiều Pod đọc (cùng Node)
- `ReadOnlyMany` (ROX): Nhiều Pod chỉ đọc
- `ReadWriteMany` (RWX): Nhiều Pod đọc/ghi (cần shared storage)

---

## 🔐 ConfigMap và Secrets

### ConfigMap - Cấu hình không nhạy cảm
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  # Key-value đơn giản
  database_name: testdb
  max_connections: "100"
  
  # File cấu hình
  nginx.conf: |               # | = multiline string
    server {
        listen 80;
        location / {
            proxy_pass http://backend;
        }
    }
  
  # JSON config
  app.json: |
    {
      "debug": true,
      "timeout": 30
    }
```

**Cách sử dụng ConfigMap:**
```yaml
# 1. Biến môi trường
env:
- name: DB_NAME
  valueFrom:
    configMapKeyRef:
      name: app-config
      key: database_name

# 2. Mount như file
volumeMounts:
- name: config-volume
  mountPath: /etc/config
volumes:
- name: config-volume
  configMap:
    name: app-config
    items:                    # Chọn key nào mount
    - key: nginx.conf
      path: nginx.conf        # Tên file trong container
```

### Secrets - Dữ liệu nhạy cảm
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
type: Opaque                  # Loại Secret
data:                         # Base64 encoded
  username: cm9vdA==          # "root" encoded
  password: cGFzc3dvcmQ=      # "password" encoded
stringData:                   # Plain text (K8s tự encode)
  api-key: "abc123xyz"
```

**Secret Types:**
- `Opaque`: Generic secret (mặc định)
- `kubernetes.io/dockerconfigjson`: Docker registry credentials
- `kubernetes.io/tls`: TLS certificates
- `kubernetes.io/service-account-token`: Service account token

**Best Practices:**
```yaml
# 1. Sử dụng stringData thay vì data
stringData:
  password: "mypassword"      # Dễ đọc hơn base64

# 2. Mount như volume thay vì env (an toàn hơn)
volumeMounts:
- name: secret-volume
  mountPath: /etc/secrets
  readOnly: true

# 3. Giới hạn quyền truy cập
metadata:
  annotations:
    kubernetes.io/managed-by: "my-app"
```

---

## 🌐 Networking

### Pod-to-Pod Communication
```yaml
# Mỗi Pod có IP riêng trong cluster
# Pod A (10.244.1.5) → Pod B (10.244.2.10)
# Không cần NAT, direct communication
```

### Service Networking
```yaml
# Service có ClusterIP ảo
# Traffic flow: Pod → Service IP → Pod IP
# iptables rules handle load balancing

# Ví dụ:
# mysql-service: 10.96.1.100
# mysql-pod-1: 10.244.1.5
# mysql-pod-2: 10.244.1.6

# Request đến 10.96.1.100:3306
# → Load balance đến 10.244.1.5:3306 hoặc 10.244.1.6:3306
```

### DNS Resolution
```yaml
# K8s tự động tạo DNS records:
# <service-name>.<namespace>.svc.cluster.local

# Ví dụ:
mysql-service.nodejs-app.svc.cluster.local → 10.96.1.100

# Short forms (trong cùng namespace):
mysql-service → 10.96.1.100
```

### Network Policies (Advanced)
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all
spec:
  podSelector: {}             # Áp dụng cho tất cả Pod
  policyTypes:
  - Ingress                   # Chặn traffic vào
  - Egress                    # Chặn traffic ra
  
  ingress:                    # Cho phép traffic vào từ:
  - from:
    - podSelector:            # Pod có label này
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 3000
```

---

## 🎯 Best Practices

### 1. Resource Management
```yaml
resources:
  requests:                   # Minimum cần thiết
    memory: "64Mi"            # K8s dùng để schedule
    cpu: "250m"               # 0.25 CPU core
  limits:                     # Maximum cho phép
    memory: "128Mi"           # Kill container nếu vượt
    cpu: "500m"               # Throttle CPU nếu vượt
```

### 2. Health Checks
```yaml
livenessProbe:                # Container có sống không?
  httpGet:
    path: /health
    port: 3000
  initialDelaySeconds: 30     # Chờ app khởi động
  periodSeconds: 10           # Kiểm tra mỗi 10s
  timeoutSeconds: 5           # Timeout sau 5s
  failureThreshold: 3         # Restart sau 3 lần fail

readinessProbe:               # Container sẵn sàng nhận traffic?
  httpGet:
    path: /ready
    port: 3000
  initialDelaySeconds: 5
  periodSeconds: 2
  successThreshold: 1         # OK sau 1 lần success
```

### 3. Security
```yaml
securityContext:              # Security settings
  runAsNonRoot: true          # Không chạy với root
  runAsUser: 1000             # User ID
  readOnlyRootFilesystem: true # Root filesystem read-only
  allowPrivilegeEscalation: false
  capabilities:
    drop:
    - ALL                     # Drop tất cả capabilities
```

### 4. Labels Strategy
```yaml
metadata:
  labels:
    app.kubernetes.io/name: mysql
    app.kubernetes.io/instance: mysql-prod
    app.kubernetes.io/version: "8.0"
    app.kubernetes.io/component: database
    app.kubernetes.io/part-of: nodejs-app
    app.kubernetes.io/managed-by: kubectl
```

### 5. Rolling Updates
```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 25%       # Tối đa 25% Pod down
    maxSurge: 25%             # Tối đa 25% Pod thêm
```

---

## 🔧 Advanced Debugging

### 1. Kiểm tra Events
```bash
# Events của namespace
kubectl get events -n nodejs-app --sort-by='.lastTimestamp'

# Events của Pod cụ thể
kubectl describe pod mysql-deployment-xxx -n nodejs-app
```

### 2. Network Debugging
```bash
# Test DNS resolution
kubectl run -it --rm debug --image=busybox --restart=Never -- nslookup mysql-service.nodejs-app.svc.cluster.local

# Test connectivity
kubectl run -it --rm debug --image=busybox --restart=Never -- telnet mysql-service 3306
```

### 3. Storage Debugging
```bash
# Kiểm tra PV/PVC
kubectl get pv,pvc -n nodejs-app

# Xem chi tiết binding
kubectl describe pvc mysql-pvc -n nodejs-app
```

### 4. Resource Usage
```bash
# CPU/Memory usage
kubectl top pods -n nodejs-app

# Resource requests/limits
kubectl describe pod mysql-deployment-xxx -n nodejs-app | grep -A 10 "Requests\|Limits"
```

---

## 📊 Monitoring và Observability

### 1. Metrics
```yaml
# Expose metrics endpoint
ports:
- name: metrics
  containerPort: 9090
  protocol: TCP

# Prometheus scrape annotation
metadata:
  annotations:
    prometheus.io/scrape: "true"
    prometheus.io/port: "9090"
    prometheus.io/path: "/metrics"
```

### 2. Logging
```yaml
# Structured logging
env:
- name: LOG_LEVEL
  value: "info"
- name: LOG_FORMAT
  value: "json"

# Log rotation
volumeMounts:
- name: log-volume
  mountPath: /var/log
```

### 3. Tracing
```yaml
# Jaeger tracing
env:
- name: JAEGER_AGENT_HOST
  value: "jaeger-agent"
- name: JAEGER_AGENT_PORT
  value: "6831"
```

---

## 🎓 Tóm Tắt Kiến Thức Sâu

### Kubernetes Object Hierarchy
```
Cluster
├── Namespaces
│   ├── Deployments
│   │   └── ReplicaSets
│   │       └── Pods
│   │           └── Containers
│   ├── Services
│   │   └── Endpoints
│   ├── ConfigMaps
│   ├── Secrets
│   └── PVCs
└── PVs (cluster-wide)
```

### Controller Pattern
```
Desired State (YAML) → Controller → Current State
                    ↑              ↓
                    └── Reconcile ←┘
```

### Service Mesh (Advanced)
```
Pod A → Sidecar Proxy → Network → Sidecar Proxy → Pod B
        ↓                                    ↓
    Observability                      Security
    Load Balancing                     Traffic Control
```

Với kiến thức này, bạn đã hiểu sâu về cách Kubernetes hoạt động từ bên trong! 🚀
