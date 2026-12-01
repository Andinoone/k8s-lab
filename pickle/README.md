# Kubernetes Deployment Guide - Pickleball Booking System

## Prerequisites

1. **Kubernetes cluster** (kind, minikube, Docker Desktop, or cloud provider)
2. **kubectl** installed and configured
3. **Docker image** built and available to cluster

## Quick Deploy

### Step 1: Tag and Load Docker Image

Since you're using a local cluster, you need to make the Docker image available:

**For kind cluster:**
```bash
# Tag the image
docker tag test-pickleball-app:latest test-pickleball-app:latest

# Load into kind
kind load docker-image test-pickleball-app:latest
```

**For Docker Desktop Kubernetes:**
```bash
# Image is already available, just ensure it's tagged correctly
docker tag test-pickleball-app:latest test-pickleball-app:latest
```

**For minikube:**
```bash
# Use minikube's Docker daemon
eval $(minikube docker-env)
docker tag test-pickleball-app:latest test-pickleball-app:latest
```

### Step 2: Deploy to Kubernetes

```bash
# Apply all manifests
kubectl apply -f k8s/

# Or use kustomize
kubectl apply -k k8s/

# Check deployment status
kubectl get pods -l app=pickleball-booking
kubectl get svc pickleball-booking
kubectl get ingress pickleball-booking
```

### Step 3: Access the Application

**Option 1: NodePort (Easiest for local)**
```bash
# Access via NodePort (30080)
http://localhost:30080
```

**Option 2: Port Forward**
```bash
kubectl port-forward svc/pickleball-booking 3000:80
# Access at http://localhost:3000
```

**Option 3: Ingress (Requires Ingress Controller)**
```bash
# Add to /etc/hosts (Linux/Mac) or C:\Windows\System32\drivers\etc\hosts (Windows)
127.0.0.1 pickleball.local

# Access at http://pickleball.local
```

## Manifests Overview

### configmap.yaml
Contains Firebase configuration and environment variables. These are **public client keys** safe to store in ConfigMap.

### deployment.yaml
- **Replicas**: 2 pods for high availability
- **Resources**: 64Mi-128Mi RAM, 100m-200m CPU
- **Health checks**: Liveness and readiness probes on port 80
- **Strategy**: Rolling update (zero downtime deployments)

### service.yaml
- **Type**: NodePort (accessible on port 30080)
- **Port**: 80 (internal) → 80 (container)

### ingress.yaml
- **Host**: pickleball.local
- **Requires**: Nginx Ingress Controller

## Common Commands

### View Resources
```bash
# All resources
kubectl get all -l app=pickleball-booking

# Pods
kubectl get pods -l app=pickleball-booking

# Logs
kubectl logs -l app=pickleball-booking -f

# Describe pod
kubectl describe pod <pod-name>
```

### Update Deployment
```bash
# After rebuilding Docker image
docker tag test-pickleball-app:latest test-pickleball-app:v2
kind load docker-image test-pickleball-app:v2  # For kind

# Update deployment
kubectl set image deployment/pickleball-booking pickleball-booking=test-pickleball-app:v2

# Or rollout restart
kubectl rollout restart deployment/pickleball-booking
```

### Scale Deployment
```bash
# Scale to 3 replicas
kubectl scale deployment/pickleball-booking --replicas=3

# Check status
kubectl get deployment pickleball-booking
```

### Rollback
```bash
# View rollout history
kubectl rollout history deployment/pickleball-booking

# Rollback to previous version
kubectl rollout undo deployment/pickleball-booking

# Rollback to specific revision
kubectl rollout undo deployment/pickleball-booking --to-revision=2
```

### Debug
```bash
# Get events
kubectl get events --sort-by='.lastTimestamp'

# Check pod logs
kubectl logs -l app=pickleball-booking --tail=100

# Execute shell in pod
kubectl exec -it <pod-name> -- sh

# Check if image is loaded (kind)
docker exec -it kind-control-plane crictl images | grep pickleball
```

## Cleanup

```bash
# Delete all resources
kubectl delete -f k8s/

# Or with kustomize
kubectl delete -k k8s/
```

## Ingress Controller Setup (Optional)

If you want to use the Ingress manifest, install Nginx Ingress Controller:

**For kind:**
```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
```

**For Docker Desktop:**
```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml
```

**For minikube:**
```bash
minikube addons enable ingress
```

Wait for ingress controller to be ready:
```bash
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s
```

## Environment Variables

Firebase configuration is stored in `configmap.yaml`. To update:

1. Edit `k8s/configmap.yaml`
2. Apply changes: `kubectl apply -f k8s/configmap.yaml`
3. Restart deployment: `kubectl rollout restart deployment/pickleball-booking`

**Note**: These are public Firebase client keys, safe to store in ConfigMap. For sensitive data, use Secrets instead.

## Production Considerations

For production deployments:

1. **Use Secrets** for sensitive data
2. **Add HPA** (Horizontal Pod Autoscaler) for auto-scaling
3. **Set up monitoring** (Prometheus, Grafana)
4. **Configure TLS** on Ingress
5. **Use persistent storage** if needed
6. **Set up CI/CD** pipeline
7. **Configure proper resource limits** based on load testing
8. **Add network policies** for security
9. **Use namespace** for isolation
10. **Set up backup strategy**

## Troubleshooting

### Pods not starting
```bash
kubectl describe pod <pod-name>
kubectl logs <pod-name>
```

### Image pull errors
```bash
# For local clusters, ensure image is loaded
kind load docker-image test-pickleball-app:latest
# Or for Docker Desktop, check if image exists
docker images | grep pickleball
```

### Service not accessible
```bash
# Check service endpoints
kubectl get endpoints pickleball-booking

# Check if pods are ready
kubectl get pods -l app=pickleball-booking
```

### Health checks failing
```bash
# Check if nginx is responding
kubectl exec <pod-name> -- wget -O- http://localhost:80

# Check logs
kubectl logs <pod-name>
```
