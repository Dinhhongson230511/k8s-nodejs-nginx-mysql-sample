# Hướng Dẫn Chi Tiết - Kubernetes Node.js + Nginx + MySQL

## 📚 Mục Lục
1. [Kubernetes là gì?](#kubernetes-là-gì)
2. [Kiến trúc dự án](#kiến-trúc-dự-án)
3. [Giải thích từng file](#giải-thích-từng-file)
4. [Cách deploy](#cách-deploy)
5. [Kiểm tra và debug](#kiểm-tra-và-debug)
6. [Các lệnh hữu ích](#các-lệnh-hữu-ích)

---

## 🤔 Kubernetes là gì?

**Kubernetes (K8s)** là một hệ thống quản lý container tự động. Hãy tưởng tượng:

- **Container** = Một chiếc hộp chứa ứng dụng của bạn
- **Kubernetes** = Người quản lý kho hàng, sắp xếp và điều phối các hộp này

### Tại sao cần Kubernetes?
- ✅ Tự động khởi động lại ứng dụng khi bị lỗi
- ✅ Mở rộng ứng dụng khi có nhiều người dùng
- ✅ Cân bằng tải giữa các server
- ✅ Quản lý mật khẩu và cấu hình an toàn

---

## 🏗️ Kiến Trúc Dự Án

```
Internet → Nginx (Reverse Proxy) → Node.js App → MySQL Database
```

### Giải thích từng thành phần:

1. **Nginx**: 
   - Vai trò: Cổng vào chính
   - Nhiệm vụ: Nhận request từ user, chuyển tiếp đến Node.js
   - Tại sao cần: Tăng hiệu suất, bảo mật, cân bằng tải

2. **Node.js App**:
   - Vai trò: Server xử lý logic
   - Nhiệm vụ: Xử lý API, kết nối database
   - Port: 3000

3. **MySQL**:
   - Vai trò: Cơ sở dữ liệu
   - Nhiệm vụ: Lưu trữ dữ liệu
   - Port: 3306

---

## 📁 Giải Thích Từng File

### 📂 Thư mục `app/`

#### `package.json`
```json
{
  "name": "nodejs-k8s-app",
  "dependencies": {
    "express": "^4.18.2",    // Framework web cho Node.js
    "mysql2": "^3.6.0"       // Driver kết nối MySQL
  }
}
```
**Giải thích**: File này giống như "danh sách mua sắm" - liệt kê những thư viện cần thiết.

#### `index.js`
```javascript
const express = require('express');
const mysql = require('mysql2/promise');

// Tạo ứng dụng web
const app = express();
const PORT = 3000;

// Cấu hình database - lấy từ biến môi trường
const dbConfig = {
  host: process.env.DB_HOST || 'mysql-service',  // Tên service MySQL trong K8s
  user: process.env.DB_USER || 'root',
  password: process.env.DB_PASSWORD || 'password',
  database: process.env.DB_NAME || 'testdb'
};

// API kiểm tra sức khỏe
app.get('/health', (req, res) => {
  res.json({ status: 'OK', timestamp: new Date().toISOString() });
});

// API lấy danh sách users
app.get('/api/users', async (req, res) => {
  try {
    const connection = await mysql.createConnection(dbConfig);
    const [rows] = await connection.execute('SELECT * FROM users');
    await connection.end();
    res.json(rows);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});
```
**Giải thích**: 
- `/health`: Endpoint để kiểm tra app có hoạt động không
- `/api/users`: Endpoint lấy dữ liệu từ database
- `process.env`: Lấy cấu hình từ biến môi trường (an toàn hơn)

#### `Dockerfile`
```dockerfile
FROM node:18-alpine          # Sử dụng Node.js phiên bản 18, image nhẹ
WORKDIR /app                 # Thư mục làm việc trong container
COPY package.json .          # Copy file package.json
RUN npm install              # Cài đặt dependencies
COPY . .                     # Copy toàn bộ code
EXPOSE 3000                  # Mở port 3000
CMD ["npm", "start"]         # Lệnh chạy khi container khởi động
```
**Giải thích**: Dockerfile như "công thức nấu ăn" để tạo container.

### 📂 Thư mục `nginx/`

#### `default.conf`
```nginx
upstream nodejs {
    server node-service:3000;    # Định nghĩa backend server
}

server {
    listen 80;                   # Nginx lắng nghe port 80
    
    location / {                 # Tất cả request đến "/"
        proxy_pass http://nodejs;           # Chuyển tiếp đến Node.js
        proxy_set_header Host $host;        # Giữ nguyên header Host
        proxy_set_header X-Real-IP $remote_addr;  # IP thật của client
    }
}
```
**Giải thích**: Nginx như "nhân viên lễ tân" - nhận request và chuyển đến đúng nơi.

### 📂 Thư mục `k8s/`

#### `00-namespace.yaml`
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: nodejs-app
```
**Giải thích**: Namespace như "phòng riêng" trong Kubernetes - tách biệt các ứng dụng.

#### `01-secret-configmap.yaml`
```yaml
# Secret - lưu trữ thông tin nhạy cảm
apiVersion: v1
kind: Secret
metadata:
  name: mysql-secret
  namespace: nodejs-app
type: Opaque
data:
  mysql-root-password: cGFzc3dvcmQ=  # "password" được mã hóa base64

---
# ConfigMap - lưu trữ cấu hình
apiVersion: v1
kind: ConfigMap
metadata:
  name: mysql-config
  namespace: nodejs-app
data:
  mysql-database: testdb
```
**Giải thích**: 
- **Secret**: Két sắt lưu mật khẩu (mã hóa base64)
- **ConfigMap**: Tủ hồ sơ lưu cấu hình (không mã hóa)

#### `02-mysql-pvc.yaml`
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pvc
  namespace: nodejs-app
spec:
  accessModes:
    - ReadWriteOnce    # Chỉ 1 pod có thể ghi
  resources:
    requests:
      storage: 1Gi     # Yêu cầu 1GB storage
```
**Giải thích**: PVC như "đơn xin cấp ổ cứng" - yêu cầu Kubernetes cấp storage để lưu dữ liệu MySQL.

#### `03-mysql-deployment.yaml`
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql-deployment
  namespace: nodejs-app
spec:
  replicas: 1          # Chạy 1 instance MySQL
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql     # Nhãn để nhận diện
    spec:
      containers:
      - name: mysql
        image: mysql:8.0
        env:           # Biến môi trường
        - name: MYSQL_ROOT_PASSWORD
          valueFrom:
            secretKeyRef:
              name: mysql-secret
              key: mysql-root-password
        ports:
        - containerPort: 3306
        volumeMounts:  # Gắn storage vào container
        - name: mysql-storage
          mountPath: /var/lib/mysql
      volumes:
      - name: mysql-storage
        persistentVolumeClaim:
          claimName: mysql-pvc
```
**Giải thích**: Deployment như "bản thiết kế" - mô tả cách chạy MySQL container.

#### `04-mysql-service.yaml`
```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql-service
  namespace: nodejs-app
spec:
  selector:
    app: mysql       # Kết nối với pods có label "app: mysql"
  ports:
  - port: 3306       # Port của service
    targetPort: 3306 # Port của container
  type: ClusterIP    # Chỉ truy cập được từ trong cluster
```
**Giải thích**: Service như "số điện thoại" - cách để các ứng dụng khác gọi đến MySQL.

#### `05-node-deployment.yaml`
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: node-deployment
  namespace: nodejs-app
spec:
  replicas: 2        # Chạy 2 instance Node.js (để cân bằng tải)
  selector:
    matchLabels:
      app: nodejs
  template:
    metadata:
      labels:
        app: nodejs
    spec:
      containers:
      - name: nodejs
        image: node:18-alpine
        command: ["sh", "-c", "cd /app && npm install && npm start"]
        env:         # Biến môi trường để kết nối MySQL
        - name: DB_HOST
          value: mysql-service    # Tên service MySQL
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: mysql-secret
              key: mysql-root-password
        ports:
        - containerPort: 3000
```
**Giải thích**: Chạy 2 instance Node.js để tăng hiệu suất và độ tin cậy.

#### `06-node-service.yaml`
```yaml
apiVersion: v1
kind: Service
metadata:
  name: node-service
  namespace: nodejs-app
spec:
  selector:
    app: nodejs
  ports:
  - port: 3000
    targetPort: 3000
  type: ClusterIP
```
**Giải thích**: Service cho Node.js - cho phép Nginx gọi đến Node.js.

#### `07-nginx-configmap.yaml`
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-config
  namespace: nodejs-app
data:
  default.conf: |    # Cấu hình Nginx
    upstream nodejs {
        server node-service:3000;
    }
    server {
        listen 80;
        location / {
            proxy_pass http://nodejs;
        }
    }
```
**Giải thích**: Lưu cấu hình Nginx trong ConfigMap để dễ quản lý.

#### `08-nginx-deployment.yaml`
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  namespace: nodejs-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        ports:
        - containerPort: 80
        volumeMounts:
        - name: nginx-config
          mountPath: /etc/nginx/conf.d    # Gắn config vào đúng thư mục
      volumes:
      - name: nginx-config
        configMap:
          name: nginx-config
```
**Giải thích**: Deployment cho Nginx với cấu hình từ ConfigMap.

#### `09-nginx-service.yaml`
```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
  namespace: nodejs-app
spec:
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080    # Port để truy cập từ bên ngoài
  type: NodePort       # Cho phép truy cập từ internet
```
**Giải thích**: Service cho Nginx với NodePort - cổng ra internet.

---

## 🚀 Cách Deploy

### Bước 1: Chuẩn bị
```bash
# Kiểm tra Kubernetes có hoạt động không
kubectl cluster-info

# Chuyển đến thư mục dự án
cd k8s-nodejs-nginx-mysql-sample
```

### Bước 2: Deploy từng bước
```bash
# Tạo namespace trước
kubectl apply -f k8s/00-namespace.yaml

# Deploy secrets và config
kubectl apply -f k8s/01-secret-configmap.yaml

# Deploy MySQL (database trước)
kubectl apply -f k8s/02-mysql-pvc.yaml
kubectl apply -f k8s/03-mysql-deployment.yaml
kubectl apply -f k8s/04-mysql-service.yaml

# Chờ MySQL khởi động (quan trọng!)
kubectl wait --for=condition=ready pod -l app=mysql -n nodejs-app --timeout=300s

# Deploy Node.js
kubectl apply -f k8s/05-node-deployment.yaml
kubectl apply -f k8s/06-node-service.yaml

# Deploy Nginx
kubectl apply -f k8s/07-nginx-configmap.yaml
kubectl apply -f k8s/08-nginx-deployment.yaml
kubectl apply -f k8s/09-nginx-service.yaml
```

### Bước 3: Deploy tất cả cùng lúc (cách nhanh)
```bash
kubectl apply -f k8s/
```

---

## 🔍 Kiểm Tra và Debug

### Kiểm tra trạng thái pods
```bash
# Xem tất cả pods
kubectl get pods -n nodejs-app

# Kết quả mong muốn:
# NAME                               READY   STATUS    RESTARTS   AGE
# mysql-deployment-xxx               1/1     Running   0          2m
# node-deployment-xxx                1/1     Running   0          1m
# nginx-deployment-xxx               1/1     Running   0          30s
```

### Kiểm tra services
```bash
kubectl get services -n nodejs-app

# Kết quả:
# NAME            TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
# mysql-service   ClusterIP   10.96.xxx.xxx   <none>        3306/TCP       2m
# node-service    ClusterIP   10.96.xxx.xxx   <none>        3000/TCP       1m
# nginx-service   NodePort    10.96.xxx.xxx   <none>        80:30080/TCP   30s
```

### Xem logs khi có lỗi
```bash
# Xem logs MySQL
kubectl logs -l app=mysql -n nodejs-app

# Xem logs Node.js
kubectl logs -l app=nodejs -n nodejs-app

# Xem logs Nginx
kubectl logs -l app=nginx -n nodejs-app
```

### Truy cập ứng dụng
```bash
# Kiểm tra health
curl http://localhost:30080/health

# Kết quả mong muốn:
# {"status":"OK","timestamp":"2024-01-01T00:00:00.000Z"}
```

---

## 🛠️ Các Lệnh Hữu Ích

### Quản lý pods
```bash
# Xem chi tiết pod
kubectl describe pod <pod-name> -n nodejs-app

# Vào trong pod để debug
kubectl exec -it <pod-name> -n nodejs-app -- /bin/sh

# Restart deployment
kubectl rollout restart deployment <deployment-name> -n nodejs-app
```

### Quản lý dữ liệu
```bash
# Backup database
kubectl exec -it <mysql-pod> -n nodejs-app -- mysqldump -u root -p testdb > backup.sql

# Restore database
kubectl exec -i <mysql-pod> -n nodejs-app -- mysql -u root -p testdb < backup.sql
```

### Scaling (mở rộng)
```bash
# Tăng số lượng Node.js pods
kubectl scale deployment node-deployment --replicas=5 -n nodejs-app

# Giảm xuống 1 pod
kubectl scale deployment node-deployment --replicas=1 -n nodejs-app
```

### Dọn dẹp
```bash
# Xóa toàn bộ dự án
kubectl delete namespace nodejs-app

# Hoặc xóa từng file
kubectl delete -f k8s/
```

---

## 🚨 Troubleshooting Thường Gặp

### 1. Pod không khởi động được
```bash
# Kiểm tra events
kubectl get events -n nodejs-app --sort-by='.lastTimestamp'

# Xem chi tiết pod
kubectl describe pod <pod-name> -n nodejs-app
```

### 2. Không kết nối được database
- Kiểm tra MySQL pod đã chạy chưa
- Kiểm tra password trong Secret
- Xem logs Node.js pod

### 3. Không truy cập được từ browser
- Kiểm tra NodePort service (30080)
- Kiểm tra firewall
- Thử `kubectl port-forward service/nginx-service 8080:80 -n nodejs-app`

### 4. Lỗi "ImagePullBackOff"
- Kiểm tra tên image có đúng không
- Kiểm tra kết nối internet

---

## 📝 Tóm Tắt

Dự án này giúp bạn hiểu:
- ✅ Cách tổ chức ứng dụng multi-tier trên Kubernetes
- ✅ Quản lý secrets và config
- ✅ Persistent storage cho database
- ✅ Service discovery và networking
- ✅ Load balancing với Nginx
- ✅ Scaling và monitoring

**Luồng hoạt động:**
1. User truy cập → Nginx Service (port 30080)
2. Nginx → Node.js Service (port 3000) 
3. Node.js → MySQL Service (port 3306)
4. MySQL lưu dữ liệu vào Persistent Volume

Chúc bạn học tập vui vẻ! 🎉
