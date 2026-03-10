# 🏗️ Platform Integration Architecture

<p align="center">
<img width="1000" alt="Architecture" src="https://github.com/user-attachments/assets/50c09f7f-9906-4579-994e-3d2e26f37262" />
</p>

본 페이지는 **PXE 자동 부팅부터 Kubernetes 클러스터 운영까지** — 인프라 프로비저닝, CI/CD, GitOps, 모니터링, 스토리지, 자동 복구를 포함한 온프레미스 플랫폼 통합 아키텍처를 설명한다.

단순한 클러스터 구성도가 아닌, **전원 ON부터 애플리케이션 배포·관측·복구까지 전 과정이 자동화된 운영 플랫폼 구조**를 표현한다.

---

## 1️⃣ 인프라 구성 개요

| 구분 | 호스트명 | IP | 역할 |
|------|----------|----|------|
| ⚙️ PXE + Ansible | pxe-ansible | 192.168.0.101 | OS 자동 설치, 플랫폼 전체 프로비저닝 |
| ☸️ Control Plane | k8s-control-1 | 192.168.0.120 | Kubernetes 클러스터 마스터 (Dual NIC) |
| 💻 Worker Node 1 | k8s-worker-1 | 192.168.0.118 | 워크로드 실행 노드 |
| 💻 Worker Node 2 | k8s-worker-2 | 192.168.0.181 | 워크로드 실행 노드 |
| 💻 Worker Node 3 | k8s-worker-3 | 192.168.0.166 | 워크로드 실행 노드 |
| 💻 Worker Node 4 | k8s-worker-4 | 192.168.0.156 | 워크로드 실행 노드 |
| 💻 Worker Node 5 | k8s-worker-5 | 192.168.0.180 | 워크로드 실행 노드 |
| 🦊 GitLab VM | gitlab-server | 192.168.0.112 | GitLab CE HTTPS, Container Registry, CI/CD |
| 💾 NFS Storage | k8s-storage-1 | 192.168.0.155 | NFS 서버, PersistentVolume 제공 (K8s 외부 VM) |

---

## 2️⃣ 플랫폼 구성 요소

- **PXE + Ansible**  
  DHCP/TFTP/Kickstart 기반 OS 무인 설치 → Ansible 플레이북(01~16)으로 전체 플랫폼 자동 프로비저닝. SSH Agentless 방식으로 K8s 클러스터·GitLab·NFS 전 노드 구성.

- **Kubernetes Cluster**  
  kubeadm 기반 Control Plane 1대 + Worker 5대. CRI-O v1.30 + Calico CNI(BGP/IP-in-IP). Pod CIDR 10.244.0.0/16, Service CIDR 10.96.0.0/12.

- **GitLab CE (HTTPS)**  
  Docker 기반 GitLab CE. Self-signed CA 인증서로 HTTPS 구성. Container Registry(:5050) 포함. CI/CD 파이프라인 → Runner(K8s Executor)로 빌드·배포.

- **ArgoCD (GitOps)**  
  namespace: argocd. GitLab 레포(infra-test/values.yaml) 변경 감지 → Helm 자동 Sync. Healthy + Synced 상태 유지.

- **Monitoring Stack**  
  kube-prometheus-stack Helm 배포. Prometheus + Grafana + Alertmanager. Node Exporter(DaemonSet) + kube-state-metrics. Slack #qwe 채널 알림 연동.

- **NFS Dynamic Storage**  
  K8s 클러스터 외부 독립 VM. nfs-subdir-external-provisioner Helm 배포. StorageClass(nfs-client) 기반 PVC 자동 프로비저닝 → ReadWriteMany.

- **Auto Stability & Recovery**  
  CNI CrashLoop·Service CIDR 장애·Worker 노드 이탈 등 실제 장애 시나리오를 Ansible 플레이북으로 자동 복구.

---

