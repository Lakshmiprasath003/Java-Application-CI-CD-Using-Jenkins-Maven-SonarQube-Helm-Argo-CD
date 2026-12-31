
# Java Application CI/CD Using Jenkins, Maven, SonarQube, Helm & Argo CD

## Project Overview

This project demonstrates an end-to-end CI/CD pipeline for a Java Spring Boot Habit Tracker application using Jenkins for Continuous Integration and Argo CD for GitOps-based Continuous Deployment.

The application is containerized using Docker, published to Docker Hub, and deployed to Kubernetes using Helm with multiple replicas, health probes, resource management, and security configurations.

## Technology Stack

| Technology | Purpose |
|---|---|
| Java 21 | Application development |
| Spring Boot | Backend application framework |
| Maven | Build, testing and packaging |
| Git & GitHub | Source code and version control |
| Jenkins | Continuous Integration |
| SonarQube | Static code analysis and Quality Gate |
| Docker | Application containerization |
| Docker Hub | Container image registry |
| Helm | Kubernetes application packaging |
| Kubernetes | Container orchestration |
| Argo CD | GitOps Continuous Deployment |
| Metrics Server | CPU and memory monitoring |


## CI/CD Architecture

```mermaid
flowchart TD
    A[GitHub - Java Spring Boot Application]

    subgraph CI[Continuous Integration]
        B[Jenkins Pipeline]
        C[Maven Build and Testing]
        D[SonarQube Analysis]
        E{Quality Gate}
        F[Docker Multi-stage Build]
        G[Docker Hub - Versioned Image]
        X[Stop Pipeline]

        B --> C --> D --> E
        E -->|Passed| F --> G
        E -->|Failed| X
    end

    A --> B
    G --> H[Update Helm Image Tag]
    H --> I[GitHub Deployment Configuration]

    subgraph CD[GitOps Continuous Deployment]
        J[Argo CD - Auto Sync]
        K[Helm Kubernetes Deployment]
        L[Application Pod 1]
        M[Application Pod 2]
        N[LoadBalancer - Port 8080]
        O[ConfigMap]
        P[Kubernetes Secret]
        Q[Metrics Server]

        J --> K
        K --> L
        K --> M
        N --> L
        N --> M
        O --> L
        O --> M
        P --> L
        P --> M
        Q -. Monitoring .-> L
        Q -. Monitoring .-> M
    end

    I --> J
    U[User Browser] --> N

    classDef github fill:#24292e,color:#fff
    classDef jenkins fill:#d33833,color:#fff
    classDef maven fill:#8b5cf6,color:#fff
    classDef sonar fill:#4e9bcd,color:#fff
    classDef docker fill:#2496ed,color:#fff
    classDef argo fill:#ef7b4d,color:#fff
    classDef k8s fill:#326ce5,color:#fff
    classDef success fill:#16a34a,color:#fff

    class A,I github
    class B jenkins
    class C maven
    class D sonar
    class F,G docker
    class J argo
    class K,L,M,N k8s
    class E success
```

```



## CI/CD Workflow

```mermaid
flowchart TD
    A[GitHub Source Code] --> B[Jenkins CI Pipeline]
    B --> C[Maven Build and Unit Testing]
    C --> D[SonarQube Analysis]
    D --> E{Quality Gate}
    E -->|Passed| F[Application Packaging]
    E -->|Failed| X[Stop Pipeline]
    F --> G[Docker Build]
    G --> H[Docker Hub]
    H --> I[Update Helm Values]
    I --> J[GitHub Commit and Push]
    J --> K[Argo CD Auto Sync]
    K --> L[Kubernetes Deployment]
    L --> M[LoadBalancer Service]
    M --> N[Habit Tracker Application]

    classDef github fill:#24292e,color:#fff
    classDef ci fill:#d33833,color:#fff
    classDef docker fill:#2496ed,color:#fff
    classDef argo fill:#ef7b4d,color:#fff
    classDef kubernetes fill:#326ce5,color:#fff
    classDef success fill:#16a34a,color:#fff

    class A,J github
    class B ci
    class G,H docker
    class K argo
    class L,M kubernetes
    class N success
