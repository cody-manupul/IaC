# Tekton CI/CD Pipeline Architecture

## 전체 아키텍처 다이어그램

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          Master Node (10.0.2.15)                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                               │
│  ┌──────────────┐        ┌──────────────┐        ┌──────────────┐          │
│  │   Podman     │        │   Podman     │        │  Kubernetes  │          │
│  │              │        │              │        │              │          │
│  │  ┌────────┐  │        │  ┌────────┐  │        │  ┌────────┐  │          │
│  │  │  Gogs  │  │        │  │Registry│  │        │  │ Tekton │  │          │
│  │  │  :3000 │  │        │  │ :5000  │  │        │  │Pipeline│  │          │
│  │  └────────┘  │        │  └────────┘  │        │  └────────┘  │          │
│  └──────────────┘        └──────────────┘        └──────────────┘          │
│         │                        │                        │                  │
└─────────┼────────────────────────┼────────────────────────┼─────────────────┘
          │                        │                        │
          ▼                        ▼                        ▼

┌─────────────────────────────────────────────────────────────────────────────┐
│                              CI/CD Pipeline Flow                             │
└─────────────────────────────────────────────────────────────────────────────┘

   ┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
   │  Step 1  │────▶│  Step 2  │────▶│  Step 3  │────▶│  Step 4  │
   │Git Clone │     │  Build   │     │   Push   │     │  Deploy  │
   └──────────┘     └──────────┘     └──────────┘     └──────────┘
        │                 │                 │                │
        ▼                 ▼                 ▼                ▼
   
   Fetch from         Build with        Push to          Apply to
     Gogs             Buildah          Registry         Kubernetes
   (Port 3000)       (Container)      (Port 5000)      (Deployment)


┌─────────────────────────────────────────────────────────────────────────────┐
│                            Worker Nodes                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                               │
│  ┌────────────────────────┐         ┌────────────────────────┐             │
│  │   k8s-node01           │         │   k8s-node02           │             │
│  │   (10.0.2.16)          │         │   (10.0.2.17)          │             │
│  │                        │         │                        │             │
│  │  ┌──────────────────┐  │         │  ┌──────────────────┐  │             │
│  │  │  hello-app Pod   │  │         │  │  hello-app Pod   │  │             │
│  │  │  Version: 1.0.0  │  │         │  │  Version: 1.0.0  │  │             │
│  │  │  Status: Running │  │         │  │  Status: Running │  │             │
│  │  └──────────────────┘  │         │  └──────────────────┘  │             │
│  │                        │         │                        │             │
│  └────────────────────────┘         └────────────────────────┘             │
│                                                                               │
└─────────────────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
                    ┌────────────────────────┐
                    │   NodePort Service     │
                    │   Port: 31808          │
                    │   External Access      │
                    └────────────────────────┘