## 3️⃣ 플랫폼 통합 흐름
```
┌─────────────────────────────────────────────────────────────────────┐
│                         PROVISIONING FLOW                           │
│                                                                     │
│  Power ON                                                           │
│     │  DHCP Broadcast                                               │
│     ▼                                                               │
│  PXE Server (192.168.0.101)                                         │
│     │  TFTP → pxelinux.cfg / Kickstart                             │
│     ▼                                                               │
│  Rocky Linux 9.3  Auto Install                                      │
│     │  OS Installed                                                 │
│     ▼                                                               │
│  Ansible Engine  (install-platform.yml)                             │
│     │  SSH Agentless → 7 nodes                                      │
│     ▼                                                               │
│  K8s Cluster + GitLab CE + NFS Storage  ✅ Platform Ready           │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                          CI/CD + GitOps FLOW                        │
│                                                                     │
│  Developer  (Git Push)                                              │
│     │                                                               │
│     ▼                                                               │
│  GitLab CE  (192.168.0.112 HTTPS)                                   │
│     │  gitlab-ci.yml trigger                                        │
│     ▼                                                               │
│  GitLab Runner  (K8s Executor, namespace: gitlab-runner)            │
│     │  Docker Build (kaniko)                                        │
│     ▼                                                               │
│  Container Registry  (:5050 HTTPS)                                  │
│     │  image push                                                   │
│     ▼                                                               │
│  GitLab Repo  (infra-test / values.yaml 업데이트)                    │
│     │  ArgoCD watches                                               │
│     ▼                                                               │
│  ArgoCD  (namespace: argocd)                                        │
│     │  Helm upgrade → Deployment rollout                            │
│     ▼                                                               │
│  Application Pods  (namespace: gitlab-runner)  ✅ NodePort :30080   │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 4️⃣ Kubernetes 내부 구조

### Control Plane (k8s-control-1 · 192.168.0.120)

- `etcd` — 클러스터 상태 저장소 (v3 KV)
- `kube-apiserver` — REST API 엔드포인트 (:6443)
- `controller-manager` — 클러스터 상태 감시 및 조정
- `kube-scheduler` — Pod 배치 결정
- `kube-proxy` — iptables 기반 Service 라우팅
- `CoreDNS` — 클러스터 내부 DNS (10.96.0.10)

### Worker Nodes (× 5)

- `kubelet` — 노드 에이전트, Pod 라이프사이클 관리
- `CRI-O v1.30` — 컨테이너 런타임
- `kube-proxy` — 서비스 트래픽 분산
- `calico-node` — CNI DaemonSet, BGP + IP-in-IP 터널링

### Namespaces

| Namespace | 주요 워크로드 | 접근 정보 |
|-----------|--------------|-----------|
| `argocd` | ArgoCD Server | NodePort :30499 |
| `gitlab-runner` | GitLab Runner, sample-app | NodePort :30080 |
| `ingress-nginx` | Nginx Ingress Controller | NodePort :80 / :443 |
| `monitoring` | Prometheus, Grafana, Alertmanager, node-exporter, kube-state-metrics | :30860 / :30300 / :31257 |
| `kube-system` | CoreDNS, calico-kube-controllers, kube-proxy | — |

---

## 5️⃣ Monitoring & Observability

- **Prometheus** — 클러스터 전체 메트릭 수집 (scrape interval: 30s)  
  scrape targets: kube-state-metrics / node-exporter (DaemonSet) / GitLab VM :9100 / pxe-ansible :9100

- **Grafana** — Node Exporter Full · Kubernetes Cluster Overview 대시보드 (NodePort :30300)

- **Alertmanager** — Slack #qwe 웹훅 연동, 알림 규칙:
  - `NodeHighCPUUsage` — CPU > 80%, 1분 지속 → warning
  - `NodeHighMemoryUsage` — Memory > 85%, 1분 지속 → warning
  - `PodCrashLooping` — 재시작 임계치 초과, 1분 지속 → critical

- group_wait: 1m · group_interval: 1m · repeat_interval: 1m · resolve_timeout: 1m

---

## 6️⃣ Storage Integration

NFS Storage VM(k8s-storage-1 · 192.168.0.155)은 K8s 클러스터 **외부 독립 VM**으로 운영된다.  
`nfs-subdir-external-provisioner` Helm 배포를 통해 StorageClass 기반 동적 프로비저닝을 제공한다.
```
PVC 생성 (storageClass: nfs-client)
   │
   ▼
