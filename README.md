# GitOps-Based Kubernetes CI/CD Platform

A hands-on DevOps project demonstrating automated testing, container image publishing, GitOps-based Kubernetes deployment, and application and infrastructure monitoring.

## Overview

This project implements a CI/CD workflow for a Python Flask application using GitHub Actions, Docker, GitHub Container Registry (GHCR), Helm, and Argo CD. Prometheus collects metrics from the Kubernetes environment, while Grafana provides dashboards for monitoring application pods and node resource usage.

The project demonstrates how application changes can move from source control to a container image and then into a Kubernetes deployment through GitOps.

## Architecture

```mermaid
flowchart TD
    A[Developer] -->|Push code| B[GitHub Repository]

    subgraph CI[Continuous Integration - GitHub Actions]
        C[Python Syntax and Pytest]
        D[Docker Image Build]
        E[Container Smoke Tests]
        F[Trivy Security Scan]
        C --> D --> E --> F
    end

    B --> C
    F -->|Publish image| G[GitHub Container Registry]
    G -->|After successful publish, update tag| H[Helm Values in Git]

    subgraph CD[GitOps Continuous Delivery]
        I[Argo CD]
    end

    H -->|Monitor desired state| I

    subgraph K8S[Kubernetes - Minikube]
        J[Deployment]
        K[Flask Application - 2 Replicas]
        L[NodePort Service]
        J --> K
        L -->|Route traffic| K
    end

    I -->|Synchronize manifests| J
    G -->|Pull container image| K

    subgraph OBS[Observability]
        M[Prometheus]
        N[Grafana Dashboard]
        M --> N
    end

    K -->|Workload metrics| M
    O[Node and Cluster Metrics] --> M
```

## Grafana Monitoring Dashboard

The platform includes a Grafana dashboard powered by Prometheus metrics collected from the local Kubernetes environment.

The dashboard tracks:

- Application pod CPU and memory usage
- Desired versus available application replicas
- Minikube node CPU and memory utilization
- Application pod restarts over the last hour

![GitOps Kubernetes Platform Grafana Dashboard](./docs/images/Screenshot%202026-10-28%20015406.png)

The dashboard provides visibility into workload health and resource utilization during deployment and testing.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python and Flask | Application and HTTP endpoints |
| Pytest | Automated tests |
| Docker | Containerization |
| Gunicorn | Production-style WSGI application server |
| GitHub Actions | CI automation |
| GitHub Container Registry | Container image storage |
| Kubernetes | Container orchestration |
| Helm | Kubernetes application packaging and configuration |
| Argo CD | GitOps continuous delivery |
| Prometheus | Metrics collection and querying |
| Grafana | Monitoring dashboards |
| Minikube | Local Kubernetes environment |

## Application Endpoints

- `/` — Returns application information and version as JSON.
- `/health` — Returns a health status response with HTTP 200.

The application runs using Gunicorn inside the Docker container.


## CI/CD and GitOps Workflow

1. A developer pushes application changes to GitHub.
2. GitHub Actions runs Python syntax checks and automated tests.
3. The workflow builds the Docker image.
4. A temporary container is started, and smoke tests validate `/health` and `/`.
5. Trivy scans the built image for HIGH and CRITICAL vulnerabilities, with unfixed vulnerabilities ignored.
6. On pushes to `main`, the workflow publishes the versioned image to GitHub Container Registry (GHCR).
7. GitHub Actions updates the image tag in the Helm chart values file.
8. Argo CD monitors the configured Git repository and Helm chart path.
9. Argo CD reconciles the desired configuration with Kubernetes.
10. Kubernetes runs the application replicas and uses the configured health probes.

The image tag is tied to the source commit, making the deployed image traceable to a specific revision.


## Kubernetes Deployment

The Helm chart is located in `gitops-app/`. It defines the application resources and configuration used by Argo CD.

The deployment includes:

- A Kubernetes Deployment for the Flask application.
- Two desired application replicas.
- A Kubernetes Service for application access.
- Startup, readiness, and liveness probes using `/health`.
- CPU and memory requests and limits for each application container.
- Configurable replica count through Helm values.
- A NodePort Service for local application access.
- A configurable container image repository and tag.

The Argo CD Application manifest is located at `argocd-application.yaml`.

## GitOps Synchronization Policy

Argo CD monitors the `main` branch and the `gitops-app/` Helm chart
for desired-state changes.

| Setting | Configuration |
|---|---|
| Automated synchronization | Enabled |
| Self-healing | Disabled |
| Automatic pruning | Disabled |
| Target namespace | default |

Automated synchronization applies Git configuration changes to
Kubernetes. With self-healing disabled, live configuration drift
is not automatically corrected solely because of that drift.
With pruning disabled, resources removed from Git are not
automatically deleted during synchronization.

These settings retain manual control over drift correction and
resource deletion.

## Monitoring and Observability

The monitoring stack is installed in the `monitoring` namespace using the `kube-prometheus-stack` Helm chart.

The Grafana dashboard, **GitOps Kubernetes Platform**, contains seven panels:

