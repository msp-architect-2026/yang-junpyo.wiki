# 운영 정책

---

## 1️⃣ 개요

이 프로젝트의 운영 정책은 실제 구현된 자동화 코드를 기반으로 정의된다.  
모든 정책은 Ansible Playbook / GitLab CI / Kubernetes 설정으로 강제되며  
운영자의 실수나 누락을 코드 레벨에서 방지한다.

---

## 2️⃣ Playbook 실행 정책

| 정책 | 내용 |
|------|------|
| 전체 구성 | `ansible-playbook ~/ansible-k8s/install-platform.yml` 단일 명령으로 실행 |
| 멱등성 보장 | 이미 구성된 단계는 skip, 실패하거나 누락된 단계만 재실행 |
| 변경 전 백업 | 클러스터 변경 전 `10_etcd_backup.yml` 실행으로 etcd 스냅샷 생성 |
| 단독 실행 | 특정 Playbook만 단독 실행 가능 (모니터링 / 백업 / 알림 규칙 등) |
| 특정 노드 | `--limit` 옵션으로 특정 노드만 대상으로 실행 가능 |

**Playbook 실행 순서 원칙**
```
변경 전
   └─ ansible-playbook playbooks/10_etcd_backup.yml  ← etcd 백업 먼저

변경 후
   └─ ansible-playbook install-platform.yml          ← 전체 재구성 또는 단독 Playbook
```

---

## 3️⃣ 배포 정책

| 정책 | 내용 |
|------|------|
| 배포 트리거 | main 브랜치 Push 시에만 배포 실행 |
| 빌드 트리거 | 모든 브랜치 Push 시 빌드 실행 |
| 이미지 태그 | CI_COMMIT_SHORT_SHA로 커밋 기반 태그 사용 |
| 배포 방식 | Helm upgrade --install (멱등성 보장) |
| GitOps | ArgoCD가 GitLab 저장소 변경 감지 → 자동 Sync |
```yaml
# .gitlab-ci.yml
deploy:
  only:
    - main
```

> main 브랜치 외 브랜치는 빌드만 실행되고 배포는 트리거되지 않는다.

---

## 4️⃣ 변경 관리 정책

| 정책 | 내용 |
|------|------|
| 인프라 코드 | GitLab Self-hosted 저장소에서 버전 관리 |
| 민감 정보 | group_vars/all.yml에서만 관리 (Slack Webhook / GitLab Token) |
| 설정 변경 | 코드 수정 → Git Push → Playbook 재실행으로 적용 |
| 이력 관리 | 모든 배포 이력이 GitLab CI 로그로 자동 기록 |

**민감 정보 관리**
```yaml
# ~/ansible-k8s/group_vars/all.yml
slack_webhook_url: "https://hooks.slack.com/..."
gitlab_token: "glpat-..."
```

> 민감 정보는 group_vars/all.yml 한 곳에서만 관리한다.  
> 변경 시 이 파일만 수정하고 Playbook을 재실행하면 전체 노드에 자동 반영된다.

---

## 5️⃣ 모니터링 및 알림 정책

| 정책 | 내용 |
|------|------|
| 알림 채널 | Slack #qwe |
| 장애 알림 | 자동 감지 → 즉시 Slack 전송 |
| 해소 알림 | 장애 해소 시 자동 Slack 전송 (send_resolved: true) |
| 알림 규칙 변경 | `11-1_monitoring-alerts.yml` 단독 실행으로 즉시 반영 |
| 메트릭 보존 | 7일 (Prometheus retention: 7d) |

**알림 규칙**

| 알림 | 조건 | 심각도 |
|------|------|--------|
| NodeHighCPUUsage | CPU > 80% / 1분 지속 | warning |
| NodeHighMemoryUsage | Memory > 85% / 1분 지속 | warning |
| PodCrashLooping | restart rate 초과 / 1분 지속 | critical |

---

## 6️⃣ 접근 권한 정책

| 정책 | 내용 |
|------|------|
| SSH 인증 | 키 기반 인증만 허용 |
| Ansible 접속 | pxe-ansible(192.168.0.101)에서만 실행 |
| Control Plane 접속 | root@pxe-ansible / yangpyo@pxe-ansible 키만 허용 |
| Worker 노드 접속 | yangpyo@pxe-ansible 키만 허용 |
| sudo 권한 | yangpyo NOPASSWD:ALL (Ansible 자동화 필수) |
| GitLab 접속 | https://192.168.0.112 (Self-signed 인증서) |
| ArgoCD 접속 | http://192.168.0.120:30499 (admin / Ansible Vault로 관리) |

---

## 7️⃣ 백업 정책

| 정책 | 내용 |
|------|------|
| 백업 대상 | etcd 스냅샷 |
| 백업 위치 | /var/backups/etcd/ (k8s-control-1) |
| 백업 방식 | 온디맨드 (Playbook 실행 시) |
| 파일명 형식 | etcd-snapshot-YYYY-MM-DD-HHmmss.db |
| 검증 | 스냅샷 파일 존재 여부 자동 확인 |
| 실패 처리 | 파일 없으면 즉시 Playbook fail |
```bash
# 백업 실행
ansible-playbook ~/ansible-k8s/playbooks/10_etcd_backup.yml
```

---

## 8️⃣ 장애 대응 정책

| 상황 | 대응 | Playbook |
|------|------|----------|
| CNI CrashLoopBackOff | 자동 복구 | 09_healthcheck.yml |
| Service CIDR 장애 | 자동 복구 | 09_healthcheck.yml |
| Worker 노드 이탈 | Playbook 실행 | 99_reset_recovery.yml |
| 전체 클러스터 장애 | Playbook 실행 | install-platform.yml |

> 자동 복구가 2회 실패할 경우 Slack 알림 확인 후 운영자가 직접 Playbook을 실행한다.

---
[◀ 이전 백업 및 복구 전략](Backup-and-Recovery) | 운영 정책 | [다음 ▶ 릴리즈 기록](Release-Log)