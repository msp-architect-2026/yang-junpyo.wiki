# 🧠 설계 기획 및 아키텍처 의사결정

본 문서는 구현 방법이 아닌,  
**왜 이 구조로 설계했는가**에 대한 설계 관점의 의사결정 기록이다.

---

## ▍설계의 출발점

> "명령어 하나로 전체 인프라가 올라와야 한다"

이 한 문장이 모든 설계 결정의 기준이 됐다.  
단순한 자동화 스크립트가 아니라, **언제 실행해도 동일한 결과를 보장하는 구조**가 필요했다.

이를 위해 설계 전 세 가지 원칙을 먼저 정의했다.

| 원칙 | 의미 | 설계 반영 |
|------|------|-----------|
| **재현성** | 언제, 누가 실행해도 동일한 결과 | Ansible 멱등성 기반 설계 |
| **완결성** | OS 설치부터 운영까지 모든 단계 포함 | PXE → Ansible → K8s → Monitoring |
| **자동 회복** | 장애 발생 시 사람 개입 없이 복구 | Self-Healing Playbook |

---

## 1️⃣ 자동화 범위 의사결정

가장 먼저 결정해야 했던 것은 **"어디서부터 자동화할 것인가"** 였다.

| 범위 | 선택지 | 결정 | 이유 |
|------|--------|------|------|
| 시작점 | VM 생성 이후부터 | **VM 전원 인가부터** | OS 설치 단계까지 자동화해야 완전한 재현성 확보 가능 |
| 종료점 | 클러스터 구성까지 | **모니터링 + 복구까지** | 운영 관점 없이는 반쪽짜리 플랫폼 |
| 복구 전략 | 수동 복구 문서 | **Ansible 자동 복구** | 문서는 사람이 읽어야 하지만, 코드는 스스로 실행됨 |

**결론:** PXE 부팅 → OS 설치 → 클러스터 구성 → CI/CD → 모니터링 → 자동 복구까지  
전 단계를 자동화 범위에 포함했다.

---

## 2️⃣ 아키텍처 계층 분리 의사결정

단일 스크립트로 전체를 처리하는 방식 대신 **계층 분리 전략**을 선택했다.
```
Provisioning Layer   → PXE + Kickstart       (OS 설치)
Configuration Layer  → Ansible Roles          (환경 구성)
Cluster Layer        → kubeadm               (K8s 구성)
Operation Layer      → GitLab / Monitoring   (운영)
```

<details>
<summary><strong>왜 단일 스크립트가 아닌가?</strong></summary>

단일 Shell Script로 전체를 처리하면:
- 중간 실패 시 어느 단계가 문제인지 파악 어려움
- 재실행 시 이미 완료된 단계도 다시 실행됨 (멱등성 없음)
- 노드 확장 시 전체 스크립트 수정 필요
- 역할 분리가 안 되어 유지보수 어려움

**Ansible Role 기반 계층 분리로 해결:**
- 단계별 독립 실행 가능
- 멱등성 기본 보장
- Inventory만 수정하면 노드 확장 자동 반영
- 기능 단위 모듈화로 재사용 가능

</details>

---

## 3️⃣ 핵심 아키텍처 의사결정 (ADR)

<details>
<summary><strong>ADR-01. 단일 진입점 설계 — install-platform.yml</strong></summary>

**결정:** 17개 Playbook을 하나의 진입점(install-platform.yml)에서 순차 실행

**배경:**  
Playbook이 여러 개로 분리되면 실행 순서 실수 가능성이 생긴다.  
Control Plane이 구성되기 전에 Worker Join을 시도하거나,  
CNI가 없는 상태에서 모니터링을 설치하는 등의 문제가 발생할 수 있다.

**결정 이유:**  
- 실행 순서를 코드로 강제
- 의존성 오류 사전 차단
- 운영자가 순서를 외울 필요 없음
```yaml
# install-platform.yml
01_prepare → 02_worker_prepare → 03_control_plane → 04_worker_join
→ 05_storage → 06_nfs_client → 07_storage_dynamic
→ 08_gitlab → 09_healthcheck → 10_etcd_backup
→ 11_monitoring → 12_argocd → 13_ingress → 14~15_gitlab_https → 16_runner
```

</details>

<details>
<summary><strong>ADR-02. Worker Join 멱등성 설계</strong></summary>

**결정:** Worker 노드가 이미 Ready 상태면 Join 단계 skip

**배경:**  
Playbook을 재실행할 때 이미 클러스터에 조인된 노드에 kubeadm join을 다시 실행하면 오류가 발생한다.

