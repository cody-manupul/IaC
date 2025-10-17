# Git Clone 과정 상세 설명

## 📍 소스 코드의 이동 경로

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ 1️⃣  시작: Gogs Git 서버 (Master Node)                                       │
└─────────────────────────────────────────────────────────────────────────────┘
                           │
                           │ http://gogs-admin:admin1234@10.0.2.15:3000/gogs-admin/blog.git
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ 📦 Gogs Repository                                                           │
│ Location: Podman Container on Master Node                                   │
│ Path: /opt/gogs/data/repositories/gogs-admin/blog.git                       │
│                                                                               │
│ Files:                                                                        │
│   ├── main.go                                                                │
│   ├── Dockerfile                                                             │
│   ├── k8s-deployment.yaml                                                    │
│   ├── README.md                                                              │
│   └── .gitignore                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
                           │
                           │ git clone 명령
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ 2️⃣  실행: Git Clone Task Pod (k8s-node01)                                   │
└─────────────────────────────────────────────────────────────────────────────┘
                           │
                           │ Container 내부
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ 🐳 alpine/git Container                                                      │
│ Pod: blog-app-pipeline-run-fetch-source-pod                                 │
│ Node: k8s-node01 (10.0.2.16)                                                │
│                                                                               │
│ 실행 명령:                                                                    │
│   git clone http://10.0.2.15:3000/gogs-admin/blog.git \                     │
│             $(workspaces.output.path)/source                                 │
│                                                                               │
│ 변수 해석:                                                                    │
│   $(workspaces.output.path) = /workspace/ws-xxxxx                           │
│                                                                               │
│ 실제 명령:                                                                    │
│   git clone http://10.0.2.15:3000/gogs-admin/blog.git \                     │
│             /workspace/ws-xxxxx/source                                       │
└─────────────────────────────────────────────────────────────────────────────┘
                           │
                           │ PVC Mount
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ 3️⃣  저장: PersistentVolume (k8s-node01)                                     │
└─────────────────────────────────────────────────────────────────────────────┘
                           │
                           │ Volume Mapping
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ 💾 Host Storage (k8s-node01)                                                 │
│ Physical Path: /mnt/tekton-workspace/source/                                │
│                                                                               │
│ 실제 파일 위치:                                                               │
│   /mnt/tekton-workspace/source/                                              │
│   ├── main.go                 ← 여기에 실제 저장됨!                          │
│   ├── Dockerfile                                                             │
│   ├── k8s-deployment.yaml                                                    │
│   ├── README.md                                                              │
│   ├── .gitignore                                                             │
│   └── .git/                   ← Git 히스토리도 포함                          │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 🔄 Workspace 개념 이해

### Workspace란?
Tekton에서 **Workspace**는 Task들이 데이터를 공유하기 위한 **공유 저장 공간**입니다.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ Pipeline Level: shared-workspace                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                               │
│  PipelineRun에서 정의:                                                        │
│    workspaces:                                                                │
│      - name: shared-workspace                                                 │
│        persistentVolumeClaim:                                                 │
│          claimName: pipeline-workspace-pvc  ← 이 PVC를 사용                  │
│                                                                               │
└─────────────────────────────────────────────────────────────────────────────┘
                           │
                           ├─────────────────┬─────────────────┐
                           │                 │                 │
                           ▼                 ▼                 ▼
         ┌─────────────────────┐  ┌─────────────────────┐  ┌─────────────────────┐
         │ Task 1: Git Clone   │  │ Task 2: Build       │  │ Task 3: Deploy      │
         ├─────────────────────┤  ├─────────────────────┤  ├─────────────────────┤
         │ workspace: output   │  │ workspace: source   │  │ workspace: source   │
         │   → shared-workspace│  │   → shared-workspace│  │   → shared-workspace│
         └─────────────────────┘  └─────────────────────┘  └─────────────────────┘
                 │                          │                          │
                 └──────────────────────────┴──────────────────────────┘
                                    │
                                    ▼
                     ┌──────────────────────────────┐
                     │ 같은 PVC = 같은 디렉토리!    │
                     │ /mnt/tekton-workspace/       │
                     └──────────────────────────────┘
