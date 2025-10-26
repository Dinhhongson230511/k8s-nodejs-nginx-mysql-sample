# Kubernetes Node.js + Nginx + MySQL Sample

A complete Kubernetes deployment example with Node.js application, Nginx reverse proxy, and MySQL database.

## Architecture
- **Node.js App**: Backend API server
- **Nginx**: Reverse proxy and load balancer
- **MySQL**: Database storage

## Deployment
```bash
kubectl apply -f k8s/
```

## Access
- Application: http://localhost:30080
- API: http://localhost:30080/api

## Components
- Namespace: `nodejs-app`
- Node.js service on port 3000
- Nginx service on port 80
- MySQL service on port 3306