**결정 이유:**  
- 재실행 안전성 확보
- 부분 실패 후 전체 재실행 가능
- 신규 노드만 선택적으로 조인
```yaml
- name: Check node Ready status (from control-plane)
  shell: kubectl get node {{ inventory_hostname }} -o jsonpath='{.status.conditions[?(@.type=="Ready")].status}' 2>/dev/null || echo "NotJoined"
  delegate_to: k8s-control-1
  register: node_ready_status
  changed_when: false

# 이미 Ready면 skip
- name: Skip join if node already Ready
  meta: end_host
  when: node_ready_status.stdout == "True"

# Ready 아니면 reset → CNI 정리 → CRI-O/kubelet 재시작 → join
- name: Generate join command on control-plane
  command: kubeadm token create --print-join-command
  delegate_to: k8s-control-1
  run_once: true
  register: join_cmd

- name: Join cluster (with CRI-O socket enforced)
  command: "{{ join_cmd.stdout }} --cri-socket=unix:///var/run/crio/crio.sock"
  become: yes

# Node Ready 대기
- name: Wait until node becomes Ready
  shell: kubectl get node {{ inventory_hostname }} -o jsonpath='{.status.conditions[?(@.type=="Ready")].status}'
  delegate_to: k8s-control-1
  register: ready_check
  retries: 20
  delay: 10
  until: ready_check.stdout == "True"
```

</details>

<details>
<summary><strong>ADR-03. Multi-NIC 환경 node-ip 고정 설계</strong></summary>

**결정:** kubelet node-ip를 `/etc/systemd/system/kubelet.service.d/20-node-ip.conf`로 명시적 고정

**배경:**  
VMware 환경에서 VM에 NIC가 2개 이상 존재할 경우  
kubelet이 잘못된 NIC의 IP를 node-ip로 등록하는 문제가 발생했다.  
이로 인해 노드 간 통신 불가, 클러스터 조인 실패가 반복됐다.

**결정 이유:**  
- 환경에 따라 NIC 순서가 달라질 수 있음
- 코드로 IP를 강제 지정해야 재현성 보장
- Control Plane과 Worker의 IP 기준을 분리
```
Control Plane → ansible_host 기준 IP 고정
Worker Node   → ansible_default_ipv4.address 기준 IP 고정
```

</details>

<details>
<summary><strong>ADR-04. Self-Healing 설계 — 복구를 코드로 정의</strong></summary>

**결정:** 장애 감지 및 복구 로직을 Ansible Playbook으로 구현

**배경:**  
장애 복구 문서를 만들어도 사람이 읽고 실행해야 한다.  
실제 장애 상황에서 문서를 찾아보고 명령어를 입력하는 시간이 서비스 중단 시간이 된다.

**결정 이유:**  
- 복구 절차를 코드로 정의 → 자동 실행
- 재발 시 동일한 복구 과정 보장
- 사람의 판단 없이도 정상화 가능

**구현된 Self-Healing 시나리오:**
- CNI CrashLoop → Pod 자동 삭제 → DaemonSet rollout 대기
- Service CIDR 장애 → kube-proxy 자동 재시작
- Worker 노드 이탈 → kubeadm reset → 재조인 → Ready 대기

</details>

<details>
<summary><strong>ADR-05. GitLab Self-hosted 선택</strong></summary>

**결정:** GitHub SaaS 대신 GitLab CE Self-hosted 구성

**배경:**  
온프레미스 환경에서 외부 SaaS에 인프라 코드를 올리는 것은  
실제 기업 환경과 괴리가 있다.

**결정 이유:**  
- 인프라 코드의 완전한 내부 관리
- CI/CD + Container Registry 단일 플랫폼 운영
- 외부 인터넷 없이 완결된 파이프라인 구성 가능
- 실제 기업 온프레미스 환경과 동일한 구조

</details>

<details>
<summary><strong>ADR-06. NFS를 클러스터 외부 독립 VM으로 분리</strong></summary>

**결정:** NFS Storage 노드를 Kubernetes 클러스터 외부 독립 VM으로 운영

**배경:**  
스토리지를 클러스터 내부에 구성하면 클러스터 장애 시 스토리지도 함께 영향을 받는다.

**결정 이유:**  
- 클러스터 장애와 스토리지 장애의 독립성 확보
- 클러스터 재구성 시 데이터 보존
- 구성 복잡도 최소화

</details>

---

## 4️⃣ 설계 제약 조건

| 제약 | 내용 | 설계 대응 |
|------|------|-----------|
| 단일 Control Plane | HA 구성 불가 | etcd 자동 백업으로 보완 |
| 클라우드 LB 없음 | LoadBalancer 타입 Service 불가 | Ingress NodePort 방식으로 대체 |
| 공인 인증서 없음 | GitLab HTTPS 구성 제한 | Self-signed CA + 전체 노드 배포 자동화 |
| 온프레미스 전용 | 외부 DNS 없음 | /etc/hosts 전체 노드 동기화 |

---

## 5️⃣ 설계 철학 요약

> **"사람이 개입할수록 결과가 불확실해진다.  
> 이 플랫폼은 사람의 개입을 최소화하는 것을 설계 목표로 한다."**

- OS 레벨부터 자동화 — 설치 단계 수작업 제거
- 멱등성 기반 설계 — 몇 번 실행해도 동일한 결과
- 계층 분리 — 책임 범위 명확화, 확장 시 영향 최소화
- 복구를 코드로 — 장애 대응도 자동화 범위에 포함
- 관측 가능성 — 시스템 상태 + 변경 이력 동시 추적

---

> 기술 스택 선정 근거 → [Tech-Stack-Decision](Tech-Stack-Decision)  
> 시스템 전체 흐름 → [System-Flow](System-Flow)