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

> 명령어 하나로 Control Plane 1대 + Worker 4대 + Storage 1대 + GitLab 1대  
> 총 7개 노드가 동시에 동일한 환경으로 자동 구성된다.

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
   ├─ [01] prepare            → 전체 노드 공통 환경 구성
   ├─ [02] worker_prepare     → Worker 노드 추가 설정
   ├─ [03] control_plane      → kubeadm init / Calico CNI
   ├─ [04] worker_join        → Worker 노드 클러스터 조인
   ├─ [05] storage_server     → NFS Server 구성
   ├─ [06] nfs_client         → Worker 노드 NFS 마운트
   ├─ [07] storage_dynamic    → StorageClass / Dynamic Provisioning
   ├─ [08] gitlab_server      → GitLab CE Docker 배포
   ├─ [14] gitlab_cert        → Self-signed CA 생성
   ├─ [15] gitlab_https       → GitLab HTTPS 구성
   ├─ [11] monitoring         → kube-prometheus-stack 배포
   ├─ [11-1] monitoring-alerts → PrometheusRule / Slack 알림
   ├─ [09] healthcheck        → CNI / Service CIDR 자동 복구
   ├─ [10] etcd_backup        → etcd 스냅샷 자동 백업
   ├─ [12] argocd             → ArgoCD 배포 / GitLab 연동
   ├─ [13] ingress_nginx      → Ingress Controller 배포
   └─ [16] gitlab_runner      → K8s Executor Runner 등록
```

---

아래는 각 구성 요소의 상세 설정이다.

<details>
<summary><strong>Inventory 구성</strong></summary>

Inventory는 Ansible이 제어할 노드 목록과 그룹을 정의하는 파일이다.  
그룹 단위로 Playbook 실행 대상을 지정할 수 있어  
Control Plane / Worker / Storage / GitLab을 각각 독립적으로 제어할 수 있다.
```ini
[k8s_control]
k8s-control-1 ansible_host=192.168.0.120 ansible_user=root

[k8s_workers]
k8s-worker-1 ansible_host=192.168.0.118 ansible_user=yangpyo
k8s-worker-2 ansible_host=192.168.0.181 ansible_user=yangpyo
k8s-worker-3 ansible_host=192.168.0.166 ansible_user=yangpyo
k8s-worker-4 ansible_host=192.168.0.156 ansible_user=yangpyo

[storageServers]
k8s-storage-1 ansible_host=192.168.0.155 ansible_user=yangpyo

