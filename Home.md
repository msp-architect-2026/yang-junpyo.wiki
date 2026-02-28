# Infrastructure Automation Platform Wiki 📘

본 Wiki는 PXE 기반 OS 자동 설치부터  
Ansible 기반 Kubernetes 멀티 노드 클러스터 자동화,  
GitLab 기반 형상관리, 모니터링 및 알림 체계, 스토리지 연동,  
운영 안정성 자동화까지 포함한  

“운영형 Infrastructure Automation Platform” 설계 문서입니다.

단순 클러스터 구축을 넘어,
재현성을 확보한 자동화 구조를 기반으로
확장성과 복구 전략을 고려한 인프라 생명주기 관점에서 설계되었습니다.

---

📌 Wiki Documents Overview  

---

## 🧠 0. Design Planning & Architectural Decision

본 프로젝트의 설계 기획 단계에서 정의한

- 프로젝트 목표 정의
- 자동화 범위 설정
- 계층 분리 전략 수립
- 기술 스택 선택 기준
- 대안 기술 비교 분석
- 설계 제약 조건 및 환경 한계 정의

를 정리한 설계 의사결정 문서입니다.

구현 설명이 아닌,
아키텍처 설계 관점에서의 기획 기록을 다룹니다.

👉 [[Design-Planning-and-Architectural-Decision]]

---

## 🖥️ 1. System Lifecycle Flow

PXE → Ansible → Kubernetes → Storage → Monitoring → GitLab → GitOps → Recovery  

전체 인프라 자동화 흐름과  
설치 → 배포 → 운영 → 감시 → 복구 → 확장까지의  
단계별 생명주기 구조를 설명합니다.

👉 [[System-Flow]]

---

## 🖥️ 2. PXE Provisioning Architecture

PXE 기반 OS 자동 프로비저닝 설계 구조

- DHCP 기반 IP 자동 할당 구조  
- TFTP 기반 PXE Boot 파일 제공  
- FTP 기반 OS 이미지 제공  
- Kickstart 기반 무인 자동 설치 전략  
- OS 설치 완료 후 Ansible 자동화 단계 연계  

👉 [[PXE-Architecture]]

---

## ⚙️ 3. Automation Architecture

Ansible 기반 자동화 설계 구조 및 재현성 확보 전략

- Inventory 설계 및 역할 기반 그룹 구조  
  👉 [[Automation-Inventory]]

- Ansible Playbook 구조 및 Role 분리 전략  
  👉 [[Automation-Playbook-Structure]]

- Control / Worker 자동 구성 전략  
  👉 [[Automation-Control-Worker-Strategy]]

- Kubernetes Minor 버전 통일 전략  
  👉 [[Automation-Version-Management]]

- 재현성 검증 및 Reset 이후 복구 자동화 로직  
  👉 [[Automation-Recovery-Strategy]]

- 멀티 NIC 자동 감지 및 node-ip 자동 설정 전략  
  👉 [[Automation-Network-Stability-Strategy]]

- Service CIDR 및 CNI 헬스체크 자동화 구조  
  👉 [[Automation-Network-Healthcheck]]

---

## 🌐 4. Infrastructure Architecture
 운영 확장을 고려한 계층형 인프라 설계 구조

---

 설계 개요

본 인프라는 PXE 기반 OS 자동 설치와 Ansible 구성 자동화를 통해  
Kubernetes 클러스터를 구축하고,

그 위에 네트워크, 스토리지, CI/CD, 모니터링을 포함한  
운영 플랫폼을 통합한 계층형 구조로 설계되었다.

구축 계층(Provisioning)과 운영 계층(Operation)을 분리하여  
책임 범위를 명확히 하고 확장성과 재현성을 확보하였다.

---

전체 인프라 계층 구조

User / Admin  
&nbsp;&nbsp;&nbsp;&nbsp;↓  

