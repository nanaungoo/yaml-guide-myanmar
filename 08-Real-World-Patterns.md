# 08 — Real-World Patterns 🔴 Advanced

> CI/CD, Kubernetes, Docker Compose, Ansible, Helm Charts

---

## 1. Kubernetes Patterns

### Deployment with ConfigMap and Secret

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: production
data:
  APP_ENV: "production"
  LOG_LEVEL: "info"
  CACHE_TTL: "3600"
  config.yaml: |
    features:
      dark_mode: true
      beta_access: false
    limits:
      max_upload_mb: 50
      rate_limit: 1000
---
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
  namespace: production
type: Opaque
stringData:
  DATABASE_URL: "postgresql://user:pass@db:5432/prod"
  REDIS_URL: "redis://cache:6379"
  JWT_SECRET: "super-secret-key"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
  namespace: production
  labels:
    app: myapp
    version: v2.1.0
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
        - name: myapp
          image: registry.example.com/myapp:2.1.0
          ports:
            - containerPort: 8080
          envFrom:
            - configMapRef:
                name: app-config
            - secretRef:
                name: app-secrets
          resources:
            requests:
              cpu: "250m"
              memory: "256Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"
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

### Helm Chart values.yaml

```yaml
# values.yaml
replicaCount: 3

image:
  repository: registry.example.com/myapp
  tag: "2.1.0"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80
  targetPort: 8080

ingress:
  enabled: true
  className: nginx
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
  hosts:
    - host: app.example.com
      paths:
        - path: /
          pathType: Prefix
  tls:
    - secretName: app-tls
      hosts:
        - app.example.com

resources:
  requests:
    cpu: "250m"
    memory: "256Mi"
  limits:
    cpu: "500m"
    memory: "512Mi"

autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70

env:
  APP_ENV: production
  LOG_LEVEL: info

secrets:
  DATABASE_URL: ""
  REDIS_URL: ""
```

---

## 2. Ansible Playbook Patterns

```yaml
# playbook.yaml
---
- name: Deploy Application
  hosts: webservers
  become: true
  vars:
    app_name: myapp
    app_version: "2.1.0"
    app_port: 8080
    deploy_dir: /opt/{{ app_name }}

  tasks:
    - name: Create application directory
      ansible.builtin.file:
        path: "{{ deploy_dir }}"
        state: directory
        owner: appuser
        group: appgroup
        mode: '0755'

    - name: Deploy application
      ansible.builtin.template:
        src: templates/app.conf.j2
        dest: "{{ deploy_dir }}/config.yaml"
        owner: appuser
        group: appgroup
        mode: '0644'
      notify: Restart application

    - name: Ensure service is running
      ansible.builtin.systemd:
        name: "{{ app_name }}"
        state: started
        enabled: true

  handlers:
    - name: Restart application
      ansible.builtin.systemd:
        name: "{{ app_name }}"
        state: restarted
```

---

## 3. Docker Compose Production Pattern

```yaml
# docker-compose.prod.yaml
version: "3.9"

x-common: &common
  restart: unless-stopped
  logging:
    driver: json-file
    options:
      max-size: "10m"
      max-file: "3"

services:
  api:
    <<: *common
    image: ${REGISTRY}/myapp:${TAG:-latest}
    deploy:
      replicas: 3
      resources:
        limits:
          cpus: "0.5"
          memory: 512M
    environment:
      - NODE_ENV=production
      - DATABASE_URL_FILE=/run/secrets/db_url
    secrets:
      - db_url
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  nginx:
    <<: *common
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./certs:/etc/nginx/certs:ro
    depends_on:
      api:
        condition: service_healthy

secrets:
  db_url:
    file: ./secrets/db_url.txt
```

---

## 4. GitOps / ArgoCD Pattern

```yaml
# argocd/application.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: myapp
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/org/k8s-manifests.git
    targetRevision: HEAD
    path: apps/myapp/overlays/production
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

---

## 5. Terraform Variable Files

```yaml
# terraform.tfvars.yaml (with terragrunt)
terraform:
  backend:
    s3:
      bucket: my-terraform-state
      key: production/terraform.tfstate
      region: ap-southeast-1

variables:
  environment: production
  region: ap-southeast-1
  vpc_cidr: "10.0.0.0/16"
  instance_type: t3.medium
  min_size: 2
  max_size: 10
  enable_monitoring: true
```

---

## 6. Monitoring / Prometheus Config

```yaml
# prometheus.yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

alerting:
  alertmanagers:
    - static_configs:
        - targets:
            - alertmanager:9093

rule_files:
  - "alerts/*.yaml"

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: "myapp"
    metrics_path: /metrics
    static_configs:
      - targets: ["api:8080"]
    relabel_configs:
      - source_labels: [__address__]
        target_label: instance
```

---

## Practice Exercise

Helm chart `values.yaml` တစ်ခု ရေးပါ:
- 3 replicas, rolling update strategy
- Ingress with TLS
- Resource limits
- HPA (Horizontal Pod Autoscaler)
- Environment variables from ConfigMap

---

**နောက် section:** [09 — Tools & Ecosystem](./09-Tools-Ecosystem.md)
