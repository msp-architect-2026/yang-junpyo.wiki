# 문제 정의

---

## ▍Before. 이게 현실이었다

온프레미스 Kubernetes 환경에서 노드 하나를 새로 구성하려면 이걸 해야 했다.
```
1.  OS ISO 다운로드 및 VM에 마운트
2.  OS 설치 (파티션 설정, 네트워크 설정, 계정 설정)
3.  SELinux Permissive 설정
4.  swap 비활성화 (swapoff -a + fstab 수정)
5.  br_netfilter, overlay 커널 모듈 로드
6.  sysctl ip_forward, bridge-nf-call-iptables 설정
7.  CRI-O 설치 및 활성화
8.  kubeadm / kubelet / kubectl 설치
9.  /etc/hosts 수동 편집
10. kubeadm join 토큰 발급 및 실행
11. CNI 적용 확인
12. 노드 Ready 상태 확인
```

> **노드 1대 기준 약 2~3시간. 노드가 5대면 하루가 사라진다.**

---

## ▍문제는 시간이 아니었다

더 큰 문제는 **매번 결과가 달랐다는 것**이다.

| 실수 유형 | 증상 | 발견 시점 |
|-----------|------|-----------|
| swap을 fstab에서 안 지움 | 재부팅 후 kubelet 중단 | 나중에 |
| node-ip 미설정 | Dual NIC 환경에서 엉뚱한 IP로 노드 등록 | 클러스터 조인 후 |
| br_netfilter 누락 | Pod 간 통신 불가 | CNI 설치 후 |
| kubeadm join 토큰 만료 | Worker 조인 실패 | join 실행 시 |
| CRI-O 버전 불일치 | kubelet 시작 실패 | 설치 후 |

문서가 있어도 수작업이면 빠뜨리는 게 생긴다.  
**같은 사람이 같은 작업을 해도 결과가 달라진다.**

---

## ▍장애가 나면 더 심각했다
```
calico-node CrashLoopBackOff 발생
   │
   ├─ 원인 파악: kubectl logs / describe 반복
   │  → 평균 20~30분 소요
   │
   ├─ 수동 복구: Pod 삭제 → DaemonSet 재시작
   │  → 정상화 확인까지 추가 10~20분
   │
   └─ 재발 방지: 없음. 다음 번에 또 같은 과정 반복
```

**장애를 인지하는 것도 늦었다.**  
모니터링이 없으면 Pod가 죽어도, 노드가 NotReady가 돼도  
누군가 직접 `kubectl get nodes` 를 치기 전까지는 모른다.

---

## ▍운영 관점에서 정리하면

| 항목 | 문제 | 운영 비용 |
|------|------|-----------|
| OS 설치 | 매번 수동, 매번 다른 결과 | 노드당 2~3시간 |
| 클러스터 재구성 | 설정 순서 실수 → 디버깅 반복 | 예측 불가 |
| 장애 인지 | 모니터링 없음 → 늦은 인지 | 서비스 중단 시간 증가 |
| 장애 복구 | 수동 확인 → 수동 복구 | 매번 30분~1시간 |
| 배포 | kubectl apply 직접 실행 | 실수 가능성 상존 |
| 환경 재현 | 코드 없음 → 재현 불가 | 신규 노드마다 처음부터 |

> **이 모든 문제의 공통점은 하나다 — 사람이 개입할수록 결과가 불확실해진다.**

---

## ▍After. 이 프로젝트의 답
```
ansible-playbook ~/ansible-k8s/install-platform.yml
```

명령어 하나로:

- VM 전원 ON → PXE 부팅 → OS 자동 설치
- 전체 노드 공통 환경 자동 구성 (swap / SELinux / kernel / hosts)
- Kubernetes 클러스터 자동 구성 (kubeadm init + join)
- NFS / GitLab / ArgoCD / Monitoring 자동 구성
- CNI 장애 / Service CIDR 장애 / 노드 이탈 자동 감지 및 복구
- Slack 실시간 알림으로 장애 즉시 인지

| 항목 | Before | After |
|------|--------|-------|
| OS 설치 | 수동 ISO 부팅, 2~3시간 | PXE 자동 설치, 5~10분 |
| 클러스터 재구성 | 수작업, 결과 불확실 | Playbook 재실행, 항상 동일 |
| 장애 인지 | 직접 확인 전까지 모름 | Slack 실시간 알림 |
| 장애 복구 | 수동 30분~1시간 | 자동 복구, 수분 내 |
| 배포 | kubectl 직접 실행 | Git Push → 자동 배포 |
| 환경 재현 | 불가 | 코드로 정의, 항상 동일 |

---

> 설계 기획 및 아키텍처 의사결정 → [Design-Planning-and-Architectural-Decision](Design-Planning-and-Architectural-Decision)

---
[◀ 이전 전체 아키텍처](Overall-Architecture) | 문제 정의 | [다음 ▶ 설계 기획 및 아키텍처 의사결정](Design-Planning-and-Architectural-Decision)