# 릴리즈 기록

---

## 1️⃣ 개요

이 페이지는 인프라 자동화 플랫폼의 구성 이력과 주요 변경 사항을 기록한다.  
모든 변경 사항은 GitLab Self-hosted 저장소에서 버전 관리되며  
커밋 이력으로 추적 가능하다.

---

## 2️⃣ 릴리즈 이력

### v1.0.0 — 2026-02-28 기반 구성 완료

**클러스터 기본 구성**

| 항목 | 내용 |
|------|------|
| Kubernetes | v1.30.14 |
| CRI-O | v1.30.10 |
| OS | Rocky Linux 9.3 |
| CNI | Calico v3.27.5 |
| 노드 구성 | Control Plane 1 + Worker 4 |

- PXE 기반 OS 자동 설치 구성 완료
- kubeadm 기반 Kubernetes 클러스터 구성 완료
- NFS 스토리지 서버 구성 및 Dynamic Provisioning 완료
- etcd 첫 번째 스냅샷 생성 (`etcd-snapshot-2026-02-28-174059.db`)

---

### v1.1.0 — 2026-03-03 플랫폼 자동화 완성

**GitLab 저장소 초기화**
```
2026-03-03  Initial commit
2026-03-03  Initial infra repository structure
2026-03-03  [docs] branch: define branch strategy and commit policy
2026-03-03  [docs] add merge request template
```

- GitLab Self-hosted 저장소 초기화
- 브랜치 전략 및 커밋 정책 문서화
- Merge Request 템플릿 추가
- Ansible 자동화 코드 구조 확립

---

### v1.2.0 — 2026-03-05 모니터링 / GitOps 완성
```
2026-03-05  [feat] add argocd, ingress, monitoring, gitlab-https, runner-config roles and playbooks
2026-03-05  [security] replace slack webhook url with variable
2026-03-05  [fix] add infra-test as regular directory
```

- ArgoCD GitOps 연동 완료
- Nginx Ingress Controller 배포 완료
- kube-prometheus-stack 모니터링 스택 배포 완료
- GitLab HTTPS Self-signed 인증서 구성 완료
- GitLab Runner K8s Executor 구성 완료
- **[보안]** Slack Webhook URL 하드코딩 → group_vars/all.yml 변수로 교체
- etcd 스냅샷 생성 (`etcd-snapshot-2026-03-05-123349.db`)

---

### v1.3.0 — 2026-03-06 ~ 03-09 안정화
```
2026-03-08  remove: infra-test directory
```

- infra-test 디렉토리 구조 정리
- Worker 노드 재구성 및 안정화 (k8s-worker-1~4)
- k8s-worker-5 제거 (inventory에서 삭제 / kubectl delete node 완료)
- etcd 스냅샷 정기 생성
  - `etcd-snapshot-2026-03-06-125113.db`
  - `etcd-snapshot-2026-03-08-223520.db`
  - `etcd-snapshot-2026-03-08-230604.db`
  - `etcd-snapshot-2026-03-09-150322.db`

---

## 3️⃣ 현재 클러스터 상태 (v1.3.0 기준)

| 항목 | 상태 |
|------|------|
| Kubernetes | v1.30.14 ✅ |
| 노드 | Control Plane 1 + Worker 4 (전체 Ready) ✅ |
| CNI | Calico v3.27.5 (전체 Running) ✅ |
| 스토리지 | nfs-client StorageClass (default) ✅ |
| 모니터링 | Prometheus / Grafana / Alertmanager (전체 Running) ✅ |
| GitOps | ArgoCD (NodePort 30499) ✅ |
| CI/CD | GitLab Runner K8s Executor ✅ |
| 알림 | Slack #qwe 연동 ✅ |

---

## 4️⃣ 서비스 접속 정보

| 서비스 | 접속 주소 | 계정 |
|--------|-----------|------|
| GitLab | `https://192.168.0.112` | root |
| ArgoCD | `http://192.168.0.120:30499` | admin / (Ansible Vault로 관리) |
| Prometheus | `http://192.168.0.120:30860` | — |
| Grafana | `http://192.168.0.120:30300` | admin / (설치 시 플레이북이 출력) |
| Alertmanager | `http://192.168.0.120:31257` | — |
| sample-app | `http://192.168.0.120:30080` | — |

---
[◀ 이전 운영 정책](Operational-Policy) | 릴리즈 기록 | [다음 ▶ 스프린트 회고](Sprint-Retrospective)