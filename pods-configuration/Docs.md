# Kubernetes Pod Configuration Documentation

## Overview

This document provides comprehensive documentation for Kubernetes Pod configurations, using the `pods.yaml` example as a reference.

---

## What is a Pod?

A **Pod** is the smallest deployable computing unit in Kubernetes. It represents a single instance of a running process in your cluster.

### Key Characteristics

| Characteristic | Description |
|----------------|-------------|
| **Atomic Unit** | Pods are the smallest unit Kubernetes manages |
| **Co-located** | All containers in a Pod share the same node |
| **Shared Resources** | Containers share network namespace, storage, and IPC |
| **Ephemeral** | Pods are designed to be disposable and replaceable |

---

## Pod Configuration Structure

Every Kubernetes Pod configuration follows this structure:

```yaml
apiVersion: v1          # API version for the resource
kind: Pod               # Type of Kubernetes resource
metadata:               # Information about the Pod
  name: <pod-name>
  labels:
    <key>: <value>
spec:                   # Desired state specification
  containers:
    - name: <container-name>
      image: <image-name>
```

---

## Field Reference

### 1. apiVersion

Specifies the API version used to create the object.

| Resource Type | API Version |
|---------------|-------------|
| Pod | `v1` |
| Deployment | `apps/v1` |
| Service | `v1` |
| ConfigMap | `v1` |
| Secret | `v1` |
| Ingress | `networking.k8s.io/v1` |
| Job | `batch/v1` |
| CronJob | `batch/v1beta1` |

### 2. kind

Specifies the type of Kubernetes resource.

Common values:
- `Pod` - Single instance of a running process
- `Deployment` - Manages replicated Pods
- `Service` - Exposes Pods to network traffic
- `ConfigMap` - Stores configuration data
- `Secret` - Stores sensitive data

### 3. metadata

Contains identifying information about the Pod.

#### metadata.name
- Unique identifier within the namespace
- Used in `kubectl` commands
- Must be lowercase, alphanumeric, hyphens, and periods only
- Maximum 253 characters

#### metadata.labels
- Key-value pairs for organization and selection
- Used by Services to select target Pods
- Used for filtering in kubectl queries

**Common Label Conventions:**

| Label Key | Purpose | Example Values |
|-----------|---------|----------------|
| `app` | Application name | nginx, mysql, redis |
| `tier` | Architecture layer | frontend, backend, database |
| `environment` | Deployment environment | dev, staging, production |
| `version` | Application version | v1.0.0, v2.1.3 |

### 4. spec

Defines the desired state of the Pod.

#### spec.containers

List of containers that run in the Pod.

| Field | Description | Required |
|-------|-------------|----------|
| `name` | Container identifier | Yes |
| `image` | Container image to run | Yes |
| `ports` | Ports exposed by container | No |
| `resources` | CPU/memory limits and requests | No |
| `env` | Environment variables | No |
| `volumeMounts` | Volumes to mount | No |

---

## Common Container Configurations

### Port Declaration

```yaml
spec:
  containers:
    - name: nginx
      image: nginx
      ports:
        - containerPort: 80      # HTTP port
          protocol: TCP          # TCP or UDP
        - containerPort: 443     # HTTPS port
          protocol: TCP
```

### Resource Limits and Requests

```yaml
spec:
  containers:
    - name: nginx
      image: nginx
      resources:
        requests:                # Guaranteed resources
          memory: "64Mi"
          cpu: "250m"            # 250 millicores = 0.25 CPU
        limits:                  # Maximum resources
          memory: "128Mi"
          cpu: "500m"
```

**Resource Units:**
- CPU: `1` = 1 CPU core, `500m` = 0.5 cores, `100m` = 0.1 cores
- Memory: `Mi` = Mebibytes, `Gi` = Gibibytes, `Ki` = Kibibytes

### Environment Variables

```yaml
spec:
  containers:
    - name: app
      image: myapp
      env:
        - name: DATABASE_URL
          value: "postgresql://db:5432"
        - name: SECRET_KEY
          valueFrom:             # Reference from Secret
            secretKeyRef:
              name: app-secrets
              key: secret-key
```

### Volume Mounts

```yaml
spec:
  containers:
    - name: app
      image: myapp
      volumeMounts:
        - name: config-volume
          mountPath: /etc/config
          readOnly: true
        - name: data-volume
          mountPath: /data
  volumes:
    - name: config-volume
      configMap:
        name: app-config
    - name: data-volume
      emptyDir: {}
```

