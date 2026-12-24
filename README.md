# Wisecow - Docker, Kubernetes and GitHub Actions

This project containerizes the Wisecow application and deploys it on Kubernetes running on an AWS EC2 instance. GitHub Actions automatically builds and pushes Docker images, then deploys the new image to Kubernetes. Traefik provides HTTPS access.

## Technologies

- AWS EC2 (Ubuntu)
- Docker and Docker Hub
- Kubernetes (K3s)
- GitHub Actions
- Traefik Ingress
- Kubernetes RBAC
- OpenSSL and TLS

## Architecture

```text
Developer pushes code
         |
         v
GitHub Actions builds Docker image
         |
         v
Docker Hub stores image
         |
         v
GitHub Actions deploys image to Kubernetes
         |
         v
Wisecow Deployment (2 replicas)

Browser -- HTTPS --> Traefik Ingress --> Service --> Wisecow Pods
```

## 1. Clone the repository

```bash
git clone https://github.com/pranay051002/wisecow.git
cd wisecow
```

## 2. Containerize the application

Created a Dockerfile using Ubuntu 24.04 and installed the dependencies required by Wisecow, including cowsay, fortune and netcat.

Build and test the image:

```bash
docker build -t wisecow .
docker run -d --name wisecow-test -p 4499:4499 wisecow
curl http://localhost:4499
```

## 3. Push the image to Docker Hub

```bash
docker login
docker tag wisecow pranay051002/wisecow:v2
docker push pranay051002/wisecow:v2
```

## 4. Deploy to Kubernetes

K3s was installed on an AWS EC2 Ubuntu instance. Created:

- `k8s/deployment.yaml`: runs two replicas of Wisecow on container port 4499.
- `k8s/service.yaml`: exposes the application internally on port 80 and forwards traffic to port 4499.

```bash
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl get deployment wisecow
kubectl get svc wisecow
kubectl rollout status deployment/wisecow
```

## 5. Configure GitHub Actions CI/CD

Created `.github/workflows/cicd.yaml` with two jobs:

1. **Build:** Checks out the repository, logs in to Docker Hub and builds and pushes the image using the Git commit SHA and `latest` tags.
2. **Deploy:** Runs after the build succeeds on a self-hosted runner, updates the Kubernetes Deployment image and verifies the rollout.

Configured GitHub repository secrets:

- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`

A self-hosted GitHub Actions runner was installed on the EC2 instance. A Kubernetes service account and restricted RBAC permissions were configured so the runner can update and verify the Wisecow Deployment without using cluster administrator credentials.

The workflow deploys the new container image; infrastructure and Ingress manifests are applied separately by the administrator.

## 6. Configure HTTPS using Traefik

K3s already includes the Traefik Ingress Controller. No additional Ingress Controller was installed.

### Generate a self-signed certificate

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key \
  -out tls.crt \
  -subj "/CN=wisecow.65.0.173.97.nip.io" \
  -addext "subjectAltName=DNS:wisecow.65.0.173.97.nip.io"
```

### Create the Kubernetes TLS Secret

```bash
sudo k3s kubectl create secret tls wisecow-tls \
  --cert=tls.crt --key=tls.key -n default
```

### Apply the Ingress

Created `k8s/ingress.yaml` to route traffic through Traefik to the Wisecow Service using the `wisecow-tls` Secret.

```bash
sudo k3s kubectl apply -f k8s/ingress.yaml
sudo k3s kubectl get ingress wisecow-ingress
```

Only the Ingress manifest was committed to GitHub. Never commit the TLS private key, certificates containing sensitive material, kubeconfig, or access tokens.

## 7. Verify the application

```bash
sudo k3s kubectl get deployment wisecow
sudo k3s kubectl rollout status deployment/wisecow
curl -k https://wisecow.65.0.173.97.nip.io
```

The rollout completed successfully with both replicas ready. The HTTPS test returned the Wisecow application response.

**Application URL:** https://wisecow.65.0.173.97.nip.io

## Repository structure

```text
.
├── .github/workflows/cicd.yaml
├── Dockerfile
├── README.md
├── wisecow.sh
└── k8s/
    ├── deployment.yaml
    ├── service.yaml
    └── ingress.yaml
```

Other upstream files may also be present.

## Important notes

- This is a single-node K3s demonstration on EC2, not an EKS or AWS ALB deployment.
- The TLS certificate is self-signed. HTTPS is encrypted, but browsers will show a trust warning. `curl -k` is used only for this demonstration.
- The application URL depends on the EC2 public IP. If it changes, update the hostname and certificate configuration.
- The self-hosted runner and deployment credentials are intended for this demonstration; production environments require stronger isolation and credential management.
- Stop or terminate unused AWS resources to avoid unnecessary charges.