[gitlab]
gitlab-server ansible_host=192.168.0.112 ansible_user=yangpyo
```

**ansible.cfg**
```ini
[defaults]
roles_path = ./roles
inventory = ./inventory/inventory.ini
host_key_checking = False
```

- `host_key_checking = False` — 신규 노드 접속 시 SSH 키 확인 생략  
  PXE로 새로 설치된 노드에 바로 접속 가능

**운영 관점**  
신규 노드 투입 시 `inventory.ini`에 IP 한 줄만 추가하면  
Playbook 재실행 시 해당 노드만 선택적으로 구성된다.  
Control Plane은 `ansible_user=root`, Worker는 `ansible_user=yangpyo`로 분리해  
최소 권한 원칙을 적용했다.

</details>

<br>

<details>
<summary><strong>Playbook 구조 (17개 실행 순서)</strong></summary>

`install-platform.yml`은 17개 Playbook을 순서대로 import하는 단일 진입점이다.  
실행 순서가 코드로 강제되어 의존성 오류를 사전에 차단한다.
```yaml
# install-platform.yml
- import_playbook: playbooks/01_prepare.yml
- import_playbook: playbooks/02_worker_prepare.yml
- import_playbook: playbooks/03_control_plane.yml
- import_playbook: playbooks/04_worker_join.yml
- import_playbook: playbooks/05_storage_server.yml
- import_playbook: playbooks/06_nfs_client.yml
- import_playbook: playbooks/07_storage_dynamic.yml
- import_playbook: playbooks/08_gitlab_server.yml
- import_playbook: playbooks/14_gitlab_cert.yml
- import_playbook: playbooks/15_gitlab_https.yml
- import_playbook: playbooks/11_monitoring.yml
- import_playbook: playbooks/11-1_monitoring-alerts.yml
- import_playbook: playbooks/09_healthcheck.yml
- import_playbook: playbooks/10_etcd_backup.yml
- import_playbook: playbooks/12_argocd.yml
- import_playbook: playbooks/13_ingress_nginx.yml
- import_playbook: playbooks/16_gitlab_runner_config.yml
```

| 단계 | Playbook | 대상 | 역할 |
|------|----------|------|------|
| 01 | prepare | 전체 노드 | swap / SELinux / kernel / hosts |
| 02 | worker_prepare | Worker | kubelet node-ip 고정 |
| 03 | control_plane | Control | kubeadm init / Calico CNI |
| 04 | worker_join | Worker | 클러스터 조인 |
| 05~07 | storage | Storage / Worker | NFS / StorageClass |
| 08, 14, 15 | gitlab | GitLab | CE 배포 / HTTPS / CA |
| 11, 11-1 | monitoring | Control | Prometheus / Alertmanager |
| 09 | healthcheck | Control | CNI / Service CIDR 복구 |
| 10 | etcd_backup | Control | etcd 스냅샷 백업 |
| 12 | argocd | Control | ArgoCD 배포 |
| 13 | ingress_nginx | Control | Ingress Controller |
| 16 | gitlab_runner | Control | K8s Executor Runner |
| 99 | reset_recovery | Worker | 노드 초기화 및 재조인 |

</details>

<br>

<details>
<summary><strong>Role 구조</strong></summary>

Role은 기능 단위로 모듈화된 자동화 단위다.  
Playbook에서 Role을 호출하는 구조로 재사용성과 유지보수성을 확보했다.
```
roles/
 ├── common                   ← swap / SELinux / kernel / hosts 공통 설정
 ├── container-runtime        ← CRI-O 설치 및 활성화
 ├── kubernetes-install       ← kubeadm / kubelet / kubectl 설치
 ├── kubelet-config           ← kubelet node-ip 고정 설정
 ├── control-plane-init       ← kubeadm init / admin.conf 배포
 ├── cni-calico               ← Calico CNI 적용
 ├── worker-join              ← Worker 노드 클러스터 조인 (멱등성 포함)
 ├── nfs-server               ← NFS Server 구성 및 export
 ├── nfs-client               ← Worker 노드 NFS 마운트
 ├── nfs-dynamic              ← StorageClass / Dynamic Provisioning
 ├── gitlab-server            ← GitLab CE Docker 배포
 ├── gitlab-https             ← Self-signed CA / HTTPS 구성
 ├── gitlab-runner-config     ← K8s Executor Runner 등록
 ├── monitoring-stack         ← kube-prometheus-stack Helm 배포
 ├── monitoring-alerts        ← PrometheusRule / Slack Webhook 주입
 ├── cni-healthcheck          ← Calico CrashLoop 자동 복구
 ├── service-cidr-healthcheck ← kube-proxy 자동 재시작
 ├── etcd-backup              ← etcd 스냅샷 자동 백업
 ├── argocd                   ← ArgoCD 배포 / GitLab 연동
 └── ingress-nginx            ← Ingress Controller 배포
```

**운영 관점**  
기능이 Role 단위로 분리되어 있어 특정 기능만 독립 실행이 가능하다.  
예를 들어 모니터링 알림 규칙만 재적용하거나  
ArgoCD만 재배포하는 것이 가능하다.

</details>

<br>

<details>
<summary><strong>group_vars 변수 관리</strong></summary>

`group_vars/all.yml`은 전체 Playbook에서 공통으로 사용하는 변수를 정의한다.  
민감한 정보(Webhook URL, Token)를 Playbook 코드에서 분리해  
코드와 설정값을 독립적으로 관리할 수 있다.
```yaml
# group_vars/all.yml
slack_webhook_url: "https://hooks.slack.com/services/..."
gitlab_token: "glpat-..."
```

- `slack_webhook_url` — Alertmanager Slack 알림 Webhook 주입
- `gitlab_token` — ArgoCD GitLab Repository 연동 토큰

**운영 관점**  
Slack Webhook URL이나 GitLab Token이 변경될 경우  
`all.yml` 한 파일만 수정하고 Playbook을 재실행하면  
전체 플랫폼에 자동 반영된다.  
Jinja2 템플릿을 통해 변수가 각 설정 파일에 동적으로 주입된다.

</details>

<br>

<details>
<summary><strong>멱등성 설계</strong></summary>

멱등성이란 Playbook을 몇 번 실행해도 동일한 결과를 보장하는 성질이다.  
이 프로젝트의 핵심 설계 원칙 중 하나로  
부분 실패 후 전체 재실행, 신규 노드 추가 시 기존 노드 skip이 가능하다.

**대표 멱등성 구현 — Worker Join**
```yaml
- name: Check node Ready status (from control-plane)
  shell: kubectl get node {{ inventory_hostname }} -o jsonpath='{.status.conditions[?(@.type=="Ready")].status}' 2>/dev/null || echo "NotJoined"
  delegate_to: k8s-control-1
  register: node_ready_status
  changed_when: false