nfs-subdir-provisioner 감지
   │  /nfs/{namespace}/{pvc-name} 디렉터리 자동 생성
   ▼
PersistentVolume 자동 생성 → PVC Bound
   │
   ▼
Pod Mount: 192.168.0.155:/nfs/{namespace}/{pvc}
   │  ReadWriteMany (Worker Node 1~5 공유)
   ▼
Dynamic Provisioning 완료 ✅
```

- Protocol: NFS v4
- exports: `/nfs 192.168.0.0/24(rw,sync,no_subtree_check,no_root_squash)`
- Playbooks: 05 NFS server / 06 NFS client on workers / 07 nfs-subdir Helm deploy

---

## 7️⃣ Auto Stability & Recovery

실제 구축 중 발생한 장애를 기반으로 Ansible 플레이북을 통한 자동 복구 전략을 구현하였다.

| 장애 유형 | 현상 | 자동 복구 방법 |
|-----------|------|----------------|
| 🐦 CNI CrashLoop | calico-node Pod CrashLoopBackOff → 클러스터 네트워크 단절 | `09_healthcheck.yml` — 비정상 Pod 감지 → 삭제 → DaemonSet rollout 대기 → 자동 복구 |
| 📡 Service CIDR 장애 | 10.96.0.1:443/readyz 접근 불가 → Pod 간 서비스 통신 단절 | `04_worker_join.yml` health task — kube-proxy 자동 재시작 → 재검증 |
| 💻 Worker 노드 이탈 | 노드 장애 시뮬레이션 (drain → delete) | `99_reset_recovery.yml` — NFS umount → kubeadm reset → 신규 토큰 발급 → 재조인 → Ready |
| 💾 NFS Mount Busy | `kubeadm reset` 시 device or resource busy | `99_reset_recovery.yml` — `umount -f` 선처리 후 reset 실행 |
| 🔀 Multi-NIC IP 오감지 | Dual NIC 환경에서 Ansible이 잘못된 IP 사용 | `group_vars/all.yml` — `ansible_host` 명시적 지정 |
| 🔒 GitLab TLS 오류 | Worker 노드에서 Registry image pull 시 TLS 검증 실패 | `14~15 playbook` — Self-signed CA 생성 → 전체 Worker 배포 → update-ca-trust |

---

## 8️⃣ OS / Security Hardening

모든 노드에 `01_prepare.yml` 플레이북으로 일관된 보안 설정을 적용한다.

- SELinux: `Permissive` (setenforce 0 + selinux.conf 영구 적용)
- Swap: `disabled` (swapoff -a + /etc/fstab 제거)
- Firewalld: `disabled` (systemctl disable --now)
- SSH: `PublicKey only` (PasswordAuthentication disabled)
- Kernel modules: `overlay`, `br_netfilter` (영구 로드)
- sysctl: `net.ipv4.ip_forward=1`, `net.bridge.bridge-nf-call-iptables=1`
- /etc/hosts: 전체 노드 동기화
- Network Policy: Calico 기반 적용

---

## 9️⃣ 아키텍처 설계 의의

본 아키텍처는 **전원 ON 단계부터 운영 자동화까지 전 과정을 코드로 정의**한 온프레미스 플랫폼이다.

- PXE → Kickstart → Ansible이라는 완전 자동화된 프로비저닝 체계로 **반복 재현 가능한 인프라** 구현
- GitLab CI/CD + ArgoCD GitOps로 **코드 커밋 → 운영 배포까지 무인 파이프라인** 구성
- 실제 장애 시나리오(CNI CrashLoop, Service-CIDR, Worker 이탈)를 Ansible로 자동 복구하여 **운영 자동화 관점까지 구현**
- 단순 구축을 넘어 **장애 대응·복구·관측이 통합된 운영 플랫폼 구조**를 표현