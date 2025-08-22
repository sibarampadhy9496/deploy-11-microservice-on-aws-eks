# deploy-11-microservice-on-aws-eks

A complete walkthrough of deploying an e-commerce application with AWS Secrets Manager, External Secrets Operator, and NGINX Ingress


What You’ll Build
An e-commerce application with 11 microservices running on AWS EKS, featuring:

AWS Secrets Manager for secure configuration
External Secrets Operator for automated secret sync
NGINX Ingress with security headers and rate limiting
Horizontal Pod Autoscaling for high-traffic services
Production-ready Dockerfiles and Kubernetes manifests
Time: 2–3 hours | Cost: ~$50/month

The Microservices

Step 1: Build Production Containers
I started with Google’s microservices demo but rebuilt all the Dockerfiles for production use.

Why Custom Dockerfiles?
The original containers were demo-quality. I needed:

Smaller image sizes
Security hardening
Multi-stage builds
Non-root users
Example: Frontend Dockerfile
# Build stage
FROM golang:1.21-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o frontend .
# Production stage
FROM alpine:3.18
RUN apk --no-cache add ca-certificates tzdata
WORKDIR /root/
COPY --from=builder /app/frontend .
EXPOSE 8080
USER 1000
CMD ["./frontend"]
Build Script for All Services
Create build_and_push.sh:

#!/bin/bash
DOCKERHUB_USERNAME="your-username"
VERSION="v1.0"
SERVICES=(
    "frontend" "cartservice" "productcatalogservice"
    "currencyservice" "paymentservice" "shippingservice"
    "emailservice" "checkoutservice" "recommendationservice"
    "adservice" "shoppingassistantservice"
)
echo "Building and pushing images..."
for service in "${SERVICES[@]}"; do
    echo "Processing $service..."
    
    docker build -t $DOCKERHUB_USERNAME/$service:$VERSION ./src/$service
    docker push $DOCKERHUB_USERNAME/$service:$VERSION
    
    echo "✅ $service:$VERSION pushed"
done
echo "🎉 All images ready!"
Run it: chmod +x build_and_push.sh && ./build_and_push.sh

Step 2: Set Up AWS EKS
Install Prerequisites
# Install AWS CLI
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
# Install kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin
# Install eksctl
curl -L "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_Linux_amd64.tar.gz" -o eksctl.tar.gz
tar -xvf eksctl.tar.gz
sudo mv eksctl /usr/local/bin
Configure AWS
# Configure AWS credentials
aws configure
# Enter your Access Key, Secret Key, Region (us-east-1), Output format (json)
Create EKS Cluster
eksctl create cluster \
  --name ije-cluster \
  --region us-east-1 \
  --nodegroup-name ije-nodes \
  --node-type t3.medium \
  --nodes 2 \
  --nodes-min 1 \
  --nodes-max 4 \
  --managed
# Configure kubectl
aws eks --region us-east-1 update-kubeconfig --name ije-cluster
# Test connection
kubectl get nodes
Step 3: Set Up Secret Management
Why AWS Secrets Manager?
The microservices need to communicate with each other. Instead of hardcoding service addresses in YAML files, I use AWS Secrets Manager for:

Centralized secret management
Automatic rotation capability
Access logging and auditing
Encryption at rest and in transit
Create Secrets in AWS
aws secretsmanager create-secret \
  --name microservices/services \
  --secret-string '{
    "PRODUCT_CATALOG_SERVICE_ADDR":"productcatalogservice:3550",
    "CURRENCY_SERVICE_ADDR":"currencyservice:7000",
    "CART_SERVICE_ADDR":"cartservice:7070",
    "RECOMMENDATION_SERVICE_ADDR":"recommendationservice:5002",
    "SHIPPING_SERVICE_ADDR":"shippingservice:8081",
    "CHECKOUT_SERVICE_ADDR":"checkoutservice:5050",
    "AD_SERVICE_ADDR":"adservice:9555",
    "PAYMENT_SERVICE_ADDR":"paymentservice:3002",
    "EMAIL_SERVICE_ADDR":"emailservice:5001",
    "SHOPPING_ASSISTANT_SERVICE_ADDR":"shoppingassistantservice:8005",
    "REDIS_HOST":"redis:6379"
  }' \
  --region us-east-1
