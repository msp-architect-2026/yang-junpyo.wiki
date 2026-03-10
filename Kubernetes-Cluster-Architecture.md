# Kubernetes 클러스터

---

## 1️⃣ 개요

이 프로젝트의 Kubernetes 클러스터는 kubeadm 기반으로 자동 구성된다.  
Control Plane 1대 + Worker 4대로 구성되며  
모든 구성 단계가 Ansible Playbook으로 자동화되어 있다.

| 항목 | 값 |
|------|-----|
| Kubernetes 버전 | v1.30.14 |
| Container Runtime | CRI-O v1.30.10 |
| CNI | Calico v3.27.5 |
| OS | Rocky Linux 9.3 |
| Pod CIDR | 10.244.0.0/16 |
| Service CIDR | 10.96.0.0/12 |

> Control Plane과 Worker 노드 모두 동일한 버전으로 통일해  
> 버전 불일치로 인한 노드 NotReady 문제를 사전에 차단했다.

---

## 2️⃣ 아키텍처

<p align="center"><img width="700" src="https://github.com/user-attachments/assets/be7f90d0-457d-46bc-9411-8f2132f4e1fb" /></p>

---

## 3️⃣ 구성 요소

| 구성 요소 | 역할 | 노드 |
|-----------|------|------|
| kube-apiserver | 클러스터 API 서버 | Control Plane |
| etcd | 클러스터 상태 저장소 | Control Plane |
| kube-scheduler | Pod 스케줄링 | Control Plane |
| kube-controller-manager | 클러스터 상태 관리 | Control Plane |
| kubelet | 노드 에이전트 | 전체 노드 |
| kube-proxy | 네트워크 규칙 관리 | 전체 노드 |
| CRI-O | 컨테이너 런타임 | 전체 노드 |
| Calico | CNI / Pod 네트워크 | 전체 노드 |
| CoreDNS | 클러스터 DNS | Control Plane |
| metrics-server | 리소스 메트릭 수집 | Control Plane |

---

## 4️⃣ 동작 흐름
```
[03_control_plane.yml]
   │
   ├─ common        → SELinux / swap / kernel / hosts 설정
   ├─ container-runtime → CRI-O v1.30 설치
   ├─ kubernetes-install → kubeadm / kubelet / kubectl v1.30 설치
   ├─ control-plane-init → kubeadm init / admin.conf 배포
   ├─ kubelet-config → node-ip 고정 (Multi-NIC 대응)
   └─ cni-calico    → Calico v3.27.5 적용

[04_worker_join.yml]
   │
   ├─ worker-join   → Ready 확인 → skip or reset → join → Ready 대기
   └─ service-cidr-healthcheck → 10.96.0.1:443/readyz 검증

[10_etcd_backup.yml]
   └─ etcd-backup   → etcd 스냅샷 자동 생성 및 검증
```

---

아래는 각 구성 요소의 상세 설정이다.

<details>
<summary><strong>공통 환경 구성 (common)</strong></summary>

Kubernetes 실행을 위한 노드 공통 환경을 자동으로 구성한다.  
Control Plane과 Worker 노드 모두에 동일하게 적용된다.

| 항목 | 설정 | 이유 |
|------|------|------|
| SELinux | Permissive | Kubernetes 컨테이너 실행 권한 허용 |
| swap | 비활성화 | kubelet이 swap 활성 시 실행 거부 |
| br_netfilter | 로드 | Pod 간 브리지 네트워크 트래픽 제어 |
| overlay | 로드 | CRI-O 컨테이너 레이어 파일시스템 |
| ip_forward | 1 | Pod 간 패킷 라우팅 허용 |
| bridge-nf-call-iptables | 1 | 브리지 트래픽 iptables 처리 |
| hostname | inventory_hostname | 노드 식별자 일관성 확보 |
```yaml
- name: Disable swap permanently in /etc/fstab
  lineinfile:
    path: /etc/fstab
    regexp: 'swap'
    state: absent

- name: Load kernel modules config
  copy:
    dest: /etc/modules-load.d/k8s.conf
    content: |
      br_netfilter
      overlay

- name: Set sysctl params for Kubernetes networking
  copy:
    dest: /etc/sysctl.d/k8s.conf
    content: |
      net.bridge.bridge-nf-call-iptables = 1
      net.bridge.bridge-nf-call-ip6tables = 1
      net.ipv4.ip_forward = 1
```

