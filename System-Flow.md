# 🖥️ 시스템 전체 흐름

본 플랫폼은 **VM 전원 인가부터 애플리케이션 배포·장애 복구까지**  
전 과정이 코드로 정의된 자동화 인프라다.  
아래는 각 단계별 실제 동작 흐름이다.

---

## ▍전체 흐름 한눈에 보기
```
[ VM 전원 ON ]
      │
      ▼
[ PXE 부팅 ]  ─────────────────────────────────────────┐
  DHCP → TFTP → Kickstart                              │
  Rocky Linux 9.3 무인 설치                             │ Provisioning
  재부팅 후 SSH 접속 가능 상태                           │
      │                                                 └─────────────
      ▼
[ Ansible 자동 구성 ]  ────────────────────────────────┐
  ansible-playbook install-platform.yml                │
      │                                                │
      ├─ 01 공통 환경 구성                              │
      │   swap off / SELinux / kernel / hosts           │
      │                                                │
      ├─ 02~04 Kubernetes 클러스터 구성                 │ Configuration
      │   CRI-O → kubeadm init → Worker Join           │
      │   Calico CNI → node-ip 고정                    │
      │                                                │
      ├─ 05~07 NFS 스토리지 연동                        │
      │   NFS Server → Client → Dynamic Provisioning   │
      │                                                │
      ├─ 08~16 운영 플랫폼 구성                         │
      │   GitLab → Monitoring → ArgoCD → Ingress       │
      │   GitLab Runner → HTTPS + CA 배포              │
      │                                                └─────────────
      ▼
[ ✅ Platform Ready ]
      │
      ├─────────────────────────────────────────────────┐
      ▼                                                 ▼
[ CI/CD + GitOps 흐름 ]                      [ 모니터링 + 복구 흐름 ]
```

---

## 1️⃣ Provisioning 흐름
```
VM 전원 ON
   │  DHCP Broadcast → PXE 서버(192.168.0.101) 응답
   ▼
TFTP 서버
   │  pxelinux.0 / vmlinuz / initrd.img 전송
   ▼
Kickstart 자동 실행 (ftp://192.168.0.101/pub/rockypxe.ks)
   │  파티션 설정 / 네트워크 구성 / 패키지 설치 / root 계정 설정
   ▼
Rocky Linux 9.3 설치 완료 → 자동 재부팅
   │
   ▼
SSH 접속 가능 ✅  →  Ansible 단계로 진입
```

> 노드 1대 설치 시간: 약 5~10분  
> 전체 7대 동시 부팅 가능

---

## 2️⃣ Ansible 자동 구성 흐름
```
ansible-playbook install-platform.yml
   │
   ├─ [01] prepare ──────────────────────────────────────────────────┐
   │   모든 노드 공통                                                  │
   │   swapoff -a + fstab 제거                                        │
   │   SELinux → Permissive                                           │  노드
   │   br_netfilter / overlay 커널 모듈 로드                           │  환경
   │   sysctl ip_forward=1 / bridge-nf-call-iptables=1               │  표준화
   │   /etc/hosts 전체 노드 동기화                                     │
   │   CRI-O v1.30 설치 / kubelet 설치                                │
   │                                                                  └──────
   ├─ [03] control_plane
   │   kubeadm init --apiserver-advertise-address=192.168.0.120
   │              --pod-network-cidr=10.244.0.0/16
   │   /root/.kube/config 복사
   │   Calico v3.27.5 적용
   │
   ├─ [04] worker_join
   │   이미 Ready → skip (멱등성)
   │   kubeadm token create --print-join-command
   │   join --cri-socket=unix:///var/run/crio/crio.sock
   │   Ready 대기 (retries=20, delay=10)
   │
   ├─ [05~07] storage
   │   NFS Server: /nfs export (192.168.0.155)
   │   Worker 노드 NFS Client 마운트
   │   nfs-subdir-external-provisioner Helm 배포
   │   StorageClass: nfs-client (default)
   │
   ├─ [08~15] GitLab
   │   Docker 기반 GitLab CE 배포
   │   Self-signed CA 생성 → HTTPS 구성
   │   Worker 노드 전체 CA 배포 → update-ca-trust
   │
   ├─ [11~11-1] Monitoring
   │   kube-prometheus-stack Helm 배포
   │   Slack Webhook 주입 (Jinja2 템플릿)
   │   PrometheusRule 알림 규칙 적용
   │
   ├─ [12] ArgoCD
   │   stable manifests 배포
   │   GitLab repo 연동
   │   admin 비밀번호 설정
   │
   └─ [16] GitLab Runner
       K8s Executor / privileged=true
       certsSecretName=gitlab-tls
```