Install External Secrets Operator
helm repo add external-secrets https://charts.external-secrets.io
helm install external-secrets external-secrets/external-secrets \
  -n external-secrets-system \
  --create-namespace
# Verify installation
kubectl get pods -n external-secrets-system
Configure Secret Store
Create aws-secret-store.yaml:

apiVersion: external-secrets.io/v1beta1
kind: SecretStore
metadata:
  name: aws-secrets-store
  namespace: online-boutique
spec:
  provider:
    aws:
      service: SecretsManager
      region: us-east-1
      auth:
        secretRef:
          accessKeyID:
            name: aws-credentials
            key: access-key-id
          secretAccessKey:
            name: aws-credentials
            key: secret-access-key
Create External Secret
Create external-secret.yaml:

apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: frontend-config
  namespace: online-boutique
spec:
  refreshInterval: 30s
  secretStoreRef:
    kind: SecretStore
    name: aws-secrets-store
  target:
    name: frontend-config-secret
    creationPolicy: Owner
  data:
  - secretKey: PRODUCT_CATALOG_SERVICE_ADDR
    remoteRef:
      key: microservices/services
      property: PRODUCT_CATALOG_SERVICE_ADDR
  - secretKey: CURRENCY_SERVICE_ADDR
    remoteRef:
      key: microservices/services
      property: CURRENCY_SERVICE_ADDR
  # Add all other service addresses
Apply the configurations:

kubectl create namespace online-boutique
kubectl apply -f aws-secret-store.yaml
kubectl apply -f external-secret.yaml
Step 4: Deploy the Microservices
Frontend Deployment
Create frontend-deployment.yaml:

apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend-deployment
  namespace: online-boutique
spec:
  replicas: 2
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
      - name: frontend
        image: your-username/frontend:v1.0
        ports:
        - containerPort: 8080
        
        # Health checks
        livenessProbe:
          httpGet:
            path: /
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        
        readinessProbe:
          httpGet:
            path: /
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 5
        
        # Resource limits
        resources:
          requests:
            memory: "64Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "500m"
        
        # Get environment variables from secret
        envFrom:
        - secretRef:
            name: frontend-config-secret
        
        # Security
        securityContext:
          runAsNonRoot: true
          runAsUser: 1000
---
apiVersion: v1
kind: Service
metadata:
  name: frontend
  namespace: online-boutique
spec:
  selector:
    app: frontend
  ports:
  - port: 8080
    targetPort: 8080
  type: ClusterIP
Add Horizontal Pod Autoscaling
Create frontend-hpa.yaml:

apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: frontend-hpa
  namespace: online-boutique
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: frontend-deployment
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
Deploy All Services
Repeat the deployment pattern for all 11 services. Each service needs:

Deployment with health checks and resource limits
Service for internal communication
HPA for high-traffic services (frontend, cart, product catalog)
# Apply all deployments
kubectl apply -f frontend-deployment.yaml
kubectl apply -f frontend-hpa.yaml
# Repeat for other services
# Check deployment status
kubectl get pods -n online-boutique
kubectl get hpa -n online-boutique
Step 5: Set Up NGINX Ingress
Install NGINX Ingress Controller
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.8.2/deploy/static/provider/aws/deploy.yaml
# Wait for deployment
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=300s
Configure Ingress with Security
Create ingress.yaml:

apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  namespace: online-boutique
  annotations:
    # Security headers
    nginx.ingress.kubernetes.io/configuration-snippet: |
      add_header X-Frame-Options "DENY" always;
      add_header X-Content-Type-Options "nosniff" always;
      add_header X-XSS-Protection "1; mode=block" always;
    
    # Rate limiting
    nginx.ingress.kubernetes.io/rate-limit: "100"
    nginx.ingress.kubernetes.io/rate-limit-rps: "10"
spec:
  ingressClassName: nginx
  rules:
  - http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend
            port:
              number: 8080
      
      - path: /api/checkout
        pathType: Prefix
        backend:
          service:
            name: checkoutservice
            port:
              number: 5050
      
      - path: /api/cart
        pathType: Prefix
        backend:
          service:
            name: cartservice
            port:
              number: 7070
      
      # Add paths for other API services
Apply the ingress:

kubectl apply -f ingress.yaml
# Get external IP
kubectl get service ingress-nginx-controller -n ingress-nginx

