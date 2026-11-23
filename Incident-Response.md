# 장애 대응 절차서
 
---
 
## 1️⃣ 개요
 
이 프로젝트의 장애 대응은 Ansible Playbook 기반으로 자동화되어 있다.  
대부분의 장애는 사람이 개입하기 전에 자동으로 감지되고 복구된다.  
복구가 불가능한 경우에만 운영자가 Playbook을 직접 실행한다.
 
| 장애 유형 | 대응 방식 | 담당 Playbook |
|-----------|-----------|---------------|
| CNI CrashLoopBackOff | 자동 감지 → 자동 복구 | 09_healthcheck.yml |
| Service CIDR 접근 불가 | 자동 감지 → kube-proxy 재시작 | 09_healthcheck.yml |
| Worker 노드 이탈 | 수동 실행 → 자동 재조인 | 99_reset_recovery.yml |
| 전체 클러스터 재구성 | 수동 실행 → 자동 전체 구성 | install-platform.yml |
 
> 사람이 해야 할 일은 Playbook 실행 한 번이다.  
> 나머지는 자동으로 처리된다.
 
---
 
## 2️⃣ 현재 클러스터 상태
```
NAME            STATUS   ROLES           AGE   VERSION
k8s-control-1   Ready    control-plane   15d   v1.30.14
k8s-worker-1    Ready    <none>          36h   v1.30.14
k8s-worker-2    Ready    <none>          36h   v1.30.14
k8s-worker-3    Ready    <none>          36h   v1.30.14
k8s-worker-4    Ready    <none>          36h   v1.30.14
```
```
calico-node-2mlm2   1/1   Running
calico-node-bvgnk   1/1   Running
calico-node-l27hl   1/1   Running
calico-node-mnb5d   1/1   Running
calico-node-zsws4   1/1   Running
kube-proxy-2pptc    1/1   Running
kube-proxy-5vswt    1/1   Running
kube-proxy-6bn99    1/1   Running
kube-proxy-gtchx    1/1   Running
kube-proxy-wx6n7    1/1   Running
```
 
---
 
## 3️⃣ 장애 유형별 대응 절차
 
<details>
<summary><strong>CNI CrashLoopBackOff 자동 복구</strong></summary>
 
Calico calico-node Pod이 CrashLoopBackOff 상태가 되면  
Pod 간 네트워크 통신이 불가능해져 클러스터 전체 서비스 장애로 이어진다.  
`09_healthcheck.yml`이 비정상 Pod을 자동 감지하고 복구한다.
```
장애 감지
calico-node Pod 상태 JSON 조회
   │
   ▼
Running 아닌 Pod 추출
   │
   ├─ 비정상 Pod 없음 → 통과 ✅
   │
   └─ 비정상 Pod 존재
         │
         ▼
      비정상 Pod 삭제
         │
         ▼
      DaemonSet rollout 대기 (120s)
         │
         ▼
      최종 상태 재검증
         │
         ├─ 정상 ✅
         └─ 여전히 CrashLoopBackOff / Error / 0/1 → playbook fail
```
```yaml
- name: Extract unhealthy calico pods
  set_fact:
    unhealthy_pods: "{{ calico_list | selectattr('status.phase', 'ne', 'Running') | map(attribute='metadata.name') | list }}"
  vars:
    calico_list: "{{ (calico_pods.stdout | from_json)['items'] }}"
 
- name: Delete unhealthy calico pods
  shell: kubectl -n kube-system delete pod {{ item }}
  loop: "{{ unhealthy_pods }}"
  when: unhealthy_pods | length > 0
 
- name: Wait for calico DaemonSet rollout
  shell: kubectl -n kube-system rollout status ds/calico-node --timeout=120s
  when: unhealthy_pods | length > 0
```
 
**운영 관점**  
비정상 Pod만 선택적으로 삭제하고 DaemonSet이 자동으로 재생성한다.  
전체 Calico를 재배포하지 않아 복구 시간이 최소화된다.  
복구 실패 시 즉시 Playbook이 실패 처리되어 운영자에게 알림이 전달된다.
 
**실행 명령**
```bash
ansible-playbook ~/ansible-k8s/playbooks/09_healthcheck.yml
```
 
</details>
 
<br>
 
<details>
<summary><strong>Service CIDR 접근 불가 자동 복구</strong></summary>
 
Service CIDR(10.96.0.0/12) 접근이 불가능해지면  
Pod이 Service IP로 통신할 수 없어 클러스터 내부 서비스가 전부 다운된다.  
`service-cidr-healthcheck` role이 자동으로 감지하고 kube-proxy를 재시작한다.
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
      10초 대기
         │
         ▼
      재검증
         │
         ├─ 성공 ✅
         └─ 2회 실패 → playbook fail (운영자 확인 필요)
```
```yaml
- name: Test Service CIDR access from Pod
  shell: |
    kubectl exec svc-check -- curl -k -m 3 https://10.96.0.1:443/readyz
  register: svc_check
  ignore_errors: true
 
- name: Restart kube-proxy if Service CIDR unreachable
  shell: kubectl rollout restart daemonset kube-proxy -n kube-system
  when: svc_check.rc != 0
