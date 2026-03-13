# 온프레미스 Kubernetes 인프라 자동화 플랫폼

---

## ▍이런 상황, 겪어본 적 있는가

> 노드 하나 교체할 때마다 OS 설치부터 다시 한다.  
> 테스트 환경 초기화할 때마다 설정이 조금씩 달라진다.  
> 클러스터 재구성에 반나절이 사라진다.

온프레미스 Kubernetes 환경에서 이 문제는 구조적이다.  
같은 사람이 작업해도, 수작업이면 매번 결과가 미묘하게 달라진다.  
swap이 재부팅 후 살아있거나, kubelet node-ip가 빠져있거나, CNI가 뜨다 말거나.

---

## ▍그래서 만들었다

**"언제 실행해도, 결과가 같은 인프라"**

VM 전원을 켜는 순간부터  
Kubernetes 클러스터 + GitLab + NFS + ArgoCD + 모니터링까지  
**명령어 하나**로 전체가 올라온다.
```bash
ansible-playbook ~/ansible-k8s/install-platform.yml
```

---

## ▍Before / After

| 항목 | 수동 구성 | 이 플랫폼 |
|------|-----------|-----------|
| OS 설치 | 노드마다 수동 ISO 부팅 | PXE 부팅 → 자동 설치 |
| 클러스터 구성 | kubeadm 명령어 직접 입력 | Ansible Playbook 자동 실행 |
| 노드 재구성 시간 | 2~3시간 | 30분 내외 |
| 환경 재현성 | 수작업마다 결과가 달라짐 | 코드로 정의 → 항상 동일 |
| 장애 복구 | 수동 확인 후 재조인 | Self-Healing 자동 복구 |
| 배포 | kubectl apply 직접 실행 | Git Push → 자동 배포 |

---

## ▍프로젝트 목표

- VM 전원 인가 → OS 자동 설치 (PXE + Kickstart)
- 단일 Playbook으로 전체 플랫폼 자동 구성 (Ansible)
- 멀티 노드 Kubernetes 클러스터 자동 구성 (kubeadm)
- PVC 요청 즉시 PV 자동 생성 (NFS Dynamic Provisioning)
- 코드 Push만으로 빌드 → 배포 자동화 (GitLab CI/CD + ArgoCD)
- 장애 자동 탐지 및 Slack 알림 (Prometheus + Alertmanager)

---

## ▍프로젝트 특징

- **재현성** — 코드로 정의된 인프라, 언제든 동일하게 재구성 가능
- **멱등성** — 몇 번 실행해도 결과가 같음. 부분 실패 후 재실행 안전
- **자기 회복** — CNI 장애, 노드 이탈 시 자동 감지 및 복구
- **가시성** — Grafana 대시보드 + Slack 실시간 알림으로 운영 상태 상시 파악
- **추적 가능성** — 모든 인프라 변경이 Git 커밋으로 기록됨

---
[◀ 이전 Home](Home) | 프로젝트 소개 | [다음 ▶ 기술 스택 선정 근거](Tech-Stack-Decision)