---

## 3️⃣ CI/CD + GitOps 흐름
```
개발자 Git Push (feature → dev → main)
   │
   ▼
GitLab CE (192.168.0.112 HTTPS)
   │  .gitlab-ci.yml 트리거
   ▼
GitLab Runner (K8s Executor)
   │  Kaniko v1.23.0 빌드
   │  --insecure / --skip-tls-verify (Self-signed 환경)
   ▼
Container Registry (192.168.0.112:5050)
   │  image: {IMAGE}:{CI_COMMIT_SHORT_SHA} + :latest push
   ▼
Helm values.yaml 업데이트
   │  ArgoCD가 변경 감지
   ▼
ArgoCD (192.168.0.120:30499)
   │  Helm upgrade --install sample-app
   ▼
Application Pod 배포 완료 ✅
   │  NodePort :30080
```

---

## 4️⃣ 모니터링 + 알림 흐름
```
Worker Node / Control Plane
   │  Node Exporter (DaemonSet) 메트릭 수집
   ▼
Prometheus (192.168.0.120:30860)
   │  scrape interval: 30s
   │  kube-state-metrics / node-exporter / GitLab :9100
   ▼
   ├─ Grafana (192.168.0.120:30300)
   │   Node Exporter Full 대시보드
   │   Kubernetes Cluster Overview 대시보드
   │
   └─ Alertmanager (192.168.0.120:31257)
       │  알림 규칙 판단
       │  NodeHighCPUUsage  → CPU > 80%, 1분 → warning
       │  NodeHighMemory    → Memory > 85%, 1분 → warning
       │  PodCrashLooping   → restart rate 초과, 1분 → critical
       ▼
      Slack #qwe 실시간 알림 ✅
```

---

## 5️⃣ 장애 감지 + 자동 복구 흐름
```
장애 발생
   │
   ├─ CNI CrashLoop ──────────────────────────────────────────────┐
   │   calico-node CrashLoopBackOff 감지                          │
   │   09_healthcheck.yml 실행                                    │
   │   비정상 Pod 자동 삭제 → DaemonSet rollout 대기              │
   │   정상화 확인 ✅                                              │
   │                                                              │
   ├─ Service CIDR 장애 ──────────────────────────────────────── │
   │   10.96.0.1:443/readyz curl 테스트                           │  자동
   │   실패 시 kube-proxy rollout restart                         │  복구
   │   2회 실패 시 playbook fail 처리                             │
   │                                                              │
   └─ Worker 노드 이탈 ───────────────────────────────────────── │
       99_reset_recovery.yml 실행                                 │
       NFS umount -f → kubeadm reset -f                          │
       iptables flush → CRI-O / kubelet 재시작                   │
       kubeadm join → Ready 대기 (retries=20, delay=10)          │
       정상화 확인 ✅                                              └──────
```

---

## ▍흐름 요약

| 단계 | 자동화 수준 | 사람 개입 |
|------|------------|-----------|
| OS 설치 | ✅ 완전 자동 | 전원 ON만 |
| 클러스터 구성 | ✅ 완전 자동 | 명령어 1회 |
| 스토리지 연동 | ✅ 완전 자동 | 없음 |
| CI/CD 파이프라인 | ✅ 완전 자동 | Git Push만 |
| 장애 감지 | ✅ 완전 자동 | Slack 알림 수신 |
| 장애 복구 | ✅ 완전 자동 | 없음 |
| 배포 | ✅ 완전 자동 | Git Push만 |

> **사람이 해야 할 일은 딱 두 가지 — VM 전원 ON, Git Push**

---

> 운영 시나리오 → [Operation-Scenario](Operation-Scenario)  
> 설계 기획 및 의사결정 → [Design-Planning-and-Architectural-Decision](Design-Planning-and-Architectural-Decision)