Online Boutique deployed successfully. See the Load Balancer URL.
Step 6: Package with Helm Charts (Production-Ready Deployment)
Why Convert to Helm Charts?
Managing 11 individual Kubernetes manifests becomes a nightmare when you need to:

Deploy across multiple environments (dev, staging, prod)
Update configurations without editing each file
Version control your deployments
Share your setup with team members
Helm charts solve this by using templates and centralized configuration.

Create the Helm Chart Structure
# Create the base Helm chart
helm create my-online-boutique
# This creates the directory structure:
# my-online-boutique/
# ├── Chart.yaml
# ├── values.yaml
# └── templates/
#     ├── deployment.yaml
#     ├── service.yaml
#     ├── serviceaccount.yaml
#     ├── ingress.yaml
#     └── hpa.yaml
Configure Chart.yaml
Edit Chart.yaml with your project details:

apiVersion: v2
name: my-online-boutique
description: A Helm chart for Online Boutique microservices on AWS EKS
type: application
version: 0.1.0
appVersion: "v1.0"
home: https://github.com/your-username/microservices-k8s
sources:
  - https://github.com/your-username/microservices-k8s
maintainers:
  - name: Your Name
    email: your-email@domain.com
Convert Kubernetes Manifests to Helm Templates
1. Frontend Deployment Template
Create templates/frontend-deployment.yaml:

apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "my-online-boutique.frontend.fullname" . }}
  namespace: {{ .Values.namespace }}
  labels:
    {{- include "my-online-boutique.frontend.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.frontend.replicaCount }}
  selector:
    matchLabels:
      {{- include "my-online-boutique.frontend.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "my-online-boutique.frontend.selectorLabels" . | nindent 8 }}
    spec:
      containers:
      - name: frontend
        image: "{{ .Values.frontend.image.repository }}:{{ .Values.frontend.image.tag }}"
        ports:
        - containerPort: {{ .Values.frontend.service.port }}
        
        # Health checks from values
        livenessProbe:
          httpGet:
            path: {{ .Values.frontend.healthCheck.path }}
            port: {{ .Values.frontend.service.port }}
          initialDelaySeconds: {{ .Values.frontend.healthCheck.initialDelaySeconds }}
          periodSeconds: {{ .Values.frontend.healthCheck.periodSeconds }}
        
        readinessProbe:
          httpGet:
            path: {{ .Values.frontend.healthCheck.path }}
            port: {{ .Values.frontend.service.port }}
          initialDelaySeconds: {{ .Values.frontend.healthCheck.readinessDelay }}
          periodSeconds: {{ .Values.frontend.healthCheck.periodSeconds }}
        
        # Resource limits from values
        resources:
          requests:
            memory: {{ .Values.frontend.resources.requests.memory }}
            cpu: {{ .Values.frontend.resources.requests.cpu }}
          limits:
            memory: {{ .Values.frontend.resources.limits.memory }}
            cpu: {{ .Values.frontend.resources.limits.cpu }}
        
        # Environment variables from external secrets
        envFrom:
        - secretRef:
            name: {{ .Values.externalSecrets.secretName }}
        
        securityContext:
          runAsNonRoot: true
          runAsUser: 1000
---
apiVersion: v1
kind: Service
metadata:
  name: {{ include "my-online-boutique.frontend.fullname" . }}
  namespace: {{ .Values.namespace }}
spec:
  selector:
    {{- include "my-online-boutique.frontend.selectorLabels" . | nindent 4 }}
  ports:
  - port: {{ .Values.frontend.service.port }}
    targetPort: {{ .Values.frontend.service.port }}
  type: {{ .Values.frontend.service.type }}
2. Configure Values.yaml
This is where the magic happens. Instead of showing the entire file (it’s quite long), here’s the structure:

# Global settings
namespace: online-boutique
replicaCount: 2
# External Secrets configuration
externalSecrets:
  enabled: true
  secretName: frontend-config-secret
  secretStore: aws-secrets-store
# Frontend service configuration
frontend:
  enabled: true
  replicaCount: 2
  image:
    repository: your-username/frontend
    tag: v1.0
    pullPolicy: IfNotPresent
  
  service:
    type: ClusterIP
    port: 8080
  
  resources:
    requests:
      memory: "64Mi"
      cpu: "100m"
    limits:
      memory: "256Mi"
      cpu: "500m"
  
  healthCheck:
    path: /
    initialDelaySeconds: 30
    readinessDelay: 10
    periodSeconds: 5
  
  autoscaling:
    enabled: true
    minReplicas: 2
    maxReplicas: 10
    targetCPUUtilizationPercentage: 70
# Cart service configuration
cartservice:
  enabled: true
  replicaCount: 1
  image:
    repository: your-username/cartservice
    tag: v1.0
  # ... similar structure for each service
# Ingress configuration
ingress:
  enabled: true
  className: nginx
  annotations:
    nginx.ingress.kubernetes.io/rate-limit: "100"
    nginx.ingress.kubernetes.io/rate-limit-rps: "10"
  hosts:
    - host: your-domain.com
      paths:
        - path: /
          pathType: Prefix
          service: frontend
💡 Note: The complete values.yaml file is quite extensive (200+ lines) since it configures all 11 microservices. You can find the full file in the GitHub repository.

3. Create Helper Templates
Create templates/_helpers.tpl for reusable template functions:

{{/*
Expand the name of the chart.
*/}}
{{- define "my-online-boutique.name" -}}
{{- default .Chart.Name .Values.nameOverride | trunc 63 | trimSuffix "-" }}
{{- end }}
{{/*
Frontend labels
*/}}
{{- define "my-online-boutique.frontend.labels" -}}
helm.sh/chart: {{ include "my-online-boutique.chart" . }}
{{ include "my-online-boutique.frontend.selectorLabels" . }}
app.kubernetes.io/version: {{ .Values.frontend.image.tag | quote }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- end }}
{{/*
Frontend selector labels
*/}}
{{- define "my-online-boutique.frontend.selectorLabels" -}}
app.kubernetes.io/name: frontend
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}
Test Your Helm Templates
Before deploying, always test your templates:

# Generate and review the manifests
helm template my-online-boutique ./my-online-boutique/ --namespace online-boutique
# Check for syntax errors
helm lint ./my-online-boutique/
# Dry run to validate against cluster
helm install my-online-boutique ./my-online-boutique/ --namespace online-boutique --dry-run --debug
Deploy with Helm
# Create namespace
kubectl create namespace online-boutique
# Install the application
helm install my-online-boutique ./my-online-boutique/ --namespace online-boutique
# Verify deployment
helm list -n online-boutique
kubectl get pods -n online-boutique
Update and Manage Deployments
One of Helm’s biggest advantages is easy updates:

# Update values and upgrade
helm upgrade my-online-boutique ./my-online-boutique/ --namespace online-boutique
# Rollback if needed
helm rollback my-online-boutique 1 --namespace online-boutique
# View deployment history
helm history my-online-boutique --namespace online-boutique
Environment-Specific Deployments
Create different values files for each environment:

# Development deployment
helm install dev-boutique ./my-online-boutique/ \
  --namespace online-boutique-dev \
  --values ./my-online-boutique/values-dev.yaml
# Production deployment
helm install prod-boutique ./my-online-boutique/ \
  --namespace online-boutique-prod \
  --values ./my-online-boutique/values-prod.yaml
Example values-dev.yaml:

frontend:
  replicaCount: 1  # Less replicas for dev
  resources:
    requests:
      memory: "32Mi"  # Lower resource limits
      cpu: "50m"
ingress:
  hosts:
    - host: dev.your-domain.com  # Different hostname
Step 7: Add Monitoring with Prometheus and Grafana
Why Monitoring Matters
With 11 microservices running in production, you need visibility into:

CPU and memory usage across all services
Request rates and response times for each endpoint
Error rates and failed requests
Pod scaling behavior when HPA kicks in
Resource utilization for cost optimization
Install Prometheus and Grafana Stack
The easiest way to get comprehensive monitoring is using the kube-prometheus-stack Helm chart:

# Add the Prometheus community Helm repository
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
# Install the complete monitoring stack
helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  --set grafana.service.type=LoadBalancer \
  --namespace monitoring \
  --create-namespace
# Verify the installation
kubectl get pods -n monitoring
kubectl get svc -n monitoring
Access Grafana Dashboard
# Get the Grafana admin password
kubectl --namespace monitoring get secrets kube-prometheus-stack-grafana \
  -o jsonpath="{.data.admin-password}" | base64 -d ; echo
# Get the external IP for Grafana
kubectl get svc kube-prometheus-stack-grafana -n monitoring
Login credentials:

Username: admin
Password: (from the command above)
Monitor Your Microservices
Once logged in, you’ll have access to pre-built dashboards that show:

1. Kubernetes Cluster Overview
Node resource utilization
Pod status across namespaces
Network traffic patterns

2. Individual Service Metrics
CPU and memory usage per service
Request rates for frontend, cart, and product catalog
Response times and error rates

3. Horizontal Pod Autoscaler Behavior
Scaling events triggered by load
Current vs desired replica counts
Resource utilization trends
Key Dashboards to Check
Navigate to these pre-configured dashboards:

Kubernetes / Compute Resources / Namespace (Pods)

Filter by online-boutique namespace
Shows resource usage for all your microservices
Kubernetes / Compute Resources / Pod

Drill down into individual service performance
Monitor scaling behaviour
Node Exporter / Nodes

Overall cluster health and resource availability
Monitor During Load Testing
To see monitoring in action, run a load test while watching the dashboards:

# Generate load on your application
ab -n 5000 -c 50 http://<INGRESS-IP>/
# Watch HPA scale in real-time
kubectl get hpa -w -n online-boutique
Set Up Alerts (Optional)
Configure alerts for critical thresholds:

High CPU usage (>80% for 5 minutes)
Memory pressure (>90% usage)
Pod crash loops or restart events
High error rates (>5% 4xx/5xx responses)
Troubleshooting Monitoring
If Grafana doesn’t load:

# Check if pods are running
kubectl get pods -n monitoring
# Check service status
kubectl describe svc kube-prometheus-stack-grafana -n monitoring
# View logs if needed
kubectl logs -n monitoring -l app.kubernetes.io/name=grafana
If metrics aren’t showing:

# Verify Prometheus is scraping targets
kubectl port-forward -n monitoring svc/kube-prometheus-stack-prometheus 9090:9090
# Visit http://localhost:9090/targets to see scraping status
Step 8: Test Your Complete Deployment
Check All Components
# Verify pods are running
kubectl get pods -n online-boutique
# Check HPA status
kubectl get hpa -n online-boutique
# Verify external secrets sync
kubectl get externalsecrets -n online-boutique
# Test ingress
curl -I http://<EXTERNAL-IP>

Test the Application Features
Visit your application URL and test the key functionality:




Load Test
# Install Apache Bench
sudo apt-get install apache2-utils
# Test scaling
ab -n 1000 -c 50 http://<EXTERNAL-IP>/
# Watch HPA scale
kubectl get hpa -w
📸 SCREENSHOT SUGGESTION: Split screen showing Apache Bench load test results alongside kubectl get hpa output demonstrating automatic scaling from 2 to higher replica counts

Troubleshooting Common Issues
Pods stuck in CreateContainerConfigError:

kubectl describe pod <pod-name> -n online-boutique
# Usually means secrets aren't syncing
kubectl get externalsecrets -n online-boutique
External secrets not syncing:

kubectl describe externalsecret frontend-config -n online-boutique
kubectl logs -n external-secrets-system -l app.kubernetes.io/name=external-secrets
Ingress not working:

kubectl describe ingress app-ingress -n online-boutique
kubectl get endpoints -n online-boutique
Project Structure
microservices-k8s/
├── src/                    # Source code for each service
│   ├── frontend/
│   ├── cartservice/
│   └── ...
├── k8s-manifests/          # Kubernetes configurations
│   ├── deployments/
│   ├── hpa/
│   ├── external-secrets/
│   └── ingress.yaml
├── scripts/
│   └── build_and_push.sh
└── README.md
What You’ve Built
✅ 11 microservices running on AWS EKS

✅ Secure secret management with AWS Secrets Manager

✅ Automatic secret sync with External Secrets Operator

✅ Production-ready containers with security hardening

✅ Load balancing and scaling with HPA

✅ Secure ingress with rate limiting and security headers

✅ Health checks and resource management

Next Steps
Add monitoring with Prometheus and Grafana
Implement GitOps with ArgoCD
Set up centralized logging
Add service mesh for advanced traffic management
Complete code: GitHub Repository

Questions? Email: dnkwocha14@gmail.com

Found this helpful? Give it a clap 👏 and follow for more hands-on DevOps tutorials!

Kubernetes
Docker
Grafana
Helm
