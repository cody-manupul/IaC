# Tekton CI/CD Pipeline - Mermaid Diagrams

발표 자료용 다이어그램입니다. Mermaid Live Editor (https://mermaid.live) 또는 GitHub에서 렌더링할 수 있습니다.

## 1. 전체 아키텍처

```mermaid
graph TB
    subgraph "Master Node (10.0.2.15)"
        Gogs[Gogs Git Server<br/>Port 3000]
        Registry[Container Registry<br/>Port 5000]
        Tekton[Tekton Pipeline<br/>Controller]
    end
    
    subgraph "CI/CD Pipeline"
        Clone[1. Git Clone<br/>alpine/git]
        Build[2. Build Image<br/>buildah]
        Push[3. Push Image<br/>to Registry]
        Deploy[4. Deploy<br/>kubectl]
    end
    
    subgraph "Worker Nodes"
        Node1[k8s-node01<br/>10.0.2.16]
        Node2[k8s-node02<br/>10.0.2.17]
        Pod1[hello-app Pod<br/>v1.0.0]
        Pod2[hello-app Pod<br/>v1.0.0]
    end
    
    Service[NodePort Service<br/>Port 31808]
    User[External User]
    
    Gogs -->|Git Clone| Clone
    Clone -->|Source Code| Build
    Build -->|Container Image| Push
    Push -->|Store| Registry
    Registry -->|Pull Image| Deploy
    Deploy -->|Create Pods| Node1
    Deploy -->|Create Pods| Node2
    Node1 --> Pod1
    Node2 --> Pod2
    Pod1 --> Service
    Pod2 --> Service
    Service --> User
    
    style Gogs fill:#ff9999
    style Registry fill:#99ccff
    style Tekton fill:#99ff99
    style Service fill:#ffcc99
    style User fill:#cc99ff
```

## 2. 파이프라인 실행 플로우

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Gogs as Gogs (3000)
    participant Tekton as Tekton Pipeline
    participant Buildah as Buildah Builder
    participant Registry as Registry (5000)
    participant K8s as Kubernetes
    participant App as Application Pods
    
    Dev->>Gogs: git push
    Note over Dev,Gogs: Code commit to blog.git
    
    Dev->>Tekton: kubectl apply pipelinerun.yaml
    
    Tekton->>Gogs: 1. Git Clone Task
    Gogs-->>Tekton: Source code
    
    Tekton->>Buildah: 2. Build Task
    Note over Buildah: Build Go application<br/>Multi-stage Dockerfile
    Buildah-->>Tekton: Image built
    
    Tekton->>Registry: 3. Push Image
    Note over Registry: hello-app:v1.0.0
    Registry-->>Tekton: Push successful
    
    Tekton->>K8s: 4. Deploy Task
    Note over K8s: kubectl apply deployment
    K8s->>Registry: Pull image
    Registry-->>K8s: hello-app:v1.0.0
    K8s->>App: Create 2 replicas
    App-->>K8s: Pods Running
    K8s-->>Tekton: Deployment successful
    
    Tekton-->>Dev: Pipeline Succeeded ✅
```

## 3. 컴포넌트 상호작용

```mermaid
graph LR
    subgraph "Development"
        A[Developer] -->|git push| B[Gogs Server]
    end
    
    subgraph "CI Process"
        B -->|trigger| C[Tekton Pipeline]
        C -->|clone| B
        C -->|build| D[Buildah]
        D -->|push| E[Container Registry]
    end
    
    subgraph "CD Process"
        E -->|store| F[Image: hello-app:v1.0.0]
        C -->|deploy| G[kubectl]
        G -->|create| H[Deployment]
    end
    
    subgraph "Runtime"
        H -->|pull| E
        H -->|manage| I[Pod 1]
        H -->|manage| J[Pod 2]
        I --> K[Service]
        J --> K
        K -->|expose| L[NodePort 31808]
    end
    
    L -->|access| M[End User]
    
    style A fill:#e1f5ff
    style B fill:#ffe1e1
    style C fill:#e1ffe1
    style D fill:#ffe1ff
    style E fill:#fff5e1
    style K fill:#f5e1ff
```

## 4. Tekton 태스크 의존성

```mermaid
graph TD
    Start([Pipeline Start]) --> Task1
    
    Task1[Task: fetch-source<br/>Image: alpine/git<br/>Workspace: shared-workspace]
    
    Task2[Task: build-and-push<br/>Image: buildah/stable<br/>Workspace: shared-workspace]
    
    Task3[Task: deploy-to-k8s<br/>Image: alpine/k8s<br/>Workspace: shared-workspace]
    
    End([Pipeline Complete])
    
    Task1 -->|runAfter| Task2
    Task2 -->|runAfter| Task3
    Task3 --> End
    
    Task1 -.->|reads| WS[Workspace PVC<br/>pipeline-workspace-pvc<br/>1Gi]
    Task2 -.->|reads/writes| WS
    Task3 -.->|reads| WS
    
    style Task1 fill:#a8e6cf
    style Task2 fill:#ffd3b6
    style Task3 fill:#ffaaa5
    style WS fill:#dcedc1
```

## 5. 리소스 배포 상태

```mermaid
graph TB
    subgraph "Kubernetes Cluster"
        subgraph "Namespaces"
            NS1[default]
            NS2[tekton-pipelines]
            NS3[tekton-pipelines-resolvers]
        end
        
        subgraph "default namespace"
            Deploy[Deployment: hello-app<br/>Replicas: 2/2]
            SVC[Service: hello-app<br/>Type: NodePort<br/>Port: 31808]
            Pod1[Pod: hello-app-xxx-1<br/>Node: k8s-node01<br/>Status: Running ✅]
            Pod2[Pod: hello-app-xxx-2<br/>Node: k8s-node02<br/>Status: Running ✅]
            PVC[PVC: pipeline-workspace-pvc<br/>Size: 1Gi<br/>Status: Bound]
        end
        
        subgraph "tekton-pipelines"
            Controller[tekton-pipelines-controller<br/>Status: Running ✅]
            Webhook[tekton-pipelines-webhook<br/>Status: Running ✅]
            Events[tekton-events-controller<br/>Status: Running ✅]
        end
    end
    
    Deploy --> Pod1
    Deploy --> Pod2
    Pod1 --> SVC
    Pod2 --> SVC
    
    style Deploy fill:#90EE90
    style SVC fill:#87CEEB
    style Pod1 fill:#98FB98
    style Pod2 fill:#98FB98
    style PVC fill:#DDA0DD
    style Controller fill:#F0E68C
    style Webhook fill:#F0E68C
    style Events fill:#F0E68C
```

## 6. 데이터 플로우

```mermaid
flowchart LR
    A[Source Code<br/>main.go] -->|Git| B[Gogs Repository]
    B -->|Clone| C[Workspace PVC]
    C -->|Read| D[Buildah Container]
    D -->|Build| E[Container Image]
    E -->|Push| F[Registry<br/>10.0.2.15:5000]
    F -->|Pull| G[Worker Nodes]
    G -->|Run| H[Application Pods]
    H -->|Serve| I[HTTP Response]
    
    style A fill:#FFE4E1
    style B fill:#FFB6C1
    style C fill:#FFA07A
    style D fill:#FF8C00
    style E fill:#FFD700
    style F fill:#ADFF2F
    style G fill:#7FFFD4
    style H fill:#87CEEB
    style I fill:#9370DB
```

## 7. 타임라인

```mermaid
gantt
    title Tekton Pipeline Execution Timeline
    dateFormat  ss
    section Git Clone
    Fetch source code from Gogs       :done, clone, 00, 30s
    section Build
    Pull builder image                :done, pull, after clone, 20s
    Build Go application              :done, build, after pull, 60s
    Create container image            :done, create, after build, 20s
    section Push
    Push image to registry            :done, push, after create, 20s
    section Deploy
    Apply Kubernetes manifests        :done, deploy, after push, 15s
    Pull image on worker nodes        :done, pullw, after deploy, 30s
    Start application pods            :done, start, after pullw, 15s
    section Verification
    Health check                      :done, health, after start, 10s
```

## 사용 방법

1. **Mermaid Live Editor 사용**
   - https://mermaid.live 접속
   - 위의 코드 블록 복사
   - PNG, SVG로 다운로드

2. **GitHub에서 렌더링**
   - GitHub에 마크다운 파일 업로드
   - 자동으로 다이어그램 렌더링

3. **VS Code에서 미리보기**
   - Mermaid Preview 확장 설치
   - 파일 열고 미리보기

4. **PowerPoint 삽입**
   - Mermaid Live에서 PNG 다운로드
   - PowerPoint에 이미지 삽입