```



## Repository Structure

```text
HabitApp/
├── src/
│   ├── main/
│   └── test/
├── habit-tracker/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│       ├── deployment.yaml
│       ├── service.yaml
│       ├── configmap.yaml
│       ├── serviceaccount.yaml
│       └── ingress.yaml
├── argocd/
│   └── application.yaml
├── Dockerfile
├── .dockerignore
├── Jenkinsfile
├── pom.xml
├── sonar-project.properties
└── README.md
```

## Jenkins CI Pipeline

The Declarative Jenkins Pipeline includes the following stages:

| Stage | Description |
|---|---|
| Checkout | Retrieve source code |
| Maven Build | Compile Java application |
| Unit Testing | Execute application tests |
| SonarQube Analysis | Analyze source code and validate Quality Gate |
| Package Application | Generate executable JAR |
| Docker Build | Build container image |
| Docker Push | Publish versioned image |
| Update Helm Values | Update deployment image tag |
| Git Commit and Push | Publish deployment configuration |

### Verified Pipeline Results

- Jenkins Build Number: 15
- Maven Build: SUCCESS
- Tests Executed: 1
- Test Failures: 0
- Test Errors: 0
- SonarQube Quality Gate: PASSED
- Docker Image Push: SUCCESS
- GitHub Configuration Update: SUCCESS
- Final Pipeline Status: SUCCESS

## Docker Configuration

The application uses a multi-stage Docker build.

- Maven and Java 21 for the build stage.
- Eclipse Temurin Java 21 JRE for the runtime stage.
- Non-root container execution.
- Application exposed on port 8080.
- .dockerignore for excluding unnecessary files.
- No hardcoded credentials in the Dockerfile.

### Docker Hub Repository

https://hub.docker.com/r/laks03doc/habit-tracker

### Image Versioning

```text
laks03doc/habit-tracker:14
laks03doc/habit-tracker:15
```

Image tags are automatically generated using Jenkins build numbers.

## Kubernetes Architecture

```mermaid
flowchart TD
    U[User Browser] --> LB[LoadBalancer Service - Port 8080]

    LB --> P1[Habit Tracker Pod 1]
    LB --> P2[Habit Tracker Pod 2]

    CM[ConfigMap] --> P1
    CM --> P2

    S[Kubernetes Secret] --> P1
    S --> P2

    AC[Argo CD] --> D[Kubernetes Deployment]

    D --> P1
    D --> P2

    MS[Metrics Server] -. Monitoring .-> P1
    MS -. Monitoring .-> P2
```

## Helm and Kubernetes Configuration

The reusable Helm chart manages:

- Kubernetes Deployment.
- Two application replicas.
- LoadBalancer Service.
- ConfigMap integration.
- Existing Kubernetes Secret reference.
- ServiceAccount configuration.
- CPU and memory requests and limits.
- Liveness and readiness probes.
- Rolling update strategy.
- Container security context.

### Resource Configuration

| Resource | Request | Limit |
|---|---|---|
| CPU | 100m | 500m |
| Memory | 256Mi | 512Mi |

### Health Probes

| Configuration | Liveness | Readiness |
|---|---|---|
| Path | / | / |
| Initial Delay | 90 seconds | 30 seconds |
| Period | 10 seconds | 10 seconds |
| Timeout | 5 seconds | 5 seconds |
| Failure Threshold | 3 | 3 |

### Rolling Update Strategy

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

This strategy maintains available replicas while replacing application pods during deployment.

## Argo CD — GitOps Deployment

Argo CD continuously monitors the Helm chart configuration in the GitHub repository.

| Configuration | Value |
|---|---|
| Application Name | habit-app |
| Source Branch | main |
| Helm Chart Path | habit-tracker |
| Destination Namespace | default |
| Automatic Sync | Enabled |
| Sync Status | Synced |
| Health Status | Healthy |

The Argo CD Application manifest is available at:

```text
argocd/application.yaml
```

## Security Implementation

The project implements the following security practices:

- Jenkins Credentials Manager for sensitive credentials.
- Docker Hub authentication using stored credentials.
- GitHub authentication using Jenkins credentials.
- SonarQube token management.
- Non-root container execution.
- Disabled privilege escalation.
- Dropped Linux capabilities.
- Disabled automatic ServiceAccount token mounting.
- Kubernetes Secret injection.
- No actual secret values committed in deployment configuration.

The Kubernetes Secret is provisioned separately from the Git repository. Secret injection was demonstrated without displaying the secret value.

The provided application does not require authentication credentials, so the injected secret is a security demonstration rather than an application authentication mechanism.

## Application Deployment

### Prerequisites

- Docker Desktop
- Kubernetes cluster
- Git
- Helm
- kubectl
- Jenkins
- SonarQube
- Argo CD
- Docker Hub account

### Clone the Repository

```bash
git clone https://github.com/Lakshmiprasath003/Java-Application-CI-CD-Using-Jenkins-Maven-SonarQube-Helm-Argo-CD.git