**운영 관점**  
Playbook 재실행 시 이미 적용된 설정은 멱등성으로 인해 변경 없이 통과된다.  
재부팅 후에도 fstab / modules-load.d / sysctl.d 파일로 설정이 영구 유지된다.

</details>

<br>

<details>
<summary><strong>CRI-O 컨테이너 런타임</strong></summary>

Kubernetes v1.30과 동일한 버전의 CRI-O v1.30을 설치한다.  
Docker 대신 CRI-O를 선택한 이유는 Kubernetes 전용 경량 런타임으로  
불필요한 데몬 없이 CRI 표준만 구현해 리소스 효율이 높기 때문이다.
```yaml
- name: Add CRI-O repo
  copy:
    dest: /etc/yum.repos.d/crio.repo
    content: |
      [cri-o]
      name=CRI-O
      baseurl=https://pkgs.k8s.io/addons:/cri-o:/stable:/v1.30/rpm/
      enabled=1
      gpgcheck=1
      gpgkey=https://pkgs.k8s.io/addons:/cri-o:/stable:/v1.30/rpm/repodata/repomd.xml.key

- name: Install CRI-O
  dnf:
    name: cri-o
    state: present

- name: Enable and start CRI-O
  systemd:
    name: crio
    enabled: yes
    state: started
```

**운영 관점**  
Kubernetes와 CRI-O 버전을 v1.30으로 통일했다.  
버전 불일치는 kubelet 시작 실패로 이어지기 때문에  
저장소 URL에 버전을 명시해 항상 동일한 버전이 설치되도록 강제했다.

</details>

<br>

<details>
<summary><strong>kubeadm / kubelet / kubectl 설치</strong></summary>

Kubernetes 구성에 필요한 세 가지 바이너리를 v1.30 저장소에서 설치한다.
```yaml
- name: Create Kubernetes repo file
  copy:
    dest: /etc/yum.repos.d/kubernetes.repo
    content: |
      [kubernetes]
      name=Kubernetes
      baseurl=https://pkgs.k8s.io/core:/stable:/v1.30/rpm/
      enabled=1
      gpgcheck=1
      repo_gpgcheck=1
      gpgkey=https://pkgs.k8s.io/core:/stable:/v1.30/rpm/repodata/repomd.xml.key

- name: Install kubelet, kubeadm, kubectl
  dnf:
    name:
      - kubelet
      - kubeadm
      - kubectl
    state: present

- name: Enable kubelet
  systemd:
    name: kubelet
    enabled: yes
```

| 바이너리 | 역할 |
|----------|------|
| kubeadm | 클러스터 초기화 및 노드 조인 |
| kubelet | 노드 에이전트 (Pod 실행 관리) |
| kubectl | 클러스터 제어 CLI |

**운영 관점**  
저장소 URL에 `v1.30`을 명시해 언제 실행해도 동일한 버전이 설치된다.  
버전을 변경해야 할 경우 저장소 URL만 수정하면 전체 노드에 일괄 적용된다.

</details>

<br>

<details>
<summary><strong>Control Plane 초기화</strong></summary>

kubeadm init으로 Control Plane을 초기화하고  
kubectl 사용을 위한 admin.conf를 자동으로 배포한다.
```yaml
- name: Initialize Kubernetes cluster
  command: kubeadm init 
    --apiserver-advertise-address=192.168.0.120 
    --pod-network-cidr=10.244.0.0/16
  args:
    creates: /etc/kubernetes/admin.conf

- name: Create .kube directory
  file:
    path: /root/.kube
    state: directory
    mode: '0755'

- name: Copy admin.conf
  copy:
    src: /etc/kubernetes/admin.conf
    dest: /root/.kube/config
    remote_src: yes
```