**Provisioning Layer**  
&nbsp;&nbsp;&nbsp;&nbsp;PXE Provisioning Architecture  
&nbsp;&nbsp;&nbsp;&nbsp;↓  
&nbsp;&nbsp;&nbsp;&nbsp;Ansible Automation Architecture  
&nbsp;&nbsp;&nbsp;&nbsp;↓  

**Operation Layer**  
&nbsp;&nbsp;&nbsp;&nbsp;Kubernetes & Platform Infrastructure  

---

각 세부 아키텍처는 아래 페이지에서 상세히 설명한다.

- [PXE 기반 OS 자동 프로비저닝 아키텍처](PXE-Architecture)
- [Ansible 기반 구성 자동화 아키텍처](Ansible-Architecture)
- [Kubernetes & Platform 통합 아키텍처](Kubernetes-Platform-Architecture)
- [전체 인프라 통합 아키텍처](Overall-Architecture)

---

## 🗂️ 5. Kubernetes Resource Architecture

클러스터 내부 리소스 상호작용 구조

- Node / Pod / Service / Deployment 관계
- kube-proxy 및 Service 동작 원리
- Calico CNI 동작 구조
- StorageClass / PV / PVC 동작 흐름
- HPA 및 확장 구조 개요

👉 [[Kubernetes-Resource-Structure]]

---

## 🧩 6. Cluster Internal Architecture

Kubernetes 내부 컴포넌트 및 네트워크 구조

- kube-apiserver
- etcd
- scheduler
- controller-manager
- kubelet
- kube-proxy
- Calico
- CoreDNS

Control Plane과 Worker 간 상호작용 구조를 설명합니다.

👉 [[Cluster-Internal-Architecture]]

---

## 🗃️ 7. Configuration & CI/CD Platform (GitLab)

GitLab 기반 인프라 형상관리 및 CI/CD 자동화 체계

- 인프라 코드 Repository 구조 설계
- 브랜치 전략 및 코드 리뷰 프로세스
- GitLab Runner 자동 등록 구조
- Container Registry 연동
- CI 기반 Helm 자동 배포 전략

👉 [[GitLab-Configuration-Management]]

---

## 📊 8. Monitoring & Observability Architecture

Prometheus + Grafana + Alertmanager 기반 운영 관측 체계

- Prometheus Helm 기반 자동 배포
- Node Exporter 및 kube-state-metrics 구성
- Grafana 대시보드 자동 Import
- Alertmanager 장애 알림 정책
- Node NotReady / Pod CrashLoop 알림 전략

👉 [[Monitoring-Architecture]]

---

## 💾 9. Storage Architecture

NFS 기반 스토리지 자동 구성 및 Kubernetes 연동

- NFS 서버 자동 구축
- StorageClass 자동 생성
- PV / PVC 자동 배포 및 검증
- 볼륨 마운트 테스트 전략
- 데이터 유지 및 복구 검증

👉 [[Storage-Architecture]]

---

## 🛠️ 10. Troubleshooting & Recovery Log

실제 트러블슈팅 사례 및 복구 전략 기록

- 컨테이너 런타임 불일치 문제
- Pod CIDR 충돌 문제
- Minor 버전 불일치 문제
- TLS 재조인 오류
- CNI 초기화 실패 복구
- Service CIDR 접근 실패 문제
- iptables 체인 꼬임 문제
- 멀티 NIC 환경 오류 대응

👉 [[Troubleshooting-Log]]

---

## 🚀 11. Improvement & Future Expansion

운영 고도화 및 확장 전략

- Control Plane 고가용성(HA) 확장
- GitOps(ArgoCD) 자동화 연계
- 분산 스토리지 검토 (Ceph 등)
- HPA 기반 자동 스케일링 고도화
- 운영 안정성 자동 복구 전략 강화

👉 [[Improvement-Roadmap]]

---

📌 본 Wiki는 다음 인프라 생명주기 흐름을 기준으로 구성됩니다:

설계 → 자동화 → 검증 → 관측 → 문제 해결 → 복구 → 운영 확장

단순 실습 문서가 아닌,  
운영형 자동화 플랫폼 설계 문서로 작성되었습니다.