```

## 파이프라인 실행 흐름 상세

```
┌─────────────────────────────────────────────────────────────────┐
│ 1️⃣  Git Clone Task                                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Container: alpine/git:latest                                   │
│  Action: git clone http://10.0.2.15:3000/gogs-admin/blog.git   │
│  Output: /workspace/source/                                     │
│                                                                  │
│  Status: ✅ Completed                                           │
└─────────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│ 2️⃣  Build & Push Task                                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Container: quay.io/buildah/stable:latest                       │
│                                                                  │
│  Build:                                                          │
│    FROM golang:1.21-alpine AS builder                           │
│    WORKDIR /app                                                  │
│    COPY main.go .                                                │
│    RUN CGO_ENABLED=0 go build -o hello-app main.go             │
│                                                                  │
│  Output Image: 10.0.2.15:5000/hello-app:v1.0.0                 │
│                                                                  │
│  Push to: https://10.0.2.15:5000 (insecure registry)           │
│                                                                  │
│  Status: ✅ Completed                                           │
└─────────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│ 3️⃣  Deploy Task                                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Container: alpine/k8s:1.28.3                                   │
│  Action: kubectl apply -f k8s-deployment.yaml                   │
│                                                                  │
│  Resources Created:                                              │
│    - Deployment: hello-app (replicas: 2)                        │
│    - Service: hello-app (NodePort: 31808)                       │
│                                                                  │
│  Status: ✅ Completed                                           │
└─────────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│ 4️⃣  Running Application                                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Pods:                                                           │
│    • hello-app-6c5887b5f-8bqrn    (k8s-node01)  ✅ Running     │
│    • hello-app-6c5887b5f-vvlb6    (k8s-node02)  ✅ Running     │
│                                                                  │
│  Service Endpoints:                                              │
│    • Internal: http://hello-app:80                              │
│    • External: http://10.0.2.15:31808                           │
│                                                                  │
│  Response:                                                       │
│    Hello from Tekton Pipeline!                                  │
│    Hostname: hello-app-6c5887b5f-8bqrn                          │
│    Version: 1.0.0                                                │
│                                                                  │
│  Status: ✅ Running                                             │
└─────────────────────────────────────────────────────────────────┘
```

## 기술 스택

```
┌──────────────────────┐  ┌──────────────────────┐  ┌──────────────────────┐
│   Source Control     │  │   Container Tools    │  │    Orchestration     │
├──────────────────────┤  ├──────────────────────┤  ├──────────────────────┤
│                      │  │                      │  │                      │
│   🦫 Gogs           │  │   🐳 Podman         │  │   ☸️  Kubernetes     │
│   Git Server         │  │   Container Runtime  │  │   v1.32.9            │
│   Port: 3000         │  │                      │  │                      │
│                      │  │   📦 Registry        │  │   🔧 CRI-O           │
│   👤 gogs-admin      │  │   Image Storage      │  │   Container Runtime  │
│   📁 blog.git        │  │   Port: 5000         │  │   v1.30.14           │
│                      │  │                      │  │                      │
│                      │  │   🔨 Buildah         │  │   🔄 Tekton          │
│                      │  │   Image Builder      │  │   Pipeline v1.5.0    │
│                      │  │                      │  │                      │
└──────────────────────┘  └──────────────────────┘  └──────────────────────┘
```

## 파이프라인 실행 통계

```
┌─────────────────────────────────────────────────────────────────┐
│                    Pipeline Execution Summary                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Pipeline Name:   blog-app-pipeline                             │
│  Status:          ✅ Succeeded                                  │
│  Duration:        ~3 minutes                                    │
│  Tasks Executed:  3/3                                           │
│                                                                  │
│  ┌────────────────────┬───────────┬──────────┬────────────┐    │
│  │ Task               │ Duration  │ Status   │ Retries    │    │
│  ├────────────────────┼───────────┼──────────┼────────────┤    │
│  │ fetch-source       │ ~30s      │ ✅       │ 0          │    │
│  │ build-and-push     │ ~120s     │ ✅       │ 0          │    │
│  │ deploy-to-k8s      │ ~30s      │ ✅       │ 0          │    │
│  └────────────────────┴───────────┴──────────┴────────────┘    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## 주요 구성 요소

```
📋 Tekton Resources Created:
├── 00-rbac.yaml                 (ServiceAccount & RBAC)
├── 01-pvc.yaml                  (PersistentVolume & PVC)
├── 02-task-git-clone.yaml       (Git Clone Task)
├── 03-task-buildah.yaml         (Build & Push Task)
├── 04-task-kubectl-deploy.yaml  (Deploy Task)
├── 05-pipeline.yaml             (Pipeline Definition)
└── 06-pipelinerun.yaml          (Pipeline Execution)

🎯 Application Files:
├── main.go                      (Go Web Application)
├── Dockerfile                   (Multi-stage Build)
├── k8s-deployment.yaml          (K8s Manifests)
└── README.md                    (Documentation)
```

## 네트워크 구성

```
┌─────────────────────────────────────────────────────────────────┐
│                        Network Topology                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Master Node: 10.0.2.15                                         │
│  ├── Gogs:            :3000                                     │
│  ├── Registry:        :5000 (HTTPS with self-signed cert)      │
│  └── Kubernetes API:  :6443                                     │
│                                                                  │
│  Worker Node 01: 10.0.2.16                                      │
│  └── hello-app Pod:   hello-app-6c5887b5f-8bqrn                │
│                                                                  │
│  Worker Node 02: 10.0.2.17                                      │
│  └── hello-app Pod:   hello-app-6c5887b5f-vvlb6                │
│                                                                  │
│  Service:                                                        │
│  └── NodePort:        31808 → 80 (hello-app)                   │
│                                                                  │
│  Pod Network (Flannel): 10.85.0.0/16                           │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## 주요 성과

```
✅ 완전 자동화된 CI/CD 파이프라인 구축
✅ GitOps 기반 배포 프로세스
✅ 컨테이너 기반 빌드 환경
✅ Kubernetes 네이티브 오케스트레이션
✅ 프라이빗 컨테이너 레지스트리 통합
✅ 고가용성 애플리케이션 배포 (Replicas: 2)
✅ 외부 접근 가능한 서비스 (NodePort)
```