```
 
**운영 관점**  
실제 Pod 내부에서 Service IP로 curl을 실행해  
네트워크 레벨의 실제 접근 가능 여부를 검증한다.  
kube-proxy 재시작으로 대부분의 Service CIDR 장애가 자동 복구된다.
 
**실행 명령**
```bash
ansible-playbook ~/ansible-k8s/playbooks/09_healthcheck.yml
```
 
</details>
 
<br>
 
<details>
<summary><strong>Worker 노드 이탈 복구</strong></summary>
 
Worker 노드가 클러스터에서 이탈하거나 NotReady 상태가 지속될 경우  
`99_reset_recovery.yml`을 실행해 노드를 완전히 초기화하고 재조인한다.  
운영 고정 토큰 방식으로 토큰 만료 없이 즉각 재조인이 가능하다.
```
[Control Plane]
Node 객체 삭제
   │
[Worker 노드]
   ▼
kubelet 정지
   │
   ▼
kubeadm reset -f
   │
   ▼
CNI config / kubelet 데이터 / iptables 정리
   │
   ▼
CRI-O / kubelet 재시작
   │
   ▼
kubeadm join (운영 고정 토큰)
192.168.0.120:6443
--token {{ kubeadm_join_token }}
--discovery-token-ca-cert-hash sha256:{{ kubeadm_ca_cert_hash }}
   │
   ▼
Node Ready 대기 (20회 × 10초)
   │
[Control Plane]
   ▼
Service CIDR Healthcheck
   │
   ▼
✅ 복구 완료
```
```yaml
- name: Execute kubeadm join (operational fixed token)
  command: >
    kubeadm join 192.168.0.120:6443
    --token {{ kubeadm_join_token }}
    --discovery-token-ca-cert-hash sha256:{{ kubeadm_ca_cert_hash }}
  become: yes
  when: not ansible_check_mode
```
 
**운영 관점**  
`kubeadm token create`로 매번 동적 토큰을 생성하는 방식 대신  
운영 고정 토큰을 사용해 즉각 재조인이 가능하다.  
iptables까지 완전히 정리하기 때문에 네트워크 잔여 규칙으로 인한 재조인 실패를 방지한다.  
토큰과 CA 해시는 코드에 직접 적지 않고 Ansible Vault로 암호화해 관리한다.
 
**실행 명령**
```bash
# 전체 Worker 노드 복구
ansible-playbook ~/ansible-k8s/playbooks/99_reset_recovery.yml
 
# 특정 노드만 복구
ansible-playbook ~/ansible-k8s/playbooks/99_reset_recovery.yml --limit k8s-worker-1
```
 
</details>
 
<br>
 
<details>
<summary><strong>전체 클러스터 재구성</strong></summary>
 
클러스터 전체가 복구 불가능한 상태이거나  
처음부터 다시 구성해야 할 경우 단일 Playbook으로 전체 재구성이 가능하다.
```
ansible-playbook ~/ansible-k8s/install-platform.yml
   │
   ├─ 01 ~ 02: 공통 환경 + CRI-O + K8s 설치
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
 
**운영 관점**  
멱등성이 보장되어 이미 구성된 노드는 skip하고  
실패하거나 누락된 단계만 자동으로 재실행된다.  
NFS 서버가 클러스터 외부에 있어 클러스터를 완전히 재구성해도  
기존 PVC 데이터는 보존된다.
 
**실행 명령**
```bash
ansible-playbook ~/ansible-k8s/install-platform.yml
```
 
</details>
 
---
 
## 4️⃣ 장애 대응 요약
 
| 장애 상황 | 실행 명령 | 소요 시간 |
|-----------|-----------|-----------|
| CNI CrashLoopBackOff | `ansible-playbook playbooks/09_healthcheck.yml` | 2~3분 |
| Service CIDR 접근 불가 | `ansible-playbook playbooks/09_healthcheck.yml` | 1~2분 |
| Worker 노드 이탈 (단일) | `ansible-playbook playbooks/99_reset_recovery.yml --limit k8s-worker-N` | 3~5분 |
| Worker 노드 이탈 (전체) | `ansible-playbook playbooks/99_reset_recovery.yml` | 5~10분 |
| 전체 클러스터 재구성 | `ansible-playbook install-platform.yml` | 30~40분 |
 
---
 
## 5️⃣ 해결한 문제
 
| 문제 | 기존 방식 | 도입 후 |
|------|-----------|---------|
| CNI 장애 감지 | 직접 확인 전까지 모름 | Slack 알림 + 자동 복구 |
| Service CIDR 장애 | 수동으로 kube-proxy 재시작 | 자동 감지 및 자동 복구 |
| Worker 노드 재조인 | kubeadm token create → 수동 join | Playbook 한 번으로 자동 재조인 |
| 토큰 만료 | 24시간마다 토큰 재생성 필요 | 운영 고정 토큰으로 즉각 재조인 |
| 전체 재구성 시간 | 수작업 12단계 반복 | Playbook 한 번으로 자동 완료 |
 
---
[◀ 이전 트러블슈팅 기록](Troubleshooting-Log) | 장애 대응 절차서 | [다음 ▶ 백업 및 복구 전략](Backup-and-Recovery)