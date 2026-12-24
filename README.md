# Wisecow – DevOps Practical Assignment

## Objective
Containerize the supplied Wisecow application, deploy it on Kubernetes with TLS, and automate image building and deployment using GitHub Actions.

- Original repository: https://github.com/nyrahul/wisecow
- Implementation repository: https://github.com/pranay051002/wisecow
- Docker Hub: `pranay051002/wisecow`

## Architecture

```text
GitHub push → GitHub Actions → Docker build → Docker Hub
                                            ↓
User → HTTPS → Traefik Ingress → ClusterIP Service → 2 Wisecow pods
                                            ↑
                            Self-hosted runner updates Deployment
```

## 1. Infrastructure setup

I created an Ubuntu AWS EC2 instance and upgraded it to `t3.medium` after encountering memory limitations. I installed Docker and K3s, using the K3s Kubernetes CLI (`sudo k3s kubectl`). I allowed ports 80 and 443 for application access and configured SSH access for administration.

## 2. Containerization

I cloned the provided source repository and inspected the application script. I created a Dockerfile using Ubuntu 24.04 and installed the application dependencies, including cowsay, fortune and netcat. The application listens on port 4499.

```bash
docker build -t wisecow .
docker run -d --name wisecow -p 4499:4499 wisecow
```

I built and tested the image before deploying it, then pushed version `v2` to Docker Hub as `pranay051002/wisecow:v2`.

## 3. Kubernetes deployment

I created Kubernetes Deployment and ClusterIP Service manifests under `k8s/`. The deployment runs two replicas, and the service maps port 80 to container port 4499.

```bash
sudo k3s kubectl get nodes
sudo k3s kubectl get deployments
sudo k3s kubectl get pods
sudo k3s kubectl get services
```

The deployment was verified with both replicas ready.

## 4. TLS and Ingress

I generated a self-signed certificate for the test hostname using OpenSSL, including the hostname in the Subject Alternative Name. I stored the certificate and private key in a Kubernetes TLS secret named `wisecow-tls`. I created a Traefik Ingress routing HTTPS traffic to the Wisecow service.

```bash
sudo k3s kubectl apply -f k8s/ingress.yaml
sudo k3s kubectl get ingress
curl -k https://wisecow.65.0.173.97.nip.io
```

The HTTPS request returned the application response. The `-k` flag bypasses certificate trust verification because this is a self-signed test certificate, not a publicly trusted certificate.

To avoid permanently hardcoding the EC2 address in the manifest, I replaced the hostname with `${APP_HOST}` and rendered it using `envsubst`:

```bash
export APP_HOST='wisecow.65.0.173.97.nip.io'
envsubst '${APP_HOST}' < k8s/ingress.yaml | sudo k3s kubectl apply -f -
```

This is manual parameterization, not automatic IP discovery. If the EC2 public IP changes, the hostname and certificate must be updated and the TLS secret recreated. An Elastic IP and trusted certificate would be appropriate improvements for a persistent public endpoint.

## 5. GitHub Actions CI/CD

I created a GitHub Actions workflow with two stages:

1. **Build and push:** checkout source, authenticate to Docker Hub using GitHub secrets, build the image, tag it with the commit SHA and `latest`, and push it to Docker Hub.
2. **Deploy:** use a self-hosted runner on the EC2 instance to update the Kubernetes Deployment image and verify the rollout.

I registered the self-hosted runner with the repository. The deployment updates the application image using Kubernetes rather than recreating the cluster. The workflow was executed successfully.

## 6. Kubernetes RBAC

I created a dedicated `github-deployer` service account and configured restricted RBAC access for the Wisecow deployment. The runner uses a separate kubeconfig and a temporary service-account token instead of full administrator credentials. I corrected the required deployment listing permissions during testing.

The temporary token must be rotated before expiry. A self-hosted runner on a public repository also requires appropriate workflow execution restrictions to prevent untrusted code from running on the host.

## 7. Final verification

```bash
sudo k3s kubectl get deployment wisecow
sudo k3s kubectl rollout status deployment/wisecow --timeout=10s
```

Observed output:

```text
NAME      READY   UP-TO-DATE   AVAILABLE
wisecow   2/2     2            2

deployment "wisecow" successfully rolled out
```

Verified:

- Docker image built and pushed successfully.
- Kubernetes deployment running with two ready replicas.
- HTTPS application response received through Traefik.
- GitHub Actions build and deployment completed successfully.

Test endpoint at the time of verification: `https://wisecow.65.0.173.97.nip.io` (not guaranteed to remain available after stopping or restarting EC2).

## 8. Challenges and solutions

| Challenge | Solution |
|---|---|
| Insufficient instance memory | Upgraded to t3.medium |
| CI/CD Kubernetes permission errors | Adjusted restricted RBAC permissions |
| Secure external access | Configured TLS secret and Traefik Ingress |
| Changing EC2 public IP | Parameterized Ingress hostname with envsubst |

## 9. Limitations and cleanup

This is a single-node assessment environment, not a highly available production cluster. The TLS certificate is self-signed, and the deployment workflow updates the image rather than automatically reconciling all Kubernetes manifests. Stop or terminate unused EC2 resources after evaluation to avoid unnecessary charges.

## Conclusion

I successfully containerized the Wisecow application, deployed it to Kubernetes on AWS EC2, enabled HTTPS through Traefik, and automated image building and rolling deployment with GitHub Actions. I verified the deployment and application response in the assessment environment.

