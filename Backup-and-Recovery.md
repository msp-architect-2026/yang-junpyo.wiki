# 백업 및 복구 전략

---

## 1️⃣ 개요

이 프로젝트의 백업 전략은 etcd 스냅샷 기반으로 구성된다.  
etcd는 클러스터의 모든 상태(Pod / Service / ConfigMap / Secret 등)를 저장하는  
핵심 저장소로, etcd 데이터가 손실되면 클러스터 전체를 처음부터 재구성해야 한다.

Ansible Playbook으로 etcd 스냅샷을 온디맨드로 생성하고  
복구가 필요할 경우 `99_reset_recovery.yml` 또는 `install-platform.yml`로 자동 복구한다.

| 항목 | 내용 |
|------|------|
| 백업 대상 | etcd 스냅샷 |
| 백업 위치 | /var/lib/etcd/ (k8s-control-1) |
| 백업 방식 | 온디맨드 (Playbook 실행 시) |
| 복구 방식 | Worker 이탈 → 99_reset_recovery.yml / 전체 재구성 → install-platform.yml |

---

## 2️⃣ 백업 현황

실제 생성된 etcd 스냅샷 파일 목록이다.
```
/var/lib/etcd/
├── etcd-snapshot-2026-02-28-174059.db
├── etcd-snapshot-2026-03-05-123349.db
├── etcd-snapshot-2026-03-06-125113.db
├── etcd-snapshot-2026-03-08-223520.db
├── etcd-snapshot-2026-03-08-230604.db
├── etcd-snapshot-2026-03-09-150322.db
├── etcd-snapshot-20260228-174629.db
├── etcd-snapshot-20260308-032445.db
├── test-snapshot.db
└── member/
```

---

## 3️⃣ 동작 흐름
```
[10_etcd_backup.yml]
   └─ etcd-backup
         │
         ├─ /var/lib/etcd 디렉토리 확인
         ├─ 타임스탬프 기반 스냅샷 파일명 생성
         │   etcd-snapshot-YYYY-MM-DD-HHmmss.db
         ├─ etcd static Pod 내부에서 etcdctl 실행
         │   → /var/lib/etcd/{snapshot_name} 저장
         ├─ 스냅샷 파일 존재 여부 검증
         └─ 파일 없으면 즉시 playbook fail ❌
```

---

아래는 각 구성 요소의 상세 설정이다.

<details>
<summary><strong>etcd 자동 백업</strong></summary>

etcd static Pod 내부에서 etcdctl을 직접 실행해 스냅샷을 생성한다.  
타임스탬프 기반 파일명으로 생성되어 백업 시점을 즉시 확인할 수 있다.
```yaml
- name: Generate timestamp for snapshot
  set_fact:
    snapshot_name: "etcd-snapshot-{{ ansible_date_time.date }}-{{ ansible_date_time.time | replace(':','') }}.db"

- name: Run etcd snapshot inside static pod
  shell: |
    kubectl -n kube-system exec etcd-{{ inventory_hostname }} -- \
    sh -c "ETCDCTL_API=3 etcdctl \
    --cacert=/etc/kubernetes/pki/etcd/ca.crt \
    --cert=/etc/kubernetes/pki/etcd/server.crt \
    --key=/etc/kubernetes/pki/etcd/server.key \
    --endpoints=https://127.0.0.1:2379 \
    snapshot save /var/lib/etcd/{{ snapshot_name }}"

- name: Verify snapshot file exists
  stat:
    path: "/var/lib/etcd/{{ snapshot_name }}"
  register: snapshot_stat

- name: Fail if snapshot was not created
  fail:
    msg: "etcd snapshot backup failed"
  when: not snapshot_stat.stat.exists
```

**운영 관점**  
etcd static Pod 내부에서 etcdctl을 직접 실행하기 때문에  
별도의 etcdctl 설치 없이 항상 etcd와 동일한 버전의 etcdctl을 사용한다.  
스냅샷 파일이 존재하지 않으면 즉시 Playbook이 실패 처리되어 백업 누락을 방지한다.

