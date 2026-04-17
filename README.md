# Werf Example Project

This project demonstrates deploying an nginx container using werf.

## Prerequisites

- werf installed
- Kubernetes cluster access
- Docker (if needed, but not for this example)

## Deployment

1. Initialize git repository if not already:
   ```
   git init
   git add .
   git commit -m "Initial commit"
   ```

2. Deploy using werf:
   ```
   werf converge
   ```

This will deploy a single nginx container to your Kubernetes cluster.

## Structure

- `werf.yaml`: Werf configuration file defining the nginx image from Docker Hub
- `.helm/`: Helm chart directory
  - `Chart.yaml`: Chart metadata
  - `templates/`: Kubernetes manifests
    - `deployment.yaml`: Nginx deployment
    - `service.yaml`: Nginx service