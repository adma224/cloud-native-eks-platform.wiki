# Kubernetes Cluster with Full Observability — Project Roadmap

This roadmap is broken down into phases.  
Each phase has a clear goal and concrete deliverables.

---

## Phase 0 — CI/CD Bootstrap + VPC

**Goal:**  
Set up Terraform remote state, GitHub Actions CI/CD with OIDC authentication, and a base VPC with subnets and routing.

**Deliverable:**  
A GitHub repository with CI/CD pipeline running Terraform plan/apply, and a VPC with 2 public and 2 private subnets, IGW, and NAT.

- [x] GitHub repository created with branch protections  
- [x] Terraform, AWS CLI, and Git installed locally  
- [x] S3 bucket for remote state created (versioned, encrypted, public access blocked)  
- [x] DynamoDB table for state locking created  
- [x] Terraform backend configured and initialized  
- [x] AWS provider and default tags defined in Terraform  
- [x] GitHub OIDC IAM role created manually in console with limited policies  
- [x] GitHub Actions environment configured with OIDC role ARN  
- [x] CI workflow created to run Terraform fmt/validate/plan on PR and gated apply on main  
- [x] VPC and subnets implemented with Terraform and applied  
- [x] Internet gateway and public routing configured  
- [x] NAT gateway and private routing configured  
- [x] Subnet attributes configured for public/private separation  

---

## Phase 1 — EKS Infrastructure (Auto Mode on EC2)

**Goal:**  
Provision an Amazon EKS cluster with managed EC2 nodegroup, OIDC provider enabled for IRSA, and kubeconfig connectivity.

**Deliverable:**  
A working EKS cluster with 2 worker nodes, OIDC provider available, and Terraform outputs for cluster connection details.

- [x] EKS cluster created with Terraform  
- [x] Managed EC2 nodegroup provisioned in private subnets  
- [x] Control plane logging enabled to CloudWatch  
- [x] OIDC provider resource created for IRSA  
- [x] Terraform outputs for cluster details (name, endpoint, OIDC URL, kubeconfig)  
- [x] Kubernetes provider configured in Terraform  
- [x] Local kubectl connectivity tested  
- [x] GitHub Actions pipeline confirmed cluster access  
- [x] Pod launched to test internet connectivity from private subnet  

---

## Phase 2 — Base Kubernetes Setup

**Goal:**  
Prepare namespaces, RBAC, and essential observability add-ons using Helm. Ensure metrics targets are running and accessible.

**Deliverable:**  
Namespaces created, RBAC patterns established, and kube-state-metrics and node-exporter deployed via Helm.

- [ ] Namespaces created: `platform`, `observability`, `apps`  
- [ ] RBAC roles and role bindings created for service accounts  
- [ ] Terraform Helm provider configured  
- [ ] Helm release for kube-state-metrics deployed in `observability` namespace  
- [ ] Helm release for node-exporter deployed in `observability` namespace  

---

## Phase 3 — Application Deployment

**Goal:**  
Deploy a simple Flask application containerized and pushed to ECR, running in the `apps` namespace.

**Deliverable:**  
Flask app reachable inside the cluster, exposing `/` and `/metrics`.

- [ ] Flask app containerized and pushed to ECR  
- [ ] Deployment and Service created in Kubernetes  
- [ ] Probes (liveness, readiness) configured  
- [ ] CI/CD pipeline builds and pushes new image to ECR  
- [ ] Pod readiness and service reachability verified  

---

## Phase 4 — Centralized Logging

**Goal:**  
Deploy Fluent Bit as a DaemonSet with IRSA to send logs to CloudWatch, and forward selected log events to SNS topics.

**Deliverable:**  
Pod logs available in CloudWatch Logs with retention, and SNS topic subscription receives selected log messages.

- [ ] IRSA role created for Fluent Bit with CloudWatch Logs and SNS permissions  
- [ ] CloudWatch Log Groups created for cluster and application logs  
- [ ] Fluent Bit DaemonSet deployed via Helm with IRSA annotations  
- [ ] Fluent Bit configured to send logs to CloudWatch  
- [ ] Log group retention configured (30 days)  
- [ ] SNS topic created for critical alerts  
- [ ] CloudWatch Logs subscription filter configured to forward matching logs to SNS  
- [ ] Email subscription confirmed for SNS topic  

---

## Phase 5 — Metrics via ADOT → AMP

**Goal:**  
Deploy ADOT Collector to scrape Prometheus metrics and remote_write to Amazon Managed Service for Prometheus.

**Deliverable:**  
Metrics from kube-state-metrics, node-exporter, and demo app available in AMP.

- [ ] IRSA role created for ADOT Collector with `aps:*` permissions  
- [ ] ADOT Operator deployed in `observability` namespace  
- [ ] ADOT Collector configured with Prometheus receiver  
- [ ] Remote_write to AMP configured  
- [ ] Metrics ingestion confirmed in AMP  

---

## Phase 6 — Dashboards in AMG

**Goal:**  
Configure Amazon Managed Grafana to pull from AMP, CloudWatch, and X-Ray, and import baseline dashboards.

**Deliverable:**  
Grafana dashboards showing cluster health and app metrics.

- [ ] AMG workspace created with Terraform  
- [ ] AMG data sources added for AMP, CloudWatch, and X-Ray  
- [ ] Grafana dashboard imported for cluster health  
- [ ] Grafana dashboard created for application metrics  

---

## Phase 7 — Distributed Tracing with X-Ray

**Goal:**  
Instrument the demo app with OpenTelemetry SDK and send traces to X-Ray via ADOT Collector.

**Deliverable:**  
X-Ray service map shows application traces end-to-end.

- [ ] IRSA role created for ADOT tracing pipeline with X-Ray permissions  
- [ ] ADOT Collector configured with OTLP receiver and X-Ray exporter  
- [ ] Demo app instrumented with OpenTelemetry SDK  
- [ ] Traces confirmed in AWS X-Ray service map  

---

## Phase 8 — Correlation and SLO Dashboards

**Goal:**  
Correlate logs, metrics, and traces, and expose latency/error rate panels in Grafana.

**Deliverable:**  
Trace IDs visible in logs, metrics panels for latency and error rate, and trace data aligned in Grafana.

- [ ] Logging middleware added to inject trace IDs into app logs  
- [ ] Logs with trace IDs confirmed in CloudWatch  
- [ ] Grafana dashboard panels created for latency (p50, p90), request rate, and error rate  
- [ ] Trace data correlated with metrics in Grafana  


