# Ansible 기반 구성 자동화 아키텍처

<p align="center">
<img width="900" alt="Ansible Architecture" src="https://github.com/user-attachments/assets/a5a35242-5cc1-40da-98c1-3f559a8ec830" />
</p>

본 구조는 Role 기반 계층형 아키텍처로 설계되었다.  
Ansible Control Node 내부에서 Inventory → Playbooks → Roles 순으로  
계층화하여 기능을 모듈 단위로 분리하였다.

---

## 1️⃣ 계층 구조

| 계층 | 구성 요소 | 역할 |
|------|-----------|------|
| Inventory Layer | controlServers / computeServers / storageServers | 노드 역할 기반 대상 지정 |
| Playbook Orchestration Layer | prepare / control-plane / worker-prepare / worker-join | 실행 순서 오케스트레이션 |
| Role Execution Layer | common / container-runtime / kubernetes-install 외 | 기능 단위 모듈 실행 |

---

## 2️⃣ 자동화 흐름
```
Ansible Control Node (pxe-ansible · 192.168.0.101)
   │  SSH Agentless
   ▼
Inventory (controlServers / computeServers / storageServers)
   │
   ▼
Playbook Orchestration (install-platform.yml)
   │
   ├─ 01_prepare         → 전체 노드 공통 초기 환경 구성
   ├─ 02_worker_prepare  → Worker 사전 구성
   ├─ 03_control_plane   → Control Plane 초기화
   ├─ 04_worker_join     → Worker Join 수행
   ├─ 05~07              → NFS Storage 구성
   ├─ 08~15              → GitLab CE + HTTPS + CA 배포
   ├─ 09                 → CNI Healthcheck
   ├─ 10                 → etcd 백업
   ├─ 11~11-1            → Monitoring Stack + Alert Rules
   ├─ 12                 → ArgoCD
   ├─ 13                 → Ingress Nginx
   └─ 16                 → GitLab Runner 구성
```

---

## 3️⃣ 컴포넌트 연결 구조
```
Inventory Layer
   ├─ controlServers  → k8s-control-1 (192.168.0.120)
   ├─ computeServers  → k8s-worker-1~5
   └─ storageServers  → k8s-storage-1 (192.168.0.155)

Role Execution Layer
   ├─ common               → SELinux / swap / kernel / hosts
   ├─ container-runtime    → CRI-O v1.30 설치
   ├─ kubernetes-install   → kubeadm / kubelet / kubectl
   ├─ control-plane-init   → kubeadm init
   ├─ cni-calico           → Calico v3.27.5 적용
   └─ worker-join          → 토큰 기반 클러스터 조인
```

---

## 4️⃣ 상세 구성

<details>
<summary><strong>Inventory Layer</strong></summary>

- `controlServers` — k8s-control-1
- `computeServers` — k8s-worker-1~5
- `storageServers` — k8s-storage-1
- `group_vars/all.yml` — slack_webhook_url / gitlab_token 전역 변수 관리

</details>

<details>
<summary><strong>Playbook Orchestration Layer</strong></summary>

- `prepare.yml` — 공통 초기 환경 구성
- `control-plane.yml` — Control Plane 초기화
- `worker-prepare.yml` — Worker 사전 구성
- `worker-join.yml` — Worker Join 수행

</details>

<details>
<summary><strong>Role Execution Layer</strong></summary>

- `common` — 기본 시스템 설정
- `container-runtime` — CRI-O 설치
- `kubernetes-install` — kubeadm / kubelet / kubectl
- `control-plane-init` — kubeadm init 수행
- `worker-join` — join 토큰 기반 연결
- `cni-calico` — 네트워크 CNI 구성

</details>

<details>
<summary><strong>설계 특징</strong></summary>

- 기능 단위 Role 분리 구조
- 재사용 가능 모듈 기반 설계
- 노드 확장 시 Inventory 추가 + Playbook 재실행으로 자동 반영
- PXE 이후 단계 자동화 전담 계층

</details>

---

> PXE 자동 프로비저닝 → [PXE-Architecture](PXE-Architecture)  
> Kubernetes 클러스터 → [Kubernetes-Platform-Architecture](Kubernetes-Platform-Architecture)