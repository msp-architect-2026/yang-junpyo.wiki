🖥️ 1. System Flow

본 프로젝트의 System Flow는 단순 Kubernetes 설치 절차가 아니라,  
Provisioning → Automation → Cluster Formation → Networking → Storage → Monitoring → Configuration Management → Recovery  
까지 이어지는 인프라 생명주기 흐름을 고려하여 설계되었다.

구축 완료 자체를 목표로 하지 않고,
재현 가능한 자동화 기반 위에 운영 확장과 복구 전략을 고려한 구조로 구성하였다.

---

1️⃣ 전체 인프라 생명주기 흐름

PXE Boot  
→ Kickstart 기반 OS 자동 설치  
→ Ansible 공통 시스템 설정  
→ Kubernetes Control Plane 구성  
→ Worker 노드 자동 Join  
→ CNI 적용 (Calico)  
→ Storage 연동 (NFS)  
→ Monitoring 구성 (Prometheus / Grafana)  
→ GitLab 기반 형상관리  
→ 재현성 검증 및 복구 전략 적용

---

2️⃣ Provisioning Layer (PXE 기반 자동 설치)

🎯 설계 목적
- 수동 OS 설치 제거
- 동일한 서버 환경 재현
- 설치 단계 표준화

📦 구성 요소
- DHCP Server
- TFTP Server
- Kickstart 파일
- Rocky Linux ISO

🔁 동작 흐름
- 노드 PXE 부팅
- DHCP에서 부팅 이미지 정보 수신
- TFTP 통해 커널 및 initrd 로드
- Kickstart 기반 자동 설치 수행
- 네트워크 및 기본 패키지 자동 구성

✅ 결과
표준화된 Kubernetes 노드 환경 자동 생성 기반 확보
<img width="328" height="309" alt="image" src="https://github.com/user-attachments/assets/d50bf4f1-b4cc-4521-ae1d-3ffd0e7c1f5a" />

---

3️⃣ Configuration Automation Layer (Ansible)

📌 공통 시스템 설정 자동화
- swap off
- br_netfilter 활성화
- sysctl 설정
- SELinux / 방화벽 조정
- CRI-O 설치 및 활성화
- kubelet 설치 및 enable

🎯 목표
Kubernetes 실행을 위한 노드 환경을 코드 기반으로 자동 구성
<img width="619" height="232" alt="image" src="https://github.com/user-attachments/assets/47cb6b3a-be9f-4953-a02a-53b06ac0f7f7" />

---

4️⃣ Cluster Formation Layer

🔷 Control Plane 구성
- Kubernetes repo 자동 등록
- kubeadm init 자동 실행
- admin.conf 자동 배포
- Pod CIDR 설정

📌 설계 고려사항
- Kubernetes Minor 버전 통일
- 물리망과 Pod CIDR 충돌 방지

🔷 Worker Join 자동화
- kubeadm token 동적 생성
- Join 여부 조건 검사
- 필요 시 reset 전략 적용
- Ready 상태까지 대기

✅ 검증 결과
All Nodes Ready 상태 확인
<img width="419" height="108" alt="image" src="https://github.com/user-attachments/assets/e97c4da9-9737-4afd-9741-8df33e55183f" />

---

5️⃣ Cluster Networking Layer

📌 Pod CIDR 설계
- 10.244.0.0/16 사용
- 물리망(192.168.x.x)과 충돌 방지

📌 Calico CNI 적용
- calico-node DaemonSet 배포
- Pod 간 통신 검증
- CoreDNS 정상 동작 확인

🔎 실제 장애 경험
- Container Runtime 불일치로 인한 CNI 초기화 실패
- Minor 버전 차이로 Node NotReady 발생
- 재설정 후 정상화

👉 네트워크 계층 문제에 대한 복구 전략 검증
<img width="590" height="293" alt="image" src="https://github.com/user-attachments/assets/0b7c2fbc-7cce-4905-aec0-1e6015d321fd" />

---

6️⃣ Storage Integration Layer

📌 NFS 서버 자동 구성
- nfs-utils 설치
- /nfs export 설정
- exportfs 자동 적용

📌 Kubernetes 연동
- StorageClass 생성
- PersistentVolume 생성
- PersistentVolumeClaim 생성
- Pod 볼륨 마운트 테스트

✅ 결과
영속 스토리지 연동 및 동작 검증 완료

---

7️⃣ Monitoring & Observability Layer

- Prometheus 배포
- Node Exporter 적용
- Grafana 대시보드 구성
- 노드 리소스 및 Pod 상태 시각화

🎯 목표
운영 관점에서 클러스터 상태를 관측 가능한 구조 확보

(※ Alert 자동화 및 고급 운영 정책은 확장 단계로 계획)

---

8️⃣ Configuration Management Layer (GitLab)

- 인프라 코드 저장소 관리
- 브랜치 전략 수립
- 마일스톤 및 이슈 관리
- 변경 이력 추적

🎯 목표
코드 기반 인프라 형상 관리 체계 확립

(※ CI/CD 기반 완전 배포 자동화는 확장 단계 포함)

---

9️⃣ Recovery & Reproducibility Strategy

- kubeadm reset 기반 재조인 전략
- TLS 인증서 오류 대응 경험
- CNI 재설치 전략 검증
- 전체 플레이북 재실행 검증

🎯 핵심 의미
재구성 및 재배포가 가능한 자동화 기반 확보

(※ 완전 자동 장애 복구 시스템은 향후 고도화 단계)
<img width="421" height="107" alt="image" src="https://github.com/user-attachments/assets/76ccba80-9f46-4f1d-9e7b-d0c65f25fb44" />

---

🔟 System Flow 설계 의의

본 프로젝트는 단순 Kubernetes 구축 실습이 아닌,

- 자동화 기반 인프라 구성
- 형상관리 기반 운영 체계 수립
- 네트워크 및 스토리지 통합 설계
- 모니터링 기반 운영 관측 구조 확보
- 실제 장애 복구 경험 반영

을 포함한 운영 지향 인프라 플랫폼 설계를 목표로 한다.

설계 → 자동화 → 검증 → 장애 대응 → 운영 확장  
이라는 인프라 생명주기 흐름을 기반으로 구성되었다.