# Kubernetes Deployments and Scaling

This guide covers creating deployments, managing replicas, and performing rolling updates.

## Deployment Basics

A Deployment manages ReplicaSets and provides declarative updates for Pods.

## Creating Deployments

### Imperative (kubectl)

```bash
# Create deployment
kubectl create deployment nginx --image=nginx:1.21 --replicas=3

# Expose deployment
kubectl expose deployment nginx --type=ClusterIP --port=80 --target-port=80
```

### Declarative (YAML)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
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
        image: nginx:1.21
        ports:
        - containerPort: 80
```

## Scaling

### Manual Scaling

```bash
# Scale to specific replicas
kubectl scale deployment nginx --replicas=5

# Scale via patch
kubectl patch deployment nginx -p '{"spec":{"replicas":10}}'
```

### Horizontal Pod Autoscaler (HPA)

```bash
# Create HPA
kubectl autoscale deployment nginx --min=3 --max=10 --cpu-percent=80
```

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: nginx-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: nginx
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 80
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

## Rolling Updates

### Update Image

```bash
# Update container image
kubectl set image deployment/nginx nginx=nginx:1.22

# Record the change (for rollback)
kubectl annotate deployment nginx kubernetes.io/change-cause="Update to nginx 1.22"
```

### Update Strategy

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1        # Max pods above desired count
      maxUnavailable: 1  # Max pods unavailable during update
```

### Check Rollout Status

```bash
kubectl rollout status deployment/nginx
kubectl rollout history deployment/nginx
```

## Rollback

```bash
# Rollback to previous revision
kubectl rollout undo deployment/nginx

# Rollback to specific revision
kubectl rollout undo deployment/nginx --to-revision=2

# View revision history
kubectl rollout history deployment/nginx --revision=2
```

## Deployment Strategies

### Rolling Update (Default)

- Gradually replaces old pods with new
- Zero downtime
- Good for most applications

### Recreate

- Deletes all old pods before creating new
- Has downtime
- Good for incompatible versions

```yaml
spec:
  strategy:
    type: Recreate
```

### Blue-Green Deployment

Use two deployments with service selector switch:

```bash
# Blue deployment running
kubectl apply -f blue-deployment.yaml

# Deploy green version
kubectl apply -f green-deployment.yaml

# Switch traffic to green
kubectl patch service myapp -p '{"spec":{"selector":{"version":"green"}}}'
```

### Canary Deployment

Run small percentage of new version:

```bash
# Main deployment (9 replicas)
kubectl scale deployment myapp-v1 --replicas=9

# Canary deployment (1 replica = 10% traffic)
kubectl scale deployment myapp-v2 --replicas=1
```

## Common Commands

```bash
# List deployments
kubectl get deployments

# Describe deployment
kubectl describe deployment nginx

# View pods
kubectl get pods -l app=nginx

# View ReplicaSets
kubectl get rs

# Edit deployment
kubectl edit deployment nginx

# Delete deployment
kubectl delete deployment nginx
```

## Pause and Resume

```bash
# Pause rollout (make multiple changes)
kubectl rollout pause deployment/nginx

# Make changes
kubectl set image deployment/nginx nginx=nginx:1.23
kubectl set resources deployment/nginx -c=nginx --limits=cpu=200m,memory=256Mi

# Resume rollout
kubectl rollout resume deployment/nginx
```

## Best Practices

1. **Use declarative YAML** - Version control your deployments
2. **Set resource limits** - Prevent runaway containers
3. **Use readiness probes** - Ensure pods are ready before traffic
4. **Record changes** - Annotate for better rollback info
5. **Test rollbacks** - Verify rollback procedure works

## Troubleshooting

### Deployment stuck

```bash
kubectl describe deployment nginx
kubectl get events --field-selector involvedObject.name=nginx
```

### Pod not starting

```bash
kubectl describe pod <pod-name>
kubectl logs <pod-name>
```

## References

- [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Horizontal Pod Autoscaler](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)