1. Application pod CPU usage.
2. Application pod memory usage.
3. Available application replicas.
4. Desired application replicas.
5. Minikube node CPU usage.
6. Minikube node memory usage.
7. Application pod restarts over the last hour.

Prometheus queries can also be used to inspect Kubernetes workload and node metrics.

The monitoring configuration used for installation is stored in `monitoring-values.yaml`.

## Reliability Validation

The application was validated in a local Minikube environment using
health checks, sequential HTTP requests, and a controlled pod deletion.

| Validation | Observed result |
|---|---|
| Application replicas | 2/2 available |
| Sequential health requests | 100/100 successful |
| Average response time | 32.8 ms |
| P95 response time | 78 ms |
| Controlled pod recovery | 7.65 seconds |
| Pod restarts after recovery | 0 |

The recovery measurement includes the pod deletion and rollout status
verification commands. These results reflect a local test environment
and do not establish production-scale performance or node-level
failover guarantees.

## Challenges and Troubleshooting

### 1. Monitoring Stack Resource Constraints

**Challenge:** Grafana experienced liveness-probe failures and container restarts during initial setup.

**Resolution:** Adjusted Grafana resource allocations and liveness-probe timing, then verified that the pod reached a healthy running state.

**Learning:** Kubernetes resource configuration and health-probe timing must account for application startup and runtime requirements.

### 2. Git Synchronization in the CI/CD Workflow

**Challenge:** A Git push was rejected after the CI workflow updated the Helm image tag on the remote branch.

**Resolution:** Pulled and reconciled the remote changes before pushing the local commit successfully.

**Learning:** CI automation that commits deployment configuration introduces additional Git synchronization considerations. Keeping application source and deployment configuration traceable is important in GitOps workflows.

### 3. Prometheus Query Development

**Challenge:** Monitoring application health required identifying the appropriate Kubernetes and container metrics rather than relying on a single metric.

**Resolution:** Developed PromQL queries for CPU usage, memory usage, replica availability, desired replica count, node utilization, and pod restarts.

**Learning:** Useful observability requires selecting metrics that answer specific operational questions, not simply collecting metrics without context.

### 4. Container Runtime Configuration

**Challenge:** The application needed a more production-oriented way to serve HTTP requests inside its container.

**Resolution:** Configured Gunicorn with two workers and validated application endpoints and server logs.

**Learning:** Containerizing an application involves both packaging the application and choosing an appropriate process for serving requests.

## Repository Structure

```text

├── .github/
│   └── workflows/
│       └── ci.yml
├── app/
│   ├── app.py
│   └── requirements.txt
├── docs/
│   └── images/
│       └── Screenshot 2026-10-28 015406.png
├── gitops-app/
│   ├── templates/
│   ├── Chart.yaml
│   └── values.yaml
├── k8s/
├── scripts/
│   └── smoke-test.ps1
├── tests/
├── Dockerfile
├── .dockerignore
├── .gitignore
├── argocd-application.yaml
├── monitoring-values.yaml
└── README.md

```

## Local Development

### Prerequisites

- Git
- Python 3.12 or compatible Python environment
- Docker
- kubectl
- Minikube
- Helm

Argo CD and the monitoring stack are required for the full GitOps and observability workflow.

### Run the application tests

From the repository root:

```bash
python -m pytest -v
```

### Build the Docker image

```bash
docker build -t gitops-k8s-platform:local .
```

### Run the container

```bash
docker run --rm -p 5000:5000 gitops-k8s-platform:local
```

In another terminal, test the endpoints:

```bash
curl http://localhost:5000/
curl http://localhost:5000/health
```

### Validate the Helm chart

```bash
helm lint ./gitops-app
```

### Run the Kubernetes smoke test

With the application deployed and the Kubernetes cluster running, start a port-forward in one PowerShell terminal:

```powershell
kubectl port-forward svc/gitops-app 8081:5000
```

Keep that terminal open. In a second PowerShell terminal, run the smoke-test script from the repository root:

```powershell
.\scripts\smoke-test.ps1
```

The script checks the `/health` endpoint, verifies the application identity, and confirms that a version is returned.

The CI pipeline separately tests the built Docker container before the Trivy scan.


### Inspect Kubernetes resources

With the local Kubernetes cluster running:

```bash
kubectl get pods
kubectl get deployments
kubectl get services
kubectl get pods -n monitoring
```

## Future Improvements

- Add automated deployment smoke tests after rollout.
- Configure application-specific Prometheus metrics and scraping.
- Introduce alerting rules and notification integrations.
- Add dependency scanning and expand security policies beyond the current Trivy vulnerability gate.
- Configure persistent storage and resource-aware monitoring for longer-running environments.
- Explore automated rollback strategies and progressive delivery.

## Project Goals

This project is intended to demonstrate practical experience with containerization, CI automation, Kubernetes deployment, GitOps reconciliation, Helm-based configuration, and monitoring.

The platform is deployed and validated in a local Minikube environment, demonstrating a production-oriented GitOps delivery workflow.
