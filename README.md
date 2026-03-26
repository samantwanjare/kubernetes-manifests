# ☸️ kubernetes-manifests

> Kubernetes YAML manifests and Helm charts for deploying microservices on AWS EKS and on-premise clusters.

---

## 📁 Folder Structure

```
kubernetes-manifests/
├── namespaces/
│   └── namespaces.yaml
├── deployments/
│   ├── nginx-deployment.yaml
│   ├── app-deployment.yaml
│   └── redis-deployment.yaml
├── services/
│   ├── nginx-service.yaml
│   └── app-service.yaml
├── ingress/
│   ├── nginx-ingress-controller.yaml
│   └── app-ingress.yaml
├── configmaps/
│   └── app-config.yaml
├── secrets/
│   └── app-secrets.yaml          # template only, no real secrets
├── hpa/
│   └── app-hpa.yaml              # Horizontal Pod Autoscaler
├── persistent-volumes/
│   ├── pv.yaml
│   └── pvc.yaml
├── helm-charts/
│   └── my-app/
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
│           ├── deployment.yaml
│           └── service.yaml
└── README.md
```

---

## 🚀 Deployments

### Deploy Nginx
```bash
kubectl apply -f namespaces/namespaces.yaml
kubectl apply -f deployments/nginx-deployment.yaml
kubectl apply -f services/nginx-service.yaml
```

### Deploy Full App Stack
```bash
kubectl apply -f namespaces/
kubectl apply -f configmaps/
kubectl apply -f deployments/
kubectl apply -f services/
kubectl apply -f ingress/
kubectl apply -f hpa/
```

---

## 📄 Sample Deployment (nginx-deployment.yaml)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  namespace: production
  labels:
    app: nginx
spec:
  replicas: 3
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
        image: nginx:1.25-alpine
        ports:
        - containerPort: 80
        resources:
          requests:
            memory: "64Mi"
            cpu: "250m"
          limits:
            memory: "128Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /healthz
            port: 80
          initialDelaySeconds: 10
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
```

---

## 📄 Horizontal Pod Autoscaler (app-hpa.yaml)

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: app-hpa
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: app-deployment
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

---

## 🎯 Helm Chart Usage

```bash
# Install with Helm
helm install my-app ./helm-charts/my-app -f helm-charts/my-app/values.yaml

# Upgrade release
helm upgrade my-app ./helm-charts/my-app --set image.tag=v2.0.0

# Rollback
helm rollback my-app 1
```

---

## 🏷️ Tech Stack

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker)
![AWS EKS](https://img.shields.io/badge/EKS-FF9900?style=flat-square&logo=amazon-eks)

---

> 💡 **Author:** Samant Wanjare | [GitHub](https://github.com/samantwanjare) | [LinkedIn](https://linkedin.com/in/samantwanjare)
# kubernetes-manifests