**실행 명령**
```bash
ansible-playbook ~/ansible-k8s/playbooks/10_etcd_backup.yml
```

</details>

<br>

<details>
<summary><strong>Worker 노드 복구</strong></summary>

Worker 노드가 이탈하거나 NotReady 상태가 지속될 경우  
`99_reset_recovery.yml`로 노드를 완전 초기화하고 자동 재조인한다.
```
Node 객체 삭제 (Control Plane)
   │
   ▼
kubelet 정지 → kubeadm reset -f
   │
   ▼
CNI config / kubelet 데이터 / iptables 정리
   │
   ▼
CRI-O / kubelet 재시작
   │
   ▼
kubeadm join (운영 고정 토큰)
   │
   ▼
Node Ready 대기 (20회 × 10초)
   │
   ▼
Service CIDR Healthcheck
   │
   ▼
✅ 복구 완료
```

**실행 명령**
```bash
# 전체 Worker 노드 복구
ansible-playbook ~/ansible-k8s/playbooks/99_reset_recovery.yml

# 특정 노드만 복구
ansible-playbook ~/ansible-k8s/playbooks/99_reset_recovery.yml --limit k8s-worker-1
```

**운영 관점**  
NFS 서버가 클러스터 외부에 있어 Worker 노드를 완전히 초기화해도  
PVC 데이터는 영향받지 않는다.

</details>

<br>

<details>
<summary><strong>전체 클러스터 재구성</strong></summary>

클러스터 전체가 복구 불가능한 상태이거나  
처음부터 다시 구성해야 할 경우 단일 Playbook으로 전체 재구성한다.
```
ansible-playbook ~/ansible-k8s/install-platform.yml
   │
   ├─ 01 ~ 02: 공통 환경 구성
   ├─ 03: Control Plane 초기화
   ├─ 04: Worker 노드 조인
   ├─ 05 ~ 07: NFS 스토리지 구성
   ├─ 08: GitLab 서버 구성
   ├─ 09: Healthcheck
   ├─ 10: etcd 백업
   ├─ 11: 모니터링 스택 배포
   ├─ 12 ~ 13: ArgoCD + Ingress 배포
   ├─ 14 ~ 16: GitLab HTTPS + Runner 구성
   └─ 완료 ✅
```

**실행 명령**
```bash
ansible-playbook ~/ansible-k8s/install-platform.yml
```

**운영 관점**  
멱등성이 보장되어 이미 구성된 단계는 skip되고  
실패하거나 누락된 단계만 자동으로 재실행된다.  
NFS 서버가 클러스터 외부에 있어 전체 재구성 시에도 기존 PVC 데이터가 보존된다.

</details>

---

## 4️⃣ 운영 활용

- 클러스터 변경 전 `10_etcd_backup.yml` 실행으로 스냅샷 생성
- Worker 노드 이탈 시 `99_reset_recovery.yml` 실행으로 자동 재조인
- 전체 클러스터 장애 시 `install-platform.yml` 실행으로 자동 재구성
- 타임스탬프 기반 파일명으로 백업 시점 즉시 확인 가능

---

## 5️⃣ 해결한 문제

| 문제 | 기존 방식 | 도입 후 |
|------|-----------|---------|
| etcd 백업 누락 | 수동 백업 또는 미실행 | Playbook 실행 시 자동 스냅샷 생성 |
| 백업 검증 없음 | 백업 성공 여부 확인 불가 | 파일 존재 여부 자동 검증 + 실패 시 즉시 알림 |
| Worker 노드 복구 시간 | 수동 reset → 수동 join | Playbook 한 번으로 자동 복구 |
| 전체 재구성 시간 | 수작업 12단계 반복 | Playbook 한 번으로 자동 완료 |

---
[◀ 이전 장애 대응 절차서](Incident-Response) | 백업 및 복구 전략 | [다음 ▶ 운영 정책](Operational-Policy)