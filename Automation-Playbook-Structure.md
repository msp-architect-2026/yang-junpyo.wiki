📘 Automation-Playbook-Structure
Ansible Playbook 구조 및 Role 분리 전략
1️⃣ 설계 목적

본 Playbook 구조는 Kubernetes 멀티 노드 클러스터를
재현 가능하고 확장 가능한 자동화 구조로 구성하기 위해 설계되었다.

설계 목표는 다음과 같다.

Kubernetes 클러스터 자동 구성

Control / Worker 역할 분리

재실행 안전성 확보

기능 단위 책임 분리

Reset 이후 재구성 가능 구조 확보

2️⃣ 설계 철학

🔹 1. Single Responsibility per Role
각 Role은 하나의 책임만을 수행한다.

🔹 2. Orchestration Layer 분리
Playbook은 실행 순서를 정의하고,
Role은 실제 구성 작업을 수행한다.

🔹 3. Control / Worker 논리 분리
Inventory 그룹 기반으로 자동 역할을 매핑한다.

🔹 4. 재실행 및 Reset 고려 설계
클러스터는 언제든지 초기화 후 재구성 가능해야 하며,
자동화는 idempotent 구조로 설계한다.

3️⃣ 최종 Playbook 계층 구조 (Kubernetes 기준)

ansible-k8s/
├── ansible.cfg
├── inventory/
│ ├── inventory.ini
│ ├── group_vars/
│ └── host_vars/
├── playbooks/
│ ├── site.yml
│ ├── prepare.yml
│ ├── control-plane.yml
│ └── worker.yml
└── roles/
  ├── common
  ├── container-runtime
  ├── kubernetes-install
  ├── control-plane-init
  ├── worker-join
  ├── cni-calico
  └── reset

4️⃣ Playbook 오케스트레이션 전략

🔹 site.yml (Single Entry Point)

import_playbook: prepare.yml

import_playbook: control-plane.yml

import_playbook: worker.yml

전체 Kubernetes 자동화를 단일 실행 지점으로 통합
단계별 실행 및 검증 가능
Control → Worker 순차 실행 구조 유지

5️⃣ Role 구성 및 책임 정의

Role은 기능 단위로 분리되며, 각 계층별 책임을 명확히 정의한다.

🔹 Node Base Layer

common
OS 표준화, sysctl 설정, 커널 모듈 로드, swap 비활성화

container-runtime
CRI-O 설치 및 kubelet 연동 설정

kubernetes-install
kubeadm / kubelet 설치 및 Minor 버전 고정

🔹 Control Plane Layer

control-plane-init
kubeadm init 수행, 클러스터 초기화, Join 토큰 생성

cni-calico
CNI 배포 및 Pod 네트워크 구성

🔹 Worker Layer

worker-join
Worker 노드 클러스터 Join 및 등록 검증

🔹 Recovery Layer

reset
kubeadm reset, CNI 제거, iptables 정리

6️⃣ 실행 흐름

Provision
→ Node Standardization
→ Runtime Install
→ Control Plane Init
→ Worker Join
→ CNI Apply
→ Cluster Validation
→ Reset 가능 상태 유지