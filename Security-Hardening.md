# OS / 보안 정책

---

## 1️⃣ 개요

이 프로젝트의 모든 노드는 Kubernetes 실행에 최적화된 OS 환경과  
최소 권한 기반 보안 정책이 Ansible Playbook으로 자동 구성된다.  
Control Plane / Worker / Storage 노드 전체에 동일한 설정이 적용되며  
재실행 시 멱등성이 보장된다.

| 항목 | 적용 노드 |
|------|-----------|
| OS 공통 환경 | 전체 노드 |
| SSH 키 기반 인증 | 전체 노드 |
| sudoers 권한 | Worker / Storage 노드 |
| 리스닝 포트 제어 | 전체 노드 |

---

## 2️⃣ 구성 요소

| 구성 요소 | 설정 | 이유 |
|-----------|------|------|
| SELinux | Permissive | Kubernetes 컨테이너 실행 권한 허용 |
| swap | 비활성화 | kubelet이 swap 활성 시 실행 거부 |
| firewalld | 비활성화 | Calico / kube-proxy iptables 규칙과 충돌 방지 |
| br_netfilter | 로드 | Pod 간 브리지 네트워크 트래픽 제어 |
| overlay | 로드 | CRI-O 컨테이너 레이어 파일시스템 |
| ip_forward | 1 | Pod 간 패킷 라우팅 허용 |
| bridge-nf-call-iptables | 1 | 브리지 트래픽 iptables 처리 |
| hostname | inventory_hostname | 노드 식별자 일관성 확보 |
| SSH 인증 | 키 기반 | pxe-ansible 자동화 접속 |
| sudoers | NOPASSWD:ALL | Ansible become 패스워드 없이 실행 |

---

## 3️⃣ 동작 흐름
```
[01_common.yml]
   └─ common
       ├─ SELinux Permissive 설정
       ├─ swap 비활성화 (즉시 + fstab 영구)
       ├─ firewalld 비활성화
       ├─ 커널 모듈 설정 (/etc/modules-load.d/k8s.conf)
       ├─ sysctl 설정 (/etc/sysctl.d/k8s.conf)
       └─ hostname 설정 (/etc/hosts)

[SSH 키 배포 — PXE Kickstart %post]
   └─ pxe-ansible 공개키 → /root/.ssh/authorized_keys

[sudoers — PXE Kickstart %post]
   └─ yangpyo ALL=(ALL) NOPASSWD:ALL
```

---

아래는 각 구성 요소의 상세 설정이다.

<details>
<summary><strong>SELinux 설정</strong></summary>

Kubernetes 컨테이너 실행 환경에서 SELinux Enforcing은  
컨테이너 볼륨 마운트 / 네트워크 접근 등 다양한 권한 문제를 일으킨다.  
Permissive 모드로 설정해 경고만 출력하고 실행을 차단하지 않도록 했다.
```yaml
- name: Set SELinux to permissive (temporary)
  command: setenforce 0
  ignore_errors: yes

- name: Set SELinux to permissive permanently
  lineinfile:
    path: /etc/selinux/config
    regexp: '^SELINUX='
    line: 'SELINUX=permissive'
```

**실제 설정 확인**
```
# /etc/selinux/config
SELINUX=permissive
SELINUXTYPE=targeted
```
```
$ getenforce
Permissive
```

**운영 관점**  
`setenforce 0`으로 즉시 적용하고 `/etc/selinux/config`로 영구 설정해  
재부팅 후에도 Permissive 모드가 유지된다.

</details>

<br>

<details>
<summary><strong>swap 비활성화</strong></summary>

kubelet은 swap이 활성화된 노드에서 실행을 거부한다.  
즉시 비활성화와 fstab 영구 제거를 동시에 적용했다.
```yaml
- name: Disable swap immediately
  command: swapoff -a
  ignore_errors: yes

- name: Disable swap permanently in /etc/fstab
  lineinfile:
    path: /etc/fstab
    regexp: 'swap'
    state: absent
```

**실제 fstab 확인 (swap 항목 없음)**
```
/dev/mapper/rl-root   /      xfs   defaults   0 0
UUID=fac11143-...     /boot  xfs   defaults   0 0
```

**운영 관점**  
`swapon --show` 결과가 비어있어 swap이 완전히 비활성화된 상태다.  
fstab에서 swap 항목을 제거해 재부팅 후에도 swap이 활성화되지 않는다.

</details>

<br>

<details>
<summary><strong>firewalld 비활성화</strong></summary>

firewalld가 활성화된 상태에서 Calico BGP / kube-proxy iptables 규칙과 충돌해  
Pod 간 통신 장애가 발생한다. 전체 노드에서 비활성화했다.

**실제 상태 확인**
```
firewalld.service
   Loaded: loaded (/usr/lib/systemd/system/firewalld.service; disabled)
   Active: inactive (dead)
```

**운영 관점**  
firewalld 대신 Calico와 kube-proxy가 iptables 규칙을 직접 관리한다.  
disabled 설정으로 재부팅 후에도 자동 시작되지 않는다.