```

## 🗺️ Container 내부 경로 매핑

### Pod 안에서 본 경로

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ Container 내부 (Task Pod)                                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                               │
│  Container 파일 시스템:                                                       │
│    /                                                                          │
│    ├── bin/                                                                   │
│    ├── etc/                                                                   │
│    ├── usr/                                                                   │
│    └── workspace/               ← PVC가 마운트되는 위치                       │
│        └── ws-xxxxx/            ← Workspace ID (Tekton이 자동 생성)          │
│            └── source/          ← git clone의 결과물이 여기 저장              │
│                ├── main.go                                                    │
│                ├── Dockerfile                                                 │
│                └── ...                                                        │
│                                                                               │
│  $(workspaces.output.path) = /workspace/ws-xxxxx                            │
│                                                                               │
└─────────────────────────────────────────────────────────────────────────────┘
                           │
                           │ Volume Mount
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ Host 파일 시스템 (k8s-node01)                                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                               │
│  /mnt/tekton-workspace/         ← PV의 hostPath                              │
│  └── source/                    ← 실제 파일들이 저장된 위치                  │
│      ├── main.go                                                             │
│      ├── Dockerfile                                                          │
│      ├── k8s-deployment.yaml                                                 │
│      └── .git/                                                               │
│                                                                               │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 🔍 실제 명령어 추적

### 1단계: Git Clone Task에서

```bash
# Container 내부에서 실행되는 명령
git clone http://10.0.2.15:3000/gogs-admin/blog.git /workspace/ws-xxxxx/source

# 결과:
# Container: /workspace/ws-xxxxx/source/ 에 파일들 생성
# Host:      /mnt/tekton-workspace/source/ 에 실제 저장 (Volume Mount)
```

### 2단계: Build Task에서

```bash
# Container 내부
cd /workspace/ws-xxxxx/source
buildah bud -f ./Dockerfile -t 10.0.2.15:5000/hello-app:v1.0.0 .

# 여기서 ./Dockerfile은 실제로:
# Container: /workspace/ws-xxxxx/source/Dockerfile
# Host:      /mnt/tekton-workspace/source/Dockerfile
```

### 3단계: Deploy Task에서

```bash
# Container 내부
cd /workspace/ws-xxxxx/source
kubectl apply -f k8s-deployment.yaml

# 여기서 k8s-deployment.yaml은 실제로:
# Container: /workspace/ws-xxxxx/source/k8s-deployment.yaml
# Host:      /mnt/tekton-workspace/source/k8s-deployment.yaml
```

## 📊 데이터 흐름 다이어그램

```
     Gogs Server                    Git Clone Pod              PV/PVC                  Build Pod                Deploy Pod
    (Master Node)                   (k8s-node01)            (k8s-node01)            (k8s-node01)            (k8s-node01)
         │                                │                       │                       │                       │
         │  HTTP Request                  │                       │                       │                       │
         │◄───────────────────────────────┤                       │                       │                       │
         │                                │                       │                       │                       │
         │  Git Data (main.go, etc)       │                       │                       │                       │
         ├────────────────────────────────►                       │                       │                       │
         │                                │                       │                       │                       │
         │                                │  Write Files          │                       │                       │
         │                                ├──────────────────────►│                       │                       │
         │                                │  /workspace/ws-xxx/   │  /mnt/tekton-ws/      │                       │
         │                                │       source/         │      source/          │                       │
         │                                │                       │                       │                       │
         │                                │      ✅ Complete      │                       │                       │
         │                                │                       │                       │                       │
         │                                │                       │  Mount (ReadWrite)    │                       │
         │                                │                       │◄──────────────────────┤                       │
         │                                │                       │                       │                       │
         │                                │                       │  Read Files           │                       │
         │                                │                       │  - Dockerfile         │                       │
         │                                │                       │  - main.go            │                       │
         │                                │                       ├──────────────────────►                       │
         │                                │                       │                       │                       │
         │                                │                       │      ✅ Build Done    │                       │
         │                                │                       │                       │                       │
         │                                │                       │                       │  Mount (ReadOnly)     │
         │                                │                       │                       │◄──────────────────────┤
         │                                │                       │                       │                       │
         │                                │                       │                       │  Read File            │
         │                                │                       │                       │  - k8s-deployment.yaml│
         │                                │                       │                       ├──────────────────────►
         │                                │                       │                       │                       │
         │                                │                       │                       │      ✅ Deploy Done   │
