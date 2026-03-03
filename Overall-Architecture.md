<img src="https://github.com/user-attachments/assets/763ace7e-cc0b-4ebd-ad3e-dda50faac94d" 
     alt="architecture_v9" 
     style="width:120%; max-width:none;">

## 🌐 Kubernetes & Platform 통합 아키텍처

### 0️⃣ Provisioning Layer
- PXE Server (DHCP/TFTP/FTP 기반 OS 자동 설치)  
- Kickstart를 이용한 Rocky Linux 배포  
- Ansible Engine으로 구성 자동화, Inventory 및 Playbook 적용  
- 초기 VM 설정과 운영 환경 구축을 자동화하여 재현성 확보  

클러스터 구축 이전 단계의 자동화 계층으로, Kubernetes 운영 환경의 기반을 제공한다.

---

### 1️⃣ 설계 목적
본 아키텍처는 PXE/Ansible 기반 프로비저닝부터 Kubernetes 클러스터,  
CI/CD, 네트워크, 스토리지, 모니터링, 복구 전략을 통합한 운영 플랫폼 구조를 설명한다.  

인프라 구축 완료 이후의 서비스 운영 관점을 기준으로 설계되었으며,  
배포 자동화부터 장애 감지 및 복구까지의 흐름을 하나의 통합 구조로 표현하였다.

---

### 2️⃣ 아키텍처 개요
본 구조는 다음 여섯 가지 핵심 영역으로 구성된다.

#### ① Kubernetes Core Layer
- Control Plane (Dual NIC 구조)  
- Worker Nodes (CRI-O 기반)  
- Pod Network (Calico CNI)  
- Service Network (ClusterIP 기반)  

클러스터 내부의 오케스트레이션, 네트워크 격리, 서비스 라우팅을 담당하는 핵심 계층이다.

#### ② CI/CD Integration Layer
- GitLab VM  
- GitLab Runner (Kubernetes Executor)  
- Container Registry  

개발자의 코드 변경이 자동 빌드 및 이미지 푸시를 거쳐  
Kubernetes API를 통해 배포되는 운영 자동화 흐름을 구성한다.

#### ③ Monitoring & Observability Layer
- Prometheus  
- kube-state-metrics  
- Node Exporter (Cluster / GitLab VM)  
- Grafana  
- Alertmanager → Slack 알림 연계  

클러스터 상태, 노드 자원, CI 서버 상태를 통합 관측하며,  
이상 발생 시 외부 알림 체계를 통해 운영 대응을 지원한다.

#### ④ Storage Layer
- PersistentVolume / PersistentVolumeClaim  
- External NFS Server  

상태 저장 워크로드의 영속성을 보장하며,  
클러스터 외부 스토리지와 연계하여 데이터 안정성을 확보한다.

#### ⑤ Automated Stability & Recovery Layer
- Service CIDR Health Monitoring (10.96.0.1)  
- CNI CrashLoop 대응 전략  
- kubeadm reset 자동 정리  
- VMware Snapshot 기반 복구 전략  
- GitLab 및 NFS 백업 전략  

수동 개입을 최소화하고 운영 중 발생 가능한 장애에 대해  
선제적 감지 및 복구 흐름을 정의하였다.

---

### 3️⃣ 설계 특징
- 구축 계층과 운영 계층의 명확한 분리  
- 네트워크 대역 분리를 통한 구조적 안정성 확보  
- CI/CD와 Kubernetes API의 직접 연계  
- 클러스터 외부 자원(GitLab, NFS)과의 통합 운영  
- 모니터링 및 복구 전략을 포함한 운영형 설계  

---

### 4️⃣ 아키텍처의 의미
본 통합 아키텍처는 단순한 Kubernetes 구성도가 아닌,  
서비스가 실제로 운영되는 플랫폼 구조를 표현한다.  

PXE + Ansible 기반 프로비저닝 → Kubernetes 클러스터 → CI/CD 배포 → 관측 → 알림 → 복구  
로 이어지는 운영 전 주기를 하나의 체계로 정의함으로써  
확장 가능하고 재현 가능한 운영 환경을 목표로 한다.

---

### 5️⃣ 아키텍처 이미지
<img src="https://github.com/user-attachments/assets/763ace7e-cc0b-4ebd-ad3e-dda50faac94d" 
     alt="Overall Architecture" 
     style="width:100%; height:auto;">