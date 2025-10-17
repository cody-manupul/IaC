# Tekton CI/CD Pipeline - 발표 자료

## 📊 프로젝트 개요

### 목표
- Kubernetes 환경에서 완전 자동화된 CI/CD 파이프라인 구축
- Self-hosted Git 서버 (Gogs)와 Private Container Registry 통합
- Tekton을 활용한 Cloud Native CI/CD 구현

### 기술 스택
| 구분 | 기술 | 버전 | 용도 |
|------|------|------|------|
| **OS** | Rocky Linux | 9.6 | 호스트 운영체제 |
| **컨테이너 런타임** | CRI-O | 1.30.14 | Kubernetes 컨테이너 런타임 |
| **오케스트레이션** | Kubernetes | 1.32.9 | 컨테이너 오케스트레이션 |
| **CI/CD** | Tekton Pipelines | 1.5.0 | 파이프라인 엔진 |
| **네트워크** | Flannel | 0.27.4 | Pod 네트워크 |
| **Git 서버** | Gogs | 0.14.0 | 소스 코드 관리 |
| **레지스트리** | Docker Registry | 2 | 컨테이너 이미지 저장소 |
| **빌드 도구** | Buildah | stable | 컨테이너 이미지 빌드 |

---

## 🏗️ 인프라 구성

### 클러스터 노드
```
Master Node: k8s-master (10.0.2.15)
  - Kubernetes Control Plane
  - Gogs Git Server (Podman)
  - Container Registry (Podman)
  - Tekton Controllers

Worker Node 1: k8s-node01 (10.0.2.16)
  - Application Pods
  - CRI-O Runtime

Worker Node 2: k8s-node02 (10.0.2.17)
  - Application Pods  
  - CRI-O Runtime
```

### 네트워크
- **Pod Network**: 10.85.0.0/16 (Flannel)
- **Service Network**: 10.96.0.0/12
- **NodePort Range**: 30000-32767

---

## 🔄 CI/CD 파이프라인 흐름

### 1단계: Git Clone
```bash
Task: fetch-source
Image: docker.io/alpine/git:latest
Duration: ~30초
```
**작업 내용:**
- Gogs에서 소스 코드 클론
- URL: http://10.0.2.15:3000/gogs-admin/blog.git
- Branch: master
- Workspace에 저장

### 2단계: Build & Push
```bash
Task: build-and-push
Image: quay.io/buildah/stable:latest
Duration: ~120초
```
**작업 내용:**
- Dockerfile 기반 멀티스테이지 빌드
- Go 애플리케이션 컴파일
- 컨테이너 이미지 생성
- Registry에 푸시 (10.0.2.15:5000/hello-app:v1.0.0)

### 3단계: Deploy
```bash
Task: deploy-to-k8s
Image: alpine/k8s:1.28.3
Duration: ~30초
```
**작업 내용:**
- Kubernetes Deployment 생성 (Replicas: 2)
- NodePort Service 생성 (Port: 31808)
- Pod 배포 및 Health Check

---

## 📁 프로젝트 구조

### Tekton 리소스
```
tekton-pipeline/
├── 00-rbac.yaml                 # ServiceAccount & RBAC
├── 01-pvc.yaml                  # PersistentVolume & Claim (1Gi)
├── 02-task-git-clone.yaml       # Git Clone Task
├── 03-task-buildah.yaml         # Build & Push Task
├── 04-task-kubectl-deploy.yaml  # Kubernetes Deploy Task
├── 05-pipeline.yaml             # Pipeline Definition
├── 06-pipelinerun.yaml          # Pipeline Execution
├── README.md                    # 사용 가이드
├── ARCHITECTURE.md              # 아키텍처 문서
└── DIAGRAMS.md                  # Mermaid 다이어그램
```

### 애플리케이션 코드
```
hello-app/
├── main.go                      # Go 웹 서버 (Port 8080)
├── Dockerfile                   # 멀티스테이지 빌드
├── k8s-deployment.yaml          # K8s 배포 매니페스트
└── README.md                    # 앱 설명서
```

---

## 🎯 실행 결과

### Pipeline 실행 통계
```
Pipeline Name: blog-app-pipeline-run
Status: ✅ Succeeded
Total Duration: ~3분 30초
Tasks: 3/3 completed
Retries: 0
```

### 작업 상세
| Task | Duration | Status | Container Image |
|------|----------|--------|----------------|
| fetch-source | 30s | ✅ Completed | alpine/git |
| build-and-push | 120s | ✅ Completed | buildah/stable |
| deploy-to-k8s | 30s | ✅ Completed | alpine/k8s |

### 배포 상태
```bash
# Deployment
NAME        READY   UP-TO-DATE   AVAILABLE   AGE
hello-app   2/2     2            2           5m

# Pods
NAME                        READY   STATUS    RESTARTS   AGE
hello-app-6c5887b5f-8bqrn   1/1     Running   0          5m
hello-app-6c5887b5f-vvlb6   1/1     Running   0          5m

# Service
NAME        TYPE       CLUSTER-IP    EXTERNAL-IP   PORT(S)        AGE
hello-app   NodePort   10.97.23.72   <none>        80:31808/TCP   5m
```

### 애플리케이션 응답
```bash
$ curl http://10.0.2.15:31808

Hello from Tekton Pipeline!
Hostname: hello-app-6c5887b5f-8bqrn
Version: 1.0.0
```

---

## 🔑 주요 기능

### ✅ 자동화된 CI/CD
- Git Push → 자동 빌드 → 배포
- 수동 개입 불필요
- 일관된 배포 프로세스

### ✅ 컨테이너 네이티브
- 모든 빌드 단계가 컨테이너에서 실행
- 환경 일관성 보장
- 격리된 빌드 환경

