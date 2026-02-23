# Infrastructure Automation Platform Wiki 📘

본 Wiki는 PXE 기반 OS 자동 설치와  
Ansible 기반 Kubernetes 멀티 노드 클러스터 자동화를 중심으로  
스토리지, 모니터링, 형상관리 및 복구 전략까지 포함한  
운영형 인프라 플랫폼 설계 문서입니다.

단순 클러스터 구축이 아닌,  
재현 가능하고 복구 가능한 자동화 인프라 생명주기 관점에서 구성되었습니다.

---

📌 Wiki Documents Overview  

### 🖥️ 1. System Flow  
PXE → Ansible → Kubernetes → Storage → Monitoring → GitLab → Recovery  
까지의 전체 인프라 생명주기 흐름 및 단계별 자동화 구조 설명  

👉 참조 링크: [[System-Flow]]

---

### ⚙️ 2. Automation Architecture  

- Inventory 설계 및 역할 기반 그룹 구조 정의  
  👉 [[Automation-Inventory]]

- Ansible Playbook 구조  
  👉 [[Automation-Playbook-Structure]]

- Control / Worker 자동 구성 전략  
  👉 [[Automation-Control-Worker-Strategy]]

- Minor 버전 통일 방식  
  👉 [[Automation-Version-Management]]

- 재현성 및 복구 자동화 로직 설명  
  👉 [[Automation-Recovery-Strategy]]
---

### 🌐 3. Infrastructure Architecture
네트워크 구성  
서버 역할 분리  
Control / Worker / Storage / Management 구조  
운영 확장을 고려한 인프라 설계 설명

---

### 🗂️ 4. Kubernetes Resource Structure
Node, Pod, Service, Deployment 관계 구조  
StorageClass / PV / PVC 동작 원리  
클러스터 리소스 상호작용 구조 설명

---

### 🧩 5. Cluster Internal Architecture
Kubernetes 내부 컴포넌트 구조  
(kube-apiserver, etcd, scheduler, controller-manager, kubelet, kube-proxy, Calico, CoreDNS)

---

### 🗃️ 6. Configuration Management (GitLab)
인프라 코드 Repository 구조  
브랜치 전략  
마일스톤 및 이슈 관리 방식  
코드 기반 형상관리 체계 설명

---

### 🛠️ 7. Troubleshooting & Recovery Log
컨테이너 런타임 불일치 문제  
Pod CIDR 충돌 문제  
Minor 버전 불일치 문제  
TLS 재조인 오류  
CNI 초기화 실패 복구 과정  
실제 장애 대응 및 복구 전략 기록

---

### 🚀 8. Improvement & Future Expansion
Control Plane 고가용성 확장  
스토리지 고도화 (분산 스토리지 검토)  
GitOps(ArgoCD) 연계 계획  
운영 자동화 고도화 전략

---

본 Wiki는 다음 흐름을 기준으로 구성되어 있다:

설계 → 자동화 → 검증 → 문제 해결 → 운영 확장