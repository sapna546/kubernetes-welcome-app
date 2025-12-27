# Kubernetes Welcome App

This project demonstrates basic Kubernetes concepts:
- Pod
- Deployment
- NodePort Service
- LoadBalancer Service

## Image Used
kicbase/echo-server:1.0

## How to Deploy
```bash
kubectl apply -f deployment.yaml
kubectl apply -f service-nodeport.yaml