---

## Pod-Level Options

### Restart Policy

```yaml
spec:
  restartPolicy: Always    # Always, OnFailure, or Never
```

| Policy | Behavior | Use Case |
|--------|----------|----------|
| `Always` | Always restart on exit | Long-running services (default) |
| `OnFailure` | Restart only on failure | Batch jobs |
| `Never` | Never restart | One-time tasks |

### Node Selection

```yaml
spec:
  nodeSelector:
    disktype: ssd
    zone: us-west-1a
```

### Tolerations

```yaml
spec:
  tolerations:
    - key: "dedicated"
      operator: "Equal"
      value: "gpu"
      effect: "NoSchedule"
```

---

## kubectl Commands

### Creating a Pod

```bash
# Create from YAML file
kubectl apply -f pods.yaml

# Create imperatively
kubectl run nginx --image=nginx
```

### Viewing Pods

```bash
# List all pods
kubectl get pods

# List with more details
kubectl get pods -o wide

# List pods with specific labels
kubectl get pods -l app=nginx
```

### Describing a Pod

```bash
# Detailed information about a pod
kubectl describe pod nginx
```

### Viewing Logs

```bash
# View container logs
kubectl logs nginx

# Follow logs in real-time
kubectl logs -f nginx

# View logs from specific container (multi-container pod)
kubectl logs nginx -c container-name
```

### Executing Commands in Pod

```bash
# Open interactive shell
kubectl exec -it nginx -- /bin/bash

# Run single command
kubectl exec nginx -- ls /app
```

### Deleting a Pod

```bash
# Delete specific pod
kubectl delete pod nginx

# Delete from YAML file
kubectl delete -f pods.yaml
```

---

## Best Practices

### 1. Use Labels Consistently
```yaml
labels:
  app: myapp
  version: v1.0.0
  environment: production
```

### 2. Set Resource Limits
Always define resource requests and limits to prevent resource starvation.

### 3. Use ConfigMaps and Secrets
Avoid hardcoding configuration and sensitive data in Pod specs.

### 4. Implement Health Checks
```yaml
spec:
  containers:
    - name: app
      image: myapp
      livenessProbe:
        httpGet:
          path: /health
          port: 8080
        initialDelaySeconds: 30
        periodSeconds: 10
      readinessProbe:
        httpGet:
          path: /ready
          port: 8080
        initialDelaySeconds: 5
        periodSeconds: 5
```

### 5. Use Deployments Instead of Bare Pods
For production workloads, use Deployments which provide:
- Replica management
- Rolling updates
- Rollback capability
- Self-healing

---

## Example: Complete Production-Ready Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-app
  labels:
    app: web-app
    tier: frontend
    version: v1.0.0
spec:
  containers:
    - name: web-app
      image: myapp:1.0.0
      ports:
        - containerPort: 8080
      resources:
        requests:
          memory: "128Mi"
          cpu: "250m"
        limits:
          memory: "256Mi"
          cpu: "500m"
      livenessProbe:
        httpGet:
          path: /health
          port: 8080
        initialDelaySeconds: 30
        periodSeconds: 10
      readinessProbe:
        httpGet:
          path: /ready
          port: 8080
        initialDelaySeconds: 5
        periodSeconds: 5
      env:
        - name: LOG_LEVEL
          value: "info"
      volumeMounts:
        - name: config
          mountPath: /etc/config
          readOnly: true
  volumes:
    - name: config
      configMap:
        name: app-config
```

---

## Troubleshooting

### Common Issues

| Issue | Possible Cause | Solution |
|-------|----------------|----------|
| `ImagePullBackOff` | Image not found or access denied | Check image name and credentials |
| `CrashLoopBackOff` | Container crashing repeatedly | Check logs: `kubectl logs <pod>` |
| `Pending` | Insufficient resources | Check node resources and requests |
| `RunContainerError` | Volume mount failure | Verify volume and mount paths |

### Debugging Commands

```bash
# View pod events
kubectl describe pod <pod-name>

# View container logs
kubectl logs <pod-name> -c <container-name>

# Execute into container
kubectl exec -it <pod-name> -- /bin/sh

# View resource usage
kubectl top pod <pod-name>
```

---

## References

- [Kubernetes Pods Documentation](https://kubernetes.io/docs/concepts/workloads/pods/)
- [Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [Container Resources](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