| 항목 | 값 | 이유 |
|------|-----|------|
| apiserver-advertise-address | 192.168.0.120 | Control Plane 고정 IP 명시 |
| pod-network-cidr | 10.244.0.0/16 | 물리 네트워크(192.168.x.x)와 충돌 방지 |
| creates | /etc/kubernetes/admin.conf | 이미 초기화된 경우 재실행 방지 (멱등성) |

**운영 관점**  
`creates` 옵션으로 admin.conf가 이미 존재하면 kubeadm init을 skip한다.  
Playbook 재실행 시 Control Plane을 중복 초기화하는 문제를 방지한다.

</details>

<br>

<details>
<summary><strong>kubelet node-ip 고정 (Multi-NIC)</strong></summary>

VMware 환경에서 VM에 NIC가 2개 이상 존재할 경우  
kubelet이 잘못된 NIC의 IP를 node-ip로 등록하는 문제가 발생한다.

**실제 환경**

| 노드 | ens160 (Ansible 접속) | ens192 (클러스터 통신) |
|------|----------------------|----------------------|
| k8s-worker-1 | 192.168.0.118 | 192.168.2.130 |
| k8s-worker-2 | 192.168.0.181 | 192.168.2.131 |
| k8s-worker-3 | 192.168.0.166 | 192.168.2.134 |
| k8s-worker-4 | 192.168.0.156 | 192.168.2.140 |

Worker 노드의 기본 라우트 NIC가 ens192이므로  
`ansible_default_ipv4.address`가 192.168.2.x로 잡혀 클러스터 통신 IP로 등록된다.
```yaml
- name: Set node IP fact (Control Plane uses ansible_host, Workers use default route)
  set_fact:
    kubelet_node_ip: >-
      {{ ansible_host if 'k8s_control' in group_names else ansible_default_ipv4.address }}

- name: Set node IP for kubelet (multi NIC support)
  copy:
    dest: /etc/systemd/system/kubelet.service.d/20-node-ip.conf
    content: |
      [Service]
      Environment="KUBELET_EXTRA_ARGS=--node-ip={{ kubelet_node_ip }}"
  notify: Restart kubelet
```

| 노드 | node-ip 기준 |
|------|-------------|
| Control Plane | ansible_host (192.168.0.120) |
| Worker | ansible_default_ipv4.address (192.168.2.x) |

**운영 관점**  
node-ip를 코드로 강제 지정해 NIC 순서나 환경에 관계없이  
항상 의도한 IP로 노드가 등록된다.

</details>

<br>

<details>
<summary><strong>Calico CNI 구성</strong></summary>

Pod 간 네트워크 통신을 담당하는 CNI(Container Network Interface)로 Calico v3.27.5를 사용한다.  
Flannel 대비 네트워크 정책(NetworkPolicy) 지원이 강점이다.
```yaml
- name: Apply Calico CNI
  command: kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.5/manifests/calico.yaml
  environment:
    KUBECONFIG: /root/.kube/config
```

**Calico 구성 Pod**

| Pod | 역할 |
|-----|------|
| calico-node (DaemonSet) | 각 노드의 네트워크 규칙 관리 |
| calico-kube-controllers | NetworkPolicy 등 정책 관리 |

**운영 관점**  
Calico 버전을 v3.27.5로 고정해 언제 실행해도 동일한 버전이 적용된다.  
calico-node CrashLoopBackOff 발생 시 `09_healthcheck.yml`이 자동으로 복구한다.

</details>

<br>

<details>
<summary><strong>Worker 노드 조인</strong></summary>

Worker 노드를 클러스터에 조인하는 단계로 멱등성이 핵심 설계 원칙이다.  
이미 Ready 상태인 노드는 skip되고 새 노드만 조인된다.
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

# Ready 아니면 reset → CNI 정리 → CRI-O/kubelet 재시작
- name: Reset kubeadm (only if not Ready)
  command: kubeadm reset -f
  become: yes

- name: Generate join command on control-plane
  command: kubeadm token create --print-join-command
  delegate_to: k8s-control-1
  run_once: true
  register: join_cmd

# CRI-O 소켓 명시적 지정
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

**운영 관점**  
`--cri-socket` 옵션을 명시적으로 지정해 CRI-O 소켓을 강제한다.  
미지정 시 kubelet이 잘못된 런타임 소켓을 참조해 조인 실패가 발생한다.

