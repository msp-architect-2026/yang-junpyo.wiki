# Automation - Inventory Design

## 1. Inventory 설계 개요

Ansible 자동화에서 Inventory는 단순한 서버 목록이 아니라  
클러스터의 역할 분리와 자동화 범위를 정의하는 핵심 구성 요소이다.

본 프로젝트에서는 Kubernetes Control Plane과 Worker 노드를  
역할 기반으로 명확히 분리하여 자동화 범위를 제어하도록 설계하였다.

---

## 2. Inventory 파일 구성

파일명: inventory.ini

[k8s_control]
k8s-control-1 ansible_host=192.168.0.120 ansible_user=root

[k8s_workers]
k8s-worker-1 ansible_host=192.168.0.118 ansible_user=yangpyo
k8s-worker-2 ansible_host=192.168.0.181 ansible_user=yangpyo
k8s-worker-3 ansible_host=192.168.0.166 ansible_user=yangpyo

---

## 3. 그룹 분리 전략

### 3-1. k8s_control 그룹

- Kubernetes Control Plane 노드
- kubeadm init 수행 대상
- admin.conf 생성 주체
- CNI 적용 기준 노드
- 클러스터 제어 역할

현재 단일 Control Plane 구조로 구성되어 있으며,
확장 시 다중 Control Plane 구조로 확장 가능하도록 설계되어 있다.

---

### 3-2. k8s_workers 그룹

- Worker Node 대상
- kubeadm join 수행 대상
- Pod 스케줄링 대상 노드
- 수평 확장 가능 구조

신규 Worker 노드 추가 시
Inventory에 노드만 추가하면 자동으로 Join이 수행되도록 설계하였다.

---

## 4. 접속 사용자 설계

Control Plane:
- ansible_user=root

Worker Nodes:
- ansible_user=yangpyo
- become: yes 사용

설계 의도:

- PXE 자동 설치 이후 초기 구성은 root 기반 수행
- Worker는 운영 환경을 고려하여 일반 사용자 기반 접근 유지
- Ansible에서 privilege escalation을 통해 필요한 작업 수행

---

## 5. 네트워크 구조

모든 노드는 동일 네트워크 대역 사용

Network: 192.168.0.0/24

Control Plane:
192.168.0.120

Worker Nodes:
192.168.0.118
192.168.0.181
192.168.0.166

설계 의도:

- PXE 및 Ansible 관리 네트워크 통합
- 내부 통신 단순화
- 테스트 환경에서 네트워크 복잡도 최소화

---

## 6. 자동화 범위 정의

Inventory 기반 자동화 범위는 다음과 같이 분리하였다.

1) 공통 시스템 설정 → 전체 노드 대상
2) Control Plane 구성 → k8s_control 그룹 대상
3) Worker Join 수행 → k8s_workers 그룹 대상

이 구조는 다음을 가능하게 한다.

- 역할 기반 자동화 실행
- 신규 Worker 노드 확장 시 자동 Join
- Playbook 재실행 시 범위 제어
- 재현성 확보

---

## 7. 설계 의의

Inventory 구조를 역할 기반으로 설계함으로써

- 자동화 대상 명확화
- 운영 확장성 확보
- 재현성 유지
- 유지보수 용이성 향상

을 달성하였다.

이는 단순 서버 나열이 아닌,
클러스터 아키텍처 정의의 시작점으로 설계된 구조이다.