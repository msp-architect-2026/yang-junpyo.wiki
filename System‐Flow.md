# 🖥️ 1. System Flow

본 프로젝트의 System Flow는 단순 Kubernetes 설치 과정이 아닌,
Provisioning → Automation → Cluster Formation → Storage → Monitoring →
Configuration Management → Recovery 까지 포함한
전체 인프라 생명주기 관점으로 설계되었다.

---

## 1. 전체 인프라 생명주기 흐름

PXE Boot
→ Kickstart 기반 OS 자동 설치
→ Ansible 공통 시스템 설정
→ Kubernetes Control Plane 구성
→ Worker 노드 자동 Join
→ CNI 적용 (Calico)
→ Storage 연동 (NFS)
→ Monitoring 구성 (Prometheus / Grafana)
→ GitLab 기반 형상관리
→ 재현성 검증 및 복구 전략

---

## 2. Provisioning Layer (PXE 기반 자동 설치)

설계 목적
- 수동 OS 설치 제거
- 동일한 서버 환경 재현
- 설치 단계 표준화

구성 요소
- DHCP Server
- TFTP Server
- Kickstart 파일
- Rocky Linux ISO

동작 흐름
1. 노드 PXE 부팅
2. DHCP에서 부팅 이미지 제공
3. TFTP를 통해 커널/이미지 로드
4. Kickstart 기반 자동 설치
5. 네트워크 및 기본 패키지 자동 설정

결과
표준화된 노드 환경 자동 생성

---

## 3. Configuration Automation Layer (Ansible)

공통 시스템 설정
- swap off
- br_netfilter 활성화
- sysctl 설정
- 방화벽 및 SELinux 설정 조정
- CRI-O 설치 및 활성화
- kubelet 설치 및 enable

목표
Kubernetes 실행을 위한 노드 환경 자동 구성

---

## 4. Cluster Formation Layer

Control Plane 구성
- Kubernetes repo 자동 등록
- kubeadm init 자동 실행
- admin.conf 자동 배포
- Pod CIDR 설정

설계 고려사항
- Minor 버전 통일
- 물리망과 Pod CIDR 충돌 방지

Worker Join 자동화
- kubeadm token 동적 생성
- Join 여부 조건 검사
- reset 전략 적용
- Ready 상태까지 자동 대기

검증 결과
All Nodes Ready 상태 확인

---

## 5. Cluster Networking Layer

Pod CIDR 설계
- 10.244.0.0/16 사용
- 물리망(192.168.x.x)과 충돌 방지

Calico CNI 적용
- calico-node DaemonSet 배포
- Pod 간 통신 검증
- CoreDNS 정상 동작 확인

실제 경험
- Runtime 불일치로 인한 CNI 초기화 실패
- Minor 버전 차이로 Node NotReady 발생
- 재설정 후 정상화

---

## 6. Storage Integration Layer

NFS 서버 자동 구성
- nfs-utils 설치
- /nfs export 설정
- exportfs 자동 적용

Kubernetes 연동
- StorageClass 생성
- PersistentVolume 생성
- PersistentVolumeClaim 생성
- Pod 볼륨 마운트 테스트

결과
영속 스토리지 정상 연동 확인

---

## 7. Monitoring & Observability Layer

- Prometheus 배포
- Node Exporter 적용
- Grafana 대시보드 구성
- 노드 리소스 및 Pod 상태 시각화

목표
운영 관점에서 클러스터 상태 실시간 관측

---

## 8. Configuration Management Layer (GitLab)

- 인프라 코드 저장소 관리
- 브랜치 전략 수립
- 마일스톤 및 이슈 관리
- 변경 이력 추적

목표
코드 기반 인프라 형상 관리 체계 확립

---

## 9. Recovery & Reproducibility Strategy

- kubeadm reset 기반 재조인 전략
- TLS 인증서 재발급 대응
- CNI 재설치 전략
- 전체 플레이북 재실행 검증

핵심 의미
장애 발생 시 자동 복구 가능한 구조 확보

---

## 10. System Flow 설계 의의

본 프로젝트는 단순 Kubernetes 구축이 아닌,

- 자동화 기반 인프라 구성
- 형상관리 기반 운영
- 네트워크 및 스토리지 통합
- 모니터링 기반 운영 관측
- 실제 장애 복구 검증

을 포함한 운영형 인프라 플랫폼을 목표로 설계되었다.