```

## 🎯 핵심 포인트

### 1. **Single Source of Truth**
```
모든 Task가 같은 PVC를 사용
→ 같은 물리적 디렉토리를 공유
→ /mnt/tekton-workspace/source/ 한 곳에만 파일이 있음
```

### 2. **Container Path vs Host Path**
```
Container 내부:  /workspace/ws-xxxxx/source/
                      ↕ (Volume Mount)
Host 파일시스템:  /mnt/tekton-workspace/source/
```

### 3. **Task 간 데이터 공유**
```
Git Clone Task → 파일 쓰기
Build Task     → 파일 읽기
Deploy Task    → 파일 읽기
```

### 4. **Workspace 변수**
```yaml
$(workspaces.output.path)        # Git Clone Task에서
$(workspaces.source.path)        # Build/Deploy Task에서

# 두 변수 모두 같은 경로를 가리킴:
# /workspace/ws-xxxxx
```

## 🔎 직접 확인하기

### 1. PVC 정보 확인
```bash
kubectl get pvc pipeline-workspace-pvc -o yaml

# volumeName: pipeline-workspace-pv 확인
```

### 2. PV 위치 확인
```bash
kubectl get pv pipeline-workspace-pv -o yaml | grep hostPath -A 2

# path: /mnt/tekton-workspace 확인
```

### 3. 실제 파일 확인
```bash
# k8s-node01에 접속해서
ssh k8s-node01 "ls -la /mnt/tekton-workspace/source/"

# 출력:
# -rw-r--r-- 1 root root 207 Oct 17 13:20 Dockerfile
# -rw-r--r-- 1 root root 679 Oct 17 13:20 main.go
# -rw-r--r-- 1 root root 698 Oct 17 13:20 k8s-deployment.yaml
```

### 4. Git 히스토리도 유지됨
```bash
ssh k8s-node01 "cd /mnt/tekton-workspace/source && git log --oneline"

# Git clone으로 받았기 때문에 .git 디렉토리도 있음
```

## 💡 왜 이렇게 복잡하게?

### 장점들:

1. **격리성**: 각 Task는 독립된 Container에서 실행
2. **재사용성**: Task 정의를 여러 Pipeline에서 재사용 가능
3. **확장성**: 여러 Task가 병렬로 실행 가능
4. **안전성**: Container가 실패해도 데이터는 PV에 안전하게 보관
5. **추적성**: Tekton이 모든 실행 내역을 관리

### 비교: 전통적인 방식
```bash
# Jenkins 같은 전통적 CI
git clone ...
cd project
docker build ...
kubectl apply ...

# 모두 같은 서버, 같은 디렉토리에서 실행
# Tekton보다 간단하지만 확장성과 격리성이 떨어짐
```

## 📝 요약

```
┌──────────────┐    git clone     ┌──────────────┐    Volume Mount    ┌──────────────┐
│              │  ───────────────► │              │  ─────────────────► │              │
│ Gogs Server  │                   │ Container    │                     │ Host Storage │
│ (10.0.2.15)  │                   │ /workspace/  │                     │ /mnt/tekton/ │
│              │                   │ ws-xxx/      │                     │ workspace/   │
└──────────────┘                   └──────────────┘                     └──────────────┘
   Source                             Temporary                          Persistent
   (원본)                             (일시적)                           (영구적)
```

**결론:** 소스 코드는 Gogs → Container → Host Storage 순으로 이동하며,
최종적으로 k8s-node01의 `/mnt/tekton-workspace/source/` 에 저장됩니다!
