# Automation - Inventory Design

## 1. Inventory 설계 개요

Ansible Inventory는 단순한 서버 목록이 아니라  
플랫폼의 역할 분리와 자동화 범위를 정의하는 핵심 구성 요소이다.

본 프로젝트는 Provisioning → Automation → Cluster → Storage  
까지 포함하는 운영형 인프라 플랫폼을 목표로 하므로,  
서버 역할을 명확히 분리하여 Inventory를 설계하였다.

---

## 2. 최종 Inventory 구성 (운영 완성형 기준)

파일명: inventory.ini

[provisioning]
- pxe-ansible ansible_host=192.168.0.100 ansible_user=root

[k8s_control]
- k8s-control-1 ansible_host=192.168.0.120 ansible_user=root

[k8s_workers]
- k8s-worker-1 ansible_host=192.168.0.118 ansible_user=yangpyo
- k8s-worker-2 ansible_host=192.168.0.181 ansible_user=yangpyo
- k8s-worker-3 ansible_host=192.168.0.166 ansible_user=yangpyo

[k8s_storage]
- k8s-storage-1 ansible_host=192.168.0.130 ansible_user=root
<img width="453" height="131" alt="image" src="https://github.com/user-attachments/assets/b9332e17-1516-478a-ae98-33188861c51e" />

---

## 3. 그룹 분리 전략

### 3-1. provisioning 그룹 (pxe-ansible)

- PXE 서버
- DHCP / TFTP 관리
- Kickstart 파일 관리
- Ansible 실행 서버
- Kubernetes 구성 자동화 제어 노드

설계 의도:
Provisioning 계층과 Kubernetes 클러스터를 논리적으로 분리하여  
설치 단계와 운영 단계를 구분한다.

---

### 3-2. k8s_control 그룹

- Kubernetes Control Plane 노드
- kubeadm init 수행 대상
- admin.conf 생성 주체
- CNI 배포 기준 노드
- 클러스터 제어 역할

현재 단일 Control Plane 구조이나,
확장 시 다중 Control Plane으로 확장 가능하도록 설계하였다.

---

### 3-3. k8s_workers 그룹

- Worker Node 대상
- kubeadm join 수행 대상
- Pod 스케줄링 수행
- 수평 확장 가능 구조

신규 Worker 노드 추가 시  
Inventory에 노드만 추가하면 자동 Join이 수행되도록 설계하였다.

---

### 3-4. k8s_storage 그룹

- NFS 서버 역할
- /nfs export 관리
- PersistentVolume 백엔드 제공
- 스토리지 서비스 전용 노드

설계 의도:
스토리지를 클러스터 외부 독립 노드로 구성하여  
운영 안정성과 확장성을 확보한다.

---

## 4. 접속 사용자 설계

Provisioning / Control / Storage:
- ansible_user=root

Worker Nodes:
- ansible_user=yangpyo
- become: yes 사용

설계 의도:

- PXE 및 초기 구성은 root 기반 수행
- Worker는 운영 환경을 고려하여 일반 사용자 기반 접근 유지
- Ansible privilege escalation을 통해 필요한 작업 수행

---

## 5. 네트워크 구조 (완성형 기준)

Network: 192.168.0.0/24

pxe-ansible:   192.168.0.100
Control Plane: 192.168.0.120
Workers:
- 192.168.0.118
- 192.168.0.181
- 192.168.0.166
Storage:
- 192.168.0.130

설계 의도:

- Provisioning / Cluster / Storage 동일 대역 구성 (Lab 환경 기준)
- 내부 통신 단순화
- 향후 Management / Service 네트워크 분리 확장 가능

---

## 6. 자동화 범위 정의 (운영 완성형 기준)

Inventory 기반 자동화 범위는 다음과 같이 분리하였다.

1) PXE 및 Provisioning 관리 → provisioning 그룹
2) 공통 시스템 설정 → 전체 노드 대상
3) Control Plane 구성 → k8s_control 그룹
4) Worker Join 수행 → k8s_workers 그룹
5) Storage 서버 구성 → k8s_storage 그룹
6) Monitoring / GitLab는 Kubernetes 내부 배포

이 구조는 다음을 가능하게 한다.

- 역할 기반 자동화 실행
- 신규 Worker 확장 자동화
- Storage 노드 분리 운영
- Playbook 재실행 시 범위 제어
- 전체 플랫폼 재현성 확보

---

## 7. 설계 의의

Inventory 구조를 플랫폼 역할 기반으로 설계함으로써

- Provisioning 계층 분리
- Cluster 계층 명확화
- Storage 독립성 확보
- 운영 확장성 확보
- 재현성 유지
- 유지보수 용이성 향상

을 달성하였다.

이는 단순 서버 나열이 아니라,

Provisioning → Cluster → Storage → 운영 확장

으로 이어지는 인프라 플랫폼 아키텍처의 시작점으로 설계된 구조이다.