</details>

<br>

<details>
<summary><strong>커널 모듈 및 sysctl</strong></summary>

Kubernetes 네트워크 동작에 필요한 커널 모듈과 sysctl 파라미터를 설정한다.  
파일 기반으로 설정해 재부팅 후에도 자동 적용된다.
```yaml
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

**실제 확인**
```
# lsmod
overlay               200704  9
br_netfilter           36864  0

# sysctl
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
```

**운영 관점**  
`/etc/modules-load.d/k8s.conf`와 `/etc/sysctl.d/k8s.conf` 파일로 설정해  
재부팅 후에도 자동으로 커널 모듈이 로드되고 sysctl 파라미터가 적용된다.

</details>

<br>

<details>
<summary><strong>SSH 키 기반 인증</strong></summary>

pxe-ansible 서버에서 전체 노드로 패스워드 없이 SSH 접속이 가능하다.  
Kickstart %post 단계에서 pxe-ansible 공개키가 자동으로 배포된다.

**Worker 노드 authorized_keys**
```
ssh-rsa AAAA...yangpyo@pxe-ansible
```

**Control Plane authorized_keys**
```
ssh-rsa AAAA...yangpyo@pxe-ansible
ssh-rsa AAAA...root@pxe-ansible
```

**운영 관점**  
Ansible Playbook 실행 시 패스워드 입력 없이 자동으로 전체 노드에 접속된다.  
Control Plane은 root 접속이 필요해 root@pxe-ansible 키도 함께 등록됐다.

</details>

<br>

<details>
<summary><strong>사용자 권한 (sudoers)</strong></summary>

Ansible become 실행 시 패스워드 없이 root 권한으로 작업을 수행할 수 있도록  
sudoers에 NOPASSWD 설정이 적용됐다.
```
yangpyo ALL=(ALL) NOPASSWD:ALL
```

**운영 관점**  
Playbook 실행 중 sudo 패스워드 프롬프트가 발생하면 자동화가 중단된다.  
NOPASSWD 설정으로 Playbook이 중단 없이 전체 노드를 자동 구성한다.

</details>

<br>

<details>
<summary><strong>리스닝 포트 현황</strong></summary>

전체 노드에서 Kubernetes 동작에 필요한 포트만 열려있다.

**Control Plane (192.168.0.120)**

| 포트 | 프로세스 | 용도 |
|------|----------|------|
| 6443 | kube-apiserver | Kubernetes API |
| 2379/2380 | etcd | etcd 클라이언트 / 피어 통신 |
| 10257 | kube-controller-manager | 컨트롤러 |
| 10259 | kube-scheduler | 스케줄러 |
| 10250 | kubelet | 노드 에이전트 |
| 10249/10256 | kube-proxy | 네트워크 규칙 |
| 9100 | node-exporter | 메트릭 수집 |
| 179 | calico (bird) | BGP 피어링 |
| 22 | sshd | SSH |

**Worker 노드 (192.168.0.118 기준)**

| 포트 | 프로세스 | 용도 |
|------|----------|------|
| 10250 | kubelet | 노드 에이전트 |
| 10249/10256 | kube-proxy | 네트워크 규칙 |
| 9100 | node-exporter | 메트릭 수집 |
| 179 | calico (bird) | BGP 피어링 |
| 22 | sshd | SSH |

**운영 관점**  
firewalld를 비활성화하고 Calico / kube-proxy가 iptables를 직접 관리한다.  
불필요한 서비스가 없어 공격 표면이 최소화된 상태다.

</details>

---

## 4️⃣ 운영 활용

- Playbook 재실행 시 멱등성으로 이미 적용된 설정은 변경 없이 통과
- 신규 노드 투입 시 common role 자동 실행으로 동일한 OS 환경 구성
- 재부팅 후에도 modules-load.d / sysctl.d / fstab / selinux config로 설정 영구 유지
- SSH 키 기반 인증으로 Playbook 실행 중 패스워드 입력 불필요

---

## 5️⃣ 해결한 문제

| 문제 | 기존 방식 | 도입 후 |
|------|-----------|---------|
| 노드별 OS 설정 불일치 | 수동 설정으로 노드마다 다른 환경 | Playbook으로 전체 노드 동일 설정 |
| swap 활성화로 kubelet 실행 거부 | 수동 swapoff | Playbook 자동 비활성화 + fstab 영구 제거 |
| firewalld / Calico 충돌 | 수동 비활성화 | Playbook 자동 비활성화 |
| 재부팅 후 설정 초기화 | 임시 설정만 적용 | 설정 파일 기반 영구 적용 |
| Ansible sudo 패스워드 프롬프트 | 수동 입력 필요 | NOPASSWD sudoers로 자동화 |

---
[◀ 이전 GitLab 형상 관리](GitLab-Configuration) | OS / 보안 정책 | [다음 ▶ 트러블슈팅 기록](Troubleshooting-Log)