</details>

<br>

<details>
<summary><strong>Service CIDR Healthcheck</strong></summary>

Worker 조인 직후 Service CIDR(10.96.0.0/12) 접근 가능 여부를 자동으로 검증한다.  
실패 시 kube-proxy를 자동 재시작하고 재검증한다.
```
테스트 Pod 생성 (curlimages/curl:8.5.0)
   │
   ▼
curl -k -m 3 https://10.96.0.1:443/readyz
   │
   ├─ 성공 ✅ → Pod 정리 후 통과
   │
   └─ 실패
         │
         ▼
      kube-proxy rollout restart
         │
         ▼
      10초 대기 후 재검증
         │
         ├─ 성공 ✅
         └─ 2회 실패 → playbook fail (운영자 확인 필요)
```

**운영 관점**  
Worker 조인 후 Service 통신 불가 상태를 자동으로 감지하고 복구한다.  
사람이 직접 확인하기 전에 kube-proxy 재시작으로 대부분의 문제가 자동 해결된다.

</details>

<br>

<details>
<summary><strong>etcd 자동 백업</strong></summary>

etcd는 클러스터의 모든 상태(Pod / Service / ConfigMap 등)를 저장하는 핵심 저장소다.  
etcd 데이터가 손실되면 클러스터 전체를 처음부터 재구성해야 한다.  
이 프로젝트에서는 Ansible Playbook으로 etcd 스냅샷을 자동 생성하고 검증한다.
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

- name: Fail if snapshot was not created
  fail:
    msg: "etcd snapshot backup failed"
  when: not snapshot_stat.stat.exists
```

| 항목 | 내용 |
|------|------|
| 백업 위치 | /var/lib/etcd/ |
| 파일명 형식 | etcd-snapshot-YYYY-MM-DD-HHmmss.db |
| 검증 | 스냅샷 파일 존재 여부 확인 후 실패 시 playbook fail |
| 실행 방식 | etcd static Pod 내부에서 etcdctl 직접 실행 |

**운영 관점**  
단일 Control Plane 구조에서 etcd 백업은 클러스터 복구의 유일한 수단이다.  
Playbook 실행 시 자동으로 타임스탬프 기반 스냅샷이 생성되며  
파일이 존재하지 않으면 즉시 실패 처리해 백업 누락을 방지한다.

</details>

---

## 5️⃣ 운영 활용

- Control Plane 재구성 시 Playbook 재실행으로 동일한 클러스터 자동 복원
- 신규 Worker 투입 시 inventory 추가 → Playbook 재실행 → 자동 조인
- etcd 백업 필요 시 `10_etcd_backup.yml` 단독 실행
- CNI 장애 시 `09_healthcheck.yml` 실행으로 자동 복구
- 노드 이탈 시 `99_reset_recovery.yml` 실행으로 자동 재조인

---

## 6️⃣ 해결한 문제

| 문제 | 기존 방식 | 도입 후 |
|------|-----------|---------|
| 버전 불일치 | Kubernetes / CRI-O 버전 수동 관리 | 저장소 URL 버전 고정으로 항상 동일 |
| Multi-NIC node-ip 오등록 | 잘못된 IP로 노드 등록 → 통신 불가 | kubelet-config로 node-ip 코드 고정 |
| Worker Join 재실행 오류 | 이미 조인된 노드 재실행 시 실패 | Ready 상태 확인 후 자동 skip |
| Service CIDR 장애 | 수동 확인 후 kube-proxy 재시작 | 자동 감지 및 자동 복구 |
| etcd 백업 누락 | 수동 백업 또는 미실행 | Playbook 실행 시 자동 스냅샷 생성 |
| CNI 장애 | CrashLoop 수동 확인 후 재시작 | 자동 감지 및 DaemonSet 자동 복구 |

---
# Kubernetes 클러스터 페이지 맨 아래 추가
> 📹 실제 동작 증빙 → [Verification - Ansible 기반 Kubernetes 클러스터 자동화](Verification#2️⃣-ansible-기반-kubernetes-클러스터-자동화) · [Self-Healing 장애 복구](Verification#8️⃣-self-healing-장애-복구)