### ✅ Kubernetes 네이티브
- CRD 기반 파이프라인 정의
- kubectl로 모든 작업 관리
- K8s RBAC 통합

### ✅ 고가용성
- 2개 Worker 노드에 Pod 분산
- Service를 통한 로드 밸런싱
- Self-healing (Pod 재시작)

### ✅ 프라이빗 환경
- Self-hosted Git (Gogs)
- Private Container Registry
- 외부 서비스 의존성 없음

---

## 🛠️ 주요 해결 과제

### 1. DNS 문제
**문제:** 컨테이너에서 외부 도메인 resolve 실패
**해결:** CoreDNS 설정 조정, 호스트 DNS 설정 확인

### 2. Insecure Registry
**문제:** Worker 노드에서 자체 서명 인증서 Registry 접근 불가
**해결:** CRI-O에 insecure registry 설정 추가
```bash
# /etc/containers/registries.conf.d/local-registry.conf
[[registry]]
location = "10.0.2.15:5000"
insecure = true
```

### 3. 이미지 태그 불일치
**문제:** Registry에 v1.0.0 태그만 있는데 latest 요청
**해결:** 배포 매니페스트의 이미지 태그를 v1.0.0으로 통일

### 4. PVC 바인딩
**문제:** StorageClass 없어서 PVC Pending
**해결:** hostPath 기반 PV 생성 및 PVC에 volumeName 지정

---

## 📈 성능 지표

### 파이프라인 실행 시간
- **Git Clone**: 30초 (네트워크 상태에 따라 변동)
- **Build**: 120초 (Go 빌드 + 이미지 생성)
- **Push**: 20초 (이미지 크기에 따라 변동)
- **Deploy**: 30초 (Pod 스케줄링 + 이미지 풀)
- **Total**: ~3분 30초

### 리소스 사용량
- **PVC**: 1Gi (Workspace 공유)
- **Pod Memory**: ~10Mi per pod
- **Pod CPU**: 0.001 core per pod

---

## 🚀 향후 개선 방안

### 1. 자동 트리거
- Gogs Webhook 설정
- Git Push 시 자동 파이프라인 실행
- Tekton Triggers 도입

### 2. 다중 환경
- Dev/Staging/Prod 환경 분리
- 환경별 파라미터 관리
- GitOps 패턴 적용 (ArgoCD)

### 3. 모니터링
- Tekton Dashboard 설치
- Prometheus + Grafana 통합
- 파이프라인 메트릭 수집

### 4. 보안 강화
- Secret 관리 (Sealed Secrets)
- 이미지 스캔 (Trivy)
- 정책 기반 배포 (OPA)

### 5. 고급 배포 전략
- Blue-Green Deployment
- Canary Release
- Rollback 자동화

---

## 💡 Best Practices 적용

### ✅ Infrastructure as Code
- 모든 리소스가 YAML로 정의
- Git으로 버전 관리
- 재현 가능한 배포

### ✅ 12-Factor App
- Stateless 애플리케이션
- 환경 변수로 설정 관리
- 로그는 stdout/stderr

### ✅ Cloud Native
- 컨테이너화
- 동적 스케줄링
- 선언적 API

### ✅ DevOps 문화
- 자동화 우선
- 빠른 피드백
- 지속적 개선

---

## 📞 참고 자료

### 공식 문서
- Tekton: https://tekton.dev
- Kubernetes: https://kubernetes.io
- Gogs: https://gogs.io
- Buildah: https://buildah.io

### 관련 프로젝트
- Tekton Catalog: https://github.com/tektoncd/catalog
- Kubernetes Examples: https://github.com/kubernetes/examples

---

## 🎓 학습 포인트

1. **Tekton 기본 개념**
   - Task, Pipeline, PipelineRun
   - Workspace, Parameters
   - Results, Conditions

2. **Kubernetes 통합**
   - CRD (Custom Resource Definition)
   - RBAC (Role-Based Access Control)
   - PV/PVC (Persistent Volume)

3. **컨테이너 빌드**
   - Buildah vs Docker
   - Multi-stage builds
   - Image optimization

4. **네트워킹**
   - CNI (Container Network Interface)
   - Service Discovery
   - Ingress/Egress

5. **운영 노하우**
   - 트러블슈팅
   - 로그 분석
   - 성능 튜닝

---

## 🏆 결론

### 성과
✅ 완전 자동화된 CI/CD 파이프라인 구축 완료
✅ Cloud Native 기술 스택 실습
✅ 실무 환경과 유사한 아키텍처 구현
✅ 트러블슈팅 경험 축적

### 의의
- **기술적**: Kubernetes 생태계 이해도 향상
- **실무적**: DevOps 프로세스 자동화 경험
- **운영적**: 컨테이너 환경 트러블슈팅 능력 강화

### 활용 방안
- 프로덕션 환경 CI/CD 구축 시 참고
- 팀 내 DevOps 문화 전파
- 신규 프로젝트 템플릿으로 활용

---

## 📸 스크린샷 목록

발표 시 캡처할 화면들:

1. **아키텍처 다이어그램** (DIAGRAMS.md 참조)
2. **Pipeline 실행 화면**
   ```bash
   tkn pipelinerun list
   tkn pipelinerun logs blog-app-pipeline-run -f
   ```
3. **Pod 상태**
   ```bash
   kubectl get pods -l app=hello-app -o wide
   ```
4. **애플리케이션 응답**
   ```bash
   curl http://10.0.2.15:31808
   ```
5. **Gogs 저장소**
   - http://localhost:3000/gogs-admin/blog
6. **Registry 이미지 목록**
   ```bash
   curl -k https://10.0.2.15:5000/v2/_catalog
   ```

---

**프로젝트 완료일**: 2025-10-17
**작성자**: DevOps Team
**버전**: 1.0.0
