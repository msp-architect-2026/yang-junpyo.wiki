# 한계점 및 개선 계획

---

## 1️⃣ 개요

이 페이지는 현재 플랫폼 구조에서 확인된 한계점과  
향후 개선 방향을 정리한다.  
현재 동작하는 것과 운영 가능한 수준은 다르다.  
이 문서는 그 차이를 인식하고 다음 단계를 설계하기 위한 기록이다.

---

## 2️⃣ PXE + Ansible 역할 분리

**현재 한계**

현재 pxe-ansible(192.168.0.101) 단일 서버에서  
PXE(DHCP / TFTP / FTP)와 Ansible 자동화가 함께 운영되고 있다.  
이 서버에 장애가 발생하면 신규 노드 프로비저닝과 클러스터 자동화가 동시에 불가능해진다.
```
현재 구조
pxe-ansible (192.168.0.101)
   ├─ DHCP / TFTP / FTP  ← PXE 프로비저닝
   └─ Ansible            ← 클러스터 자동화
```

**개선 방향**

PXE 서버와 Ansible 서버를 역할별로 분리해  
장애 영향 범위를 최소화한다.
```
개선 구조
pxe-server (192.168.0.101)
   └─ DHCP / TFTP / FTP  ← PXE 프로비저닝 전담

ansible-server (192.168.0.102)
   └─ Ansible            ← 클러스터 자동화 전담
```

역할이 분리되면 PXE 서버 장애 시에도 Ansible 자동화는 정상 동작하고  
Ansible 서버 장애 시에도 신규 노드 OS 설치는 가능해진다.

---

## 3️⃣ VM 부팅 시간 단축

**현재 한계**

현재 PXE + Kickstart 방식으로 OS 설치 시  
VM 전원 ON부터 SSH 접속 가능 상태까지 5~7분이 소요된다.  
노드 수가 많아질수록 전체 프로비저닝 대기 시간이 길어진다.

**개선 방향**

**1. VM 템플릿 + 클론 방식 도입**  
Rocky Linux가 설치된 VM을 템플릿으로 만들고  
신규 노드 투입 시 클론으로 즉시 생성한다.  
OS 설치 과정 자체를 제거해 부팅 후 바로 Ansible 단계로 진입 가능하다.

**2. Kickstart 최적화**  
현재 Kickstart에서 설치되는 패키지를 최소화하고  
%post 단계의 불필요한 작업을 제거해 설치 시간을 단축한다.

**3. Ansible 병렬 실행 최적화**  
`ansible.cfg`의 `forks` 값을 높여  
다수 노드 동시 구성 시 병렬 실행 성능을 향상한다.
```ini
# ansible.cfg
[defaults]
forks = 20
```

---

## 4️⃣ PXE / Ansible 서버 고가용성

**현재 한계**

PXE 서버와 Ansible 서버가 단일 구성으로 운영되어  
서버 장애 시 전체 자동화 파이프라인이 중단된다.

**개선 방향**

**1. DHCP 이중화**  
DHCP failover 구성으로 Primary / Secondary 서버를 운영한다.  
Primary 장애 시 Secondary가 자동으로 IP 할당을 이어받는다.
```
Primary DHCP (192.168.0.101)
   └─ failover peer → Secondary DHCP (192.168.0.102)
```

**2. Ansible AWX / Semaphore 도입**  
Ansible을 CLI 기반으로 실행하는 현재 구조 대신  
AWX 또는 Semaphore를 도입해 Web UI 기반 중앙 관리 환경을 구성한다.  
실행 이력 / 스케줄링 / 역할 기반 접근 제어가 가능해진다.

**3. Git 기반 Playbook 버전 관리 강화**  
현재 pxe-ansible 서버 로컬에 있는 Ansible 코드를  
GitLab 저장소에서 직접 실행하는 구조로 전환한다.  
서버가 교체되어도 GitLab에서 코드를 가져와 즉시 실행 가능하다.

---

## 5️⃣ 보안 개선

**현재 한계**

현재 플랫폼은 자동화와 기능 구현에 집중한 구조로  
보안 측면에서 개선이 필요한 부분이 있다.

**개선 방향**

