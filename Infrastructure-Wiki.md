# Kubernetes Infrastructure Automation Wiki 📘

본 Wiki는 PXE 기반 OS 자동 설치와  
Ansible 기반 Kubernetes 멀티 노드 클러스터 자동화 프로젝트의  
설계 문서 및 인프라 구조 정리 문서입니다.

---

## 📌 Wiki Documents Overview

### 🖥️ 1. System Flow
PXE → Ansible → Kubernetes 클러스터 구성까지의  
전체 자동화 흐름 및 단계별 구성 구조 설명

---

### ⚙️ 2. Automation Architecture
Ansible Playbook 실행 구조,  
Control Plane 및 Worker 자동 구성 방식,  
재현성 및 복구 전략 설명

---

### 🗂️ 3. Kubernetes Resource Structure
Node, Pod, Service, PV, PVC 간 관계 구조  
StorageClass 및 PersistentVolume 동작 구조 설명

---

### 🌐 4. Infrastructure Architecture
네트워크 구성, 서버 역할 분리,  
Storage 및 Monitoring 포함 전체 인프라 설계 구조

---

### 🧩 5. Cluster Internal Architecture
Kubernetes 내부 컴포넌트 구성  
(kube-apiserver, etcd, scheduler, controller-manager, kubelet, kube-proxy, CNI, CoreDNS)

---

본 Wiki는 인프라 자동화 관점에서  
설계 → 자동화 → 검증 → 운영 확장 흐름으로 구성되어 있다.