cd Java-Application-CI-CD-Using-Jenkins-Maven-SonarQube-Helm-Argo-CD
```

### Create Kubernetes Secret

Run the following command in PowerShell before deploying to a new cluster:

```powershell
kubectl create secret generic habit-tracker-secret --from-literal=APP_SECRET_KEY="$([guid]::NewGuid().ToString('N'))"
```

### Validate Helm Chart

```bash
helm lint habit-tracker
```

### Deploy Using Argo CD

After installing Argo CD:

```bash
kubectl apply -f argocd/application.yaml
```

### Verify Deployment

```bash
kubectl get deployments
kubectl get pods
kubectl get svc
kubectl get applications -n argocd
```

## Deployment and Rollback

A new application image was deployed through the Jenkins and Argo CD GitOps workflow.

### Deployment Demonstration

```text
Version 14 → Version 15
```

### Rollback Demonstration

```text
Version 15 → Version 14
```

The rollback was performed by updating the Helm image tag in GitHub and allowing Argo CD to synchronize the desired configuration.

### Verified Rollback Results

- Previous image version restored.
- Two application pods running.
- Zero pod restarts at verification.
- Argo CD synchronization successful.
- Argo CD application health: Healthy.

## Monitoring and Logging

Kubernetes Metrics Server was configured to monitor pod and node resource utilization.

### Monitoring Commands

```bash
kubectl top pods
kubectl top nodes
kubectl get pods
kubectl logs deployment/habit-app-habit-tracker --tail=30
```

### Observed Resource Utilization

| Component | CPU Usage | Memory Usage |
|---|---|---|
| Application Pod 1 | 5m | 122Mi |
| Application Pod 2 | 6m | 126Mi |
| Kubernetes Node | 594m | 1844Mi |

These values represent a captured monitoring snapshot.

## Troubleshooting and Resolutions

| Issue | Resolution |
|---|---|
| CrashLoopBackOff | Increased liveness and readiness probe startup allowances |
| LoadBalancer External IP Pending | Released conflicting host port 8080 and triggered reconciliation |
| Argo CD Revision Delay | Refreshed repository reconciliation |
| Metrics API Unavailable | Installed Kubernetes Metrics Server |
| Kubelet TLS Certificate Error | Applied a local-development TLS verification workaround |

The Metrics Server TLS workaround is intended only for the local development cluster. Production environments should use trusted kubelet certificates.

## Application Access

| Service | URL |
|---|---|
| Habit Tracker | http://localhost:8080 |
| Jenkins | http://localhost:8081 |
| SonarQube | http://localhost:9000 |

The application is hosted in a local Docker Desktop Kubernetes environment. These URLs are accessible from the configured local machine and are not publicly hosted endpoints.

## Project Evidence

The following evidence can be collected for project evaluation:

- Jenkins successful pipeline execution.
- Maven build and test results.
- SonarQube Quality Gate.
- Docker Hub versioned images.
- Kubernetes deployment and running pods.
- LoadBalancer service configuration.
- Argo CD Healthy and Synced status.
- ConfigMap environment variable verification.
- Kubernetes Secret injection verification.
- Rolling deployment and rollback results.
- CPU and memory monitoring.
- Application dashboard.

## Known Limitations

- The provided Habit Tracker application uses in-memory data storage.
- Data is not shared between application replicas.
- Application restarts can result in data loss.
- A persistent shared database is recommended for production use.
- Continuous HTTP availability during rolling updates has not been independently measured.
- The local Kubernetes environment is not a production cloud cluster.

## Learning Outcomes

Through this project, I gained hands-on experience in:

- Building end-to-end CI/CD pipelines.
- Java application build automation.
- Static code analysis and Quality Gate enforcement.
- Docker multi-stage builds and image versioning.
- Kubernetes application deployment.
- Helm chart configuration.
- GitOps-based Continuous Deployment using Argo CD.
- Kubernetes security and configuration management.
- Rolling updates and rollback strategies.
- Infrastructure monitoring and troubleshooting.

## Conclusion

This project demonstrates a production-oriented DevOps workflow by integrating Continuous Integration, containerization, Kubernetes orchestration, GitOps deployment, security practices, and resource monitoring in a local development environment.

## Author

**Lakshmi Prasath B**

DevOps & Cloud Enthusiast

GitHub: https://github.com/Lakshmiprasath003

## Acknowledgement

Original Habit Tracker application provided by GUVI.

Source Repository:
https://github.com/Vennilavanguvi/HabitApp