**1. SSH 보안 정책 적용**  
현재 모든 노드에서 PasswordAuthentication / PermitRootLogin이 활성화된 상태다.  
SSH 키 기반 인증만 허용하고 root 직접 SSH 접속을 차단해야 한다.
```bash
# /etc/ssh/sshd_config.d/99-security.conf
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
```

Kickstart %post 또는 Ansible common role에서  
전체 노드에 자동 적용되도록 구성한다.

**2. Kubernetes NetworkPolicy 적용**  
현재 Pod 간 통신에 NetworkPolicy가 적용되어 있지 않아  
모든 Pod이 서로 자유롭게 통신 가능한 상태다.  
네임스페이스 기반 격리 정책을 적용해  
불필요한 Pod 간 통신을 차단한다.
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: default
spec:
  podSelector: {}
  policyTypes:
  - Ingress
```

**3. Secret 관리 개선**  
현재 Slack Webhook URL / GitLab Token이  
`group_vars/all.yml`에 평문으로 저장되어 있다.  
Ansible Vault를 도입해 민감 정보를 암호화하여 관리한다.
```bash
# Ansible Vault 적용
ansible-vault encrypt group_vars/all.yml
ansible-playbook install-platform.yml --ask-vault-pass
```

**4. etcd 정기 자동 백업**  
현재 etcd 백업이 온디맨드 방식으로만 구성되어 있다.  
cron으로 정기 자동 백업을 구성하고  
백업 파일을 NFS 외부 스토리지(192.168.0.155)로 자동 전송하는 구조를 만든다.
```bash
# Control Plane crontab 예시
0 2 * * * ansible-playbook ~/ansible-k8s/playbooks/10_etcd_backup.yml >> /var/log/etcd-backup.log 2>&1
```

현재 NFS 서버(192.168.0.155)가 클러스터 외부에 있어  
백업 파일을 NFS로 전송하면 클러스터 장애 시에도 백업이 보존된다.

**5. Control Plane HA 구성**  
현재 Control Plane이 단일 노드(k8s-control-1)로 운영되어  
Control Plane 장애 시 클러스터 전체가 영향을 받는다.  
VMware 환경에서는 Control Plane VM을 3대로 확장하고  
kubeadm의 `--control-plane-endpoint`에 가상 IP를 지정해 HA를 구성한다.
```
현재
k8s-control-1 (단일, 192.168.0.120)

개선
k8s-control-1 (192.168.0.120)
k8s-control-2 (192.168.0.121)
k8s-control-3 (192.168.0.122)
   └─ --control-plane-endpoint=192.168.0.100 (가상 IP)
```

**6. PXE 리포지토리 FTP → HTTPS 전환**  
현재 OS 설치 리포지토리가 FTP 방식으로 제공되고 있어  
패키지 전송 구간에 암호화가 적용되지 않는다.  
운영 환경에서는 HTTPS 기반 리포지토리 서버로 전환해  
패키지 무결성 검증과 암호화 통신을 적용한다.
```
현재
inst.repo=ftp://192.168.0.101/pub

개선
inst.repo=https://192.168.0.101/pub
```

---

## 6️⃣ 개선 우선순위

| 우선순위 | 항목 | 난이도 | 효과 |
|----------|------|--------|------|
| 1 | SSH 보안 정책 적용 | 낮음 | 즉시 보안 강화 |
| 2 | Ansible Vault 도입 | 낮음 | 민감 정보 보호 |
| 3 | etcd 정기 자동 백업 (cron) | 낮음 | 데이터 보호 |
| 4 | PXE / Ansible 역할 분리 | 중간 | 장애 영향 범위 축소 |
| 5 | VM 템플릿 클론 방식 도입 | 중간 | 프로비저닝 시간 단축 |
| 6 | NetworkPolicy 적용 | 중간 | 클러스터 보안 강화 |
| 7 | FTP → HTTPS 리포지토리 전환 | 중간 | 패키지 전송 보안 강화 |
| 8 | Ansible AWX 도입 | 높음 | 운영 효율 향상 |
| 9 | Control Plane HA 구성 | 높음 | 고가용성 확보 |

---
[◀ 이전 스프린트 회고](Sprint-Retrospective) | 한계점 및 개선 계획 | [다음 ▶ 회의록](Meeting-Notes)