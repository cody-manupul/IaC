# Tekton CI/CD Pipeline for Blog Application

This directory contains Tekton pipeline resources for building and deploying the blog application.

## Architecture

```
Gogs (Source) → Tekton Pipeline → Local Registry → Kubernetes Deployment
```

## Components

- **00-rbac.yaml**: ServiceAccount and RBAC permissions
- **01-pvc.yaml**: PersistentVolumeClaim for workspace
- **02-task-git-clone.yaml**: Task to clone git repository from Gogs
- **03-task-buildah.yaml**: Task to build and push container image
- **04-task-kubectl-deploy.yaml**: Task to deploy to Kubernetes
- **05-pipeline.yaml**: Pipeline definition
- **06-pipelinerun.yaml**: PipelineRun to execute the pipeline

## Pipeline Flow

1. **fetch-source**: Clone source code from Gogs
2. **build-and-push**: Build Docker image and push to local registry (10.0.2.15:5000)
3. **deploy-to-k8s**: Deploy to Kubernetes using kubectl

## Quick Start

```bash
# Apply all resources
kubectl apply -f 00-rbac.yaml
kubectl apply -f 01-pvc.yaml
kubectl apply -f 02-task-git-clone.yaml
kubectl apply -f 03-task-buildah.yaml
kubectl apply -f 04-task-kubectl-deploy.yaml
kubectl apply -f 05-pipeline.yaml

# Run the pipeline
kubectl apply -f 06-pipelinerun.yaml

# Watch pipeline execution
tkn pipelinerun logs blog-app-pipeline-run -f

# Check status
tkn pipelinerun list
tkn pipelinerun describe blog-app-pipeline-run
```

## Monitor Progress

```bash
# Watch all pods
kubectl get pods -w

# Check pipeline run status
kubectl get pipelinerun

# View logs
kubectl logs -l tekton.dev/pipelineRun=blog-app-pipeline-run --all-containers=true -f
```

## Verify Deployment

```bash
# Check deployment
kubectl get deployment hello-app
kubectl get pods -l app=hello-app
kubectl get svc hello-app

# Test application
kubectl port-forward svc/hello-app 8080:80
curl http://localhost:8080
```

## Parameters

You can customize the pipeline by editing parameters in `06-pipelinerun.yaml`:

- `git-url`: Gogs repository URL
- `git-revision`: Branch/tag to checkout
- `image-name`: Container image name
- `image-tag`: Container image tag

## Troubleshooting

```bash
# Check PVC status
kubectl get pvc pipeline-workspace-pvc

# Check task pods
kubectl get pods -l tekton.dev/task

# Describe pipeline run for errors
kubectl describe pipelinerun blog-app-pipeline-run
```