# 이미 Ready면 skip
- name: Skip join if node already Ready
  meta: end_host
  when: node_ready_status.stdout == "True"

- name: Generate join command on control-plane
  command: kubeadm token create --print-join-command
  delegate_to: k8s-control-1
  run_once: true
  register: join_cmd

- name: Join cluster (with CRI-O socket enforced)
  command: "{{ join_cmd.stdout }} --cri-socket=unix:///var/run/crio/crio.sock"
  become: yes

- name: Wait until node becomes Ready
  shell: kubectl get node {{ inventory_hostname }} -o jsonpath='{.status.conditions[?(@.type=="Ready")].status}'
  delegate_to: k8s-control-1
  register: ready_check
  retries: 20
  delay: 10
  until: ready_check.stdout == "True"
```

**운영 관점**  
Playbook 재실행 시 이미 Ready 상태인 노드는 자동 skip되고  
새로 추가된 노드만 선택적으로 조인된다.  
장애 복구 후 전체 Playbook을 재실행해도 안전하다.

</details>

<br>

<details>
<summary><strong>Self-Healing Playbook</strong></summary>

장애 복구 절차를 Ansible Playbook으로 정의해  
사람의 개입 없이 자동으로 정상화한다.

**CNI CrashLoop 자동 복구 (09_healthcheck.yml)**
```yaml
- name: CNI CrashLoop Auto Recovery
  hosts: k8s_control
  become: yes
  gather_facts: no
  roles:
    - cni-healthcheck
```

calico-node CrashLoopBackOff 감지 → Pod 자동 삭제 → DaemonSet rollout 대기 → 정상화

---

**Worker 노드 초기화 및 재조인 (99_reset_recovery.yml)**

| 순서 | 작업 |
|------|------|
| 1 | Node 객체 삭제 (Control Plane에서) |
| 2 | kubelet 정지 |
| 3 | kubeadm reset -f |
| 4 | CNI config / kubelet 데이터 정리 |
| 5 | iptables 전체 flush |
| 6 | CRI-O / kubelet 재시작 |
| 7 | kubeadm join 재실행 (운영 고정 토큰 방식) |
| 8 | Node Ready 상태 대기 (retries=20, delay=10) |
| 9 | Service CIDR Healthcheck 자동 실행 |

> **04_worker_join** — `kubeadm token create`로 동적 토큰 생성  
> **99_reset_recovery** — 운영 고정 토큰 방식으로 즉각 재조인
```
노드 이탈 감지
   │
   ▼
Node 객체 삭제 → kubelet 정지 → kubeadm reset -f
   │
   ▼
CNI / kubelet 데이터 정리 → iptables flush
   │
   ▼
CRI-O / kubelet 재시작 → kubeadm join (고정 토큰)
   │
   ▼
Ready 대기 (최대 200초)
   │
   ▼
Service CIDR Healthcheck 자동 실행
   │
   ▼
✅ 노드 정상화 완료
```

**운영 관점**  
복구 절차가 코드로 정의되어 있어  
노드가 이탈할 때마다 동일한 복구 과정이 보장된다.  
재발 시 Playbook 한 번 실행으로 완전 자동 복구가 가능하다.

</details>

---

## 5️⃣ 운영 활용

- 신규 노드 투입 시 `inventory.ini` 1줄 추가 → Playbook 재실행으로 자동 구성
- 특정 기능만 재적용 시 해당 Playbook 단독 실행 가능
- 장애 복구 시 `99_reset_recovery.yml` 실행으로 노드 자동 재조인
- Slack Webhook URL / GitLab Token 변경 시 `group_vars/all.yml` 수정 → 재실행으로 전체 반영

---

## 6️⃣ 해결한 문제

| 문제 | 기존 방식 | Ansible 도입 후 |
|------|-----------|-----------------|
| 다수 노드 동시 설정 | 1대씩 수동 반복 | 전체 노드 동시 자동 적용 |
| 설정 실수 | 단계 누락 / 오타 반복 | 코드로 정의 → 항상 동일한 결과 |
| 재실행 안전성 | 재실행 시 오류 발생 | 멱등성 보장 → 몇 번이든 안전 |
| 장애 복구 | 수동 reset → 수동 조인 | Playbook 실행으로 자동 복구 |
| 설정값 관리 | 코드에 하드코딩 | group_vars로 분리 관리 |

---

> 📹 실제 동작 증빙 → [Verification](Verification)

---
[◀ 이전 PXE 기반 자동 프로비저닝](PXE-Architecture) | Ansible 자동화 | [다음 ▶ Kubernetes 클러스터](Kubernetes-Cluster-Architecture)