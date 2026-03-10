# Ansible 자동화

---

## 1️⃣ 개요

Ansible은 SSH 기반 Agentless 구성 자동화 도구다.  
별도 에이전트 설치 없이 SSH로 접속해 전체 노드를 동시에 제어한다.

이 프로젝트에서 Ansible은 PXE로 OS가 설치된 직후부터 실행된다.  
공통 환경 구성부터 Kubernetes 클러스터 구성, NFS, GitLab, 모니터링, ArgoCD까지  
17개 Playbook이 순서대로 자동 실행되며 전체 플랫폼을 구성한다.
```bash
ansible-playbook ~/ansible-k8s/install-platform.yml
```

> 명령어 하나로 Control Plane 1대 + Worker 5대 + Storage 1대 + GitLab 1대  
> 총 8개 노드가 동시에 동일한 환경으로 자동 구성된다.

---

## 2️⃣ 아키텍처

<p align="center"><img width="700" src="https://github.com/user-attachments/assets/a5a35242-5cc1-40da-98c1-3f559a8ec830" /></p>

---

## 3️⃣ 구성 요소

| 구성 요소 | 역할 | 상세 |
|-----------|------|------|
| inventory | 노드 정보 및 그룹 정의 | Control / Worker / Storage / GitLab |
| install-platform.yml | 단일 진입점 | 17개 Playbook 순차 실행 |
| playbooks | 단계별 자동화 실행 단위 | 01~16 + 99 복구 Playbook |
| roles | 기능 단위 모듈 | 19개 Role |
| group_vars | 전역 변수 관리 | Slack Webhook / GitLab Token |

---

## 4️⃣ 동작 흐름
```
ansible-playbook install-platform.yml
   │
   ├─ [01] prepare          → 전체 노드 공통 환경 구성
   ├─ [02] worker_prepare   → Worker 노드 추가 설정
   ├─ [03] control_plane    → kubeadm init / Calico CNI
   ├─ [04] worker_join      → Worker 노드 클러스터 조인
   ├─ [05] storage_server   → NFS Server 구성
   ├─ [06] nfs_client       → Worker 노드 NFS 마운트
   ├─ [07] storage_dynamic  → StorageClass / Dynamic Provisioning
   ├─ [08] gitlab_server    → GitLab CE Docker 배포
   ├─ [14] gitlab_cert      → Self-signed CA 생성
   ├─ [15] gitlab_https     → GitLab HTTPS 구성
   ├─ [11] monitoring       → kube-prometheus-stack 배포
   ├─ [11-1] monitoring-alerts → PrometheusRule / Slack 알림
   ├─ [09] healthcheck      → CNI / Service CIDR 자동 복구
   ├─ [10] etcd_backup      → etcd 스냅샷 자동 백업
   ├─ [12] argocd           → ArgoCD 배포 / GitLab 연동
   ├─ [13] ingress_nginx    → Ingress Controller 배포
   └─ [16] gitlab_runner    → K8s Executor Runner 등록
```

아래는 각 구성 요소의 상세 설정이다.

<details>
<summary><strong>Inventory 구성</strong></summary>

내용

</details>

<br>

<details>
<summary><strong>Playbook 구조 (17개 실행 순서)</strong></summary>

내용

</details>

<br>

<details>
<summary><strong>Role 구조</strong></summary>

내용

</details>

<br>

<details>
<summary><strong>group_vars 변수 관리</strong></summary>

내용

</details>

<br>

<details>
<summary><strong>멱등성 설계</strong></summary>

내용

</details>

<br>

<details>
<summary><strong>Self-Healing Playbook</strong></summary>

내용

</details>

---

## 5️⃣ 운영 활용

---

## 6️⃣ 해결한 문제