한 조직에서 온프레미스 Kubernetes 클러스터를 운영하고 있다.  
노드 교체, 테스트 환경 재구성, 장애 복구 상황이 반복적으로 발생하고  
매번 OS 설치부터 클러스터 조인까지 수작업으로 처리해야 했다.

작업자마다 결과가 달랐고, 같은 사람이 작업해도 재부팅 후 swap이 살아있거나  
kubelet이 엉뚱한 IP로 등록되는 문제가 반복됐다.

노드가 늘어날수록 문제는 더 심각해졌다.  
노드 1대 설정이 2시간이라면, 5대는 10시간이다.  
그리고 5대 중 한 대라도 설정이 다르면 클러스터 전체가 불안정해진다.

> **"수작업에 의존하는 방식으로는 일관된 환경을 보장할 수 없었다."**

이 플랫폼은 그 문제를 구조적으로 해결한다.  
Ansible은 `inventory.ini`에 등록된 모든 노드를 동시에 제어한다.  
노드가 1대든 10대든 명령어는 하나다.
```bash
ansible-playbook ~/ansible-k8s/install-platform.yml
```

동일한 코드가 모든 노드에 동일하게 적용된다.  
swap 비활성화, SELinux 설정, 커널 모듈 로드, CRI-O 설치 —  
**모든 노드가 항상 동일한 결과를 보장한다.**

아래는 실제 운영에서 발생하는 8가지 시나리오와  
이 플랫폼이 어떻게 대응하는지를 설명한다.

---

## 시나리오 1 — 전체 클러스터 재구성

> **"처음부터 다시 올려야 한다. 얼마나 걸리나?"**

<details>
<summary><strong>수동 구성이었다면</strong></summary>

1. 각 노드 OS 재설치 (ISO 마운트 → 수동 설치)
2. swap 비활성화, SELinux 설정, kernel 모듈 로드
3. CRI-O 설치, kubelet 설치
4. kubeadm init → Worker join × 5
5. Calico CNI 적용
6. NFS 구성, GitLab 구성, Monitoring 구성...

> 예상 소요 시간: **반나절 ~ 하루**  
> 결과 보장: **없음**

</details>

<details>
<summary><strong>이 플랫폼의 대응</strong></summary>
```bash
# VM 전원 ON → PXE 자동 부팅 → Rocky Linux 자동 설치
# 설치 완료 후

ansible-playbook ~/ansible-k8s/install-platform.yml
```
```
VM 전원 ON
   │  PXE 부팅 → Kickstart 무인 설치 (노드당 5~10분)
   ▼
Ansible 자동 실행
   │  01 공통 환경 → 03 Control Plane → 04 Worker Join
   │  → NFS → GitLab → Monitoring → ArgoCD → Runner
   ▼
✅ 전체 플랫폼 구성 완료 (약 1시간 내외)
```

> 명령어 1회 실행  
> 언제 실행해도 동일한 결과 보장

</details>

---

## 시나리오 2 — 신규 노드 투입

> **"Worker 노드를 1대 더 추가해야 한다."**

<details>
<summary><strong>수동 구성이었다면</strong></summary>

1. OS 설치 (수동)
2. swap / SELinux / kernel 설정
3. CRI-O / kubelet 설치
4. kubeadm token 발급 → join 실행
5. node-ip 설정 (Dual NIC 환경이면 추가 작업)

> 실수 한 번이면 처음부터

</details>

<details>
<summary><strong>이 플랫폼의 대응</strong></summary>

1. VM 전원 ON → PXE 자동 부팅 → OS 자동 설치
2. `inventory.ini`에 신규 노드 IP 추가
3. Playbook 재실행
```bash
ansible-playbook ~/ansible-k8s/install-platform.yml
```

- 기존 노드는 이미 Ready → **자동 skip**
- 신규 노드만 선택적으로 구성 및 조인
- Ready 상태까지 자동 대기
```bash
kubectl get nodes
# k8s-worker-6   Ready      Xm
```

</details>

---

## 시나리오 3 — 노드 장애 및 자동 복구

> **"Worker 노드 하나가 죽었다."**

<details>
<summary><strong>수동 구성이었다면</strong></summary>

1. 장애 인지 (모니터링 없으면 직접 확인 전까지 모름)
2. 원인 파악 (kubectl describe / logs 반복)
3. kubeadm reset → 재설정 → 재조인
4. 정상화 확인

> 평균 30분 ~ 1시간 소요

</details>

<details>
<summary><strong>이 플랫폼의 대응</strong></summary>
```bash
ansible-playbook ~/ansible-k8s/playbooks/99_reset_recovery.yml
```
```
노드 이탈 감지
   │
   ▼
NFS umount -f (device busy 방지)
   │
   ▼
kubeadm reset -f
   │
   ▼
iptables flush → CRI-O / kubelet 재시작
   │
   ▼
kubeadm join (신규 토큰 자동 발급)
   │
   ▼
Ready 대기 (retries=20, delay=10)
   │
   ▼
✅ 노드 정상화 완료
```

</details>

---

## 시나리오 4 — CNI 장애 자동 복구

> **"calico-node가 CrashLoopBackOff에 빠졌다. 클러스터 네트워크가 단절됐다."**

<details>
<summary><strong>수동 구성이었다면</strong></summary>

1. kubectl get pods -A 로 확인
2. calico-node describe / logs 분석
3. Pod 수동 삭제 → DaemonSet 재시작
4. 정상화 확인

> 원인 파악만 20~30분

</details>

<details>
<summary><strong>이 플랫폼의 대응</strong></summary>

`09_healthcheck.yml` 자동 실행
```
calico-node 상태 JSON 파싱
   │
   ├─ Running ✅ → 통과
   │
   └─ CrashLoopBackOff / Error 감지
         │
         ▼
      Pod 자동 삭제
         │
         ▼
      DaemonSet rollout 대기
         │
         ▼
      kubectl rollout status ds/calico-node --timeout=120s
         │
         ▼
      ✅ 네트워크 정상화
```

> 사람이 할 일: **없음**

</details>

---

## 시나리오 5 — Service CIDR 장애

> **"Pod 간 서비스 통신이 안 된다."**

<details>
<summary><strong>수동 구성이었다면</strong></summary>

1. 10.96.0.1:443/readyz 수동 확인
2. kube-proxy 상태 확인
3. rollout restart 실행
4. 재검증

</details>

<details>
<summary><strong>이 플랫폼의 대응</strong></summary>

`service-cidr-healthcheck` role 자동 실행
```
svc-check Pod 생성 (curlimages/curl:8.5.0)
   │
   ▼
curl -k -m 3 https://10.96.0.1:443/readyz
   │
   ├─ 성공 ✅ → 통과
   │
   └─ 실패
         │
         ▼
      kubectl rollout restart daemonset kube-proxy -n kube-system
         │
         ▼
      재검증
         │
         ├─ 성공 ✅
         └─ 2회 실패 → playbook fail (운영자 확인 필요)
```

</details>

---

## 시나리오 6 — Git Push → 자동 배포

> **"코드를 수정했다. 운영에 반영하려면?"**

<details>
<summary><strong>수동 구성이었다면</strong></summary>

1. Docker build
2. Registry push
3. kubectl apply 또는 helm upgrade 직접 실행
4. 배포 확인

> 실수 가능성 상존. 이전 배포 이력 추적 불가

</details>

<details>
<summary><strong>이 플랫폼의 대응</strong></summary>
```
git push origin main
   │
   ▼
GitLab CI 트리거 (.gitlab-ci.yml)
   │
   ├─ [build] Kaniko 빌드
   │   192.168.0.112:5050/root/infra-test:{SHA}
   │   192.168.0.112:5050/root/infra-test:latest
   │
   └─ [deploy] Helm upgrade (main 브랜치만)
         KUBECONFIG 자동 주입
         helm upgrade --install sample-app
         │
         ▼
      ArgoCD 변경 감지 → 자동 Sync
         │
         ▼
      ✅ NodePort :30080 서비스 반영 완료
```

> Git Push 1회로 빌드 → 배포 완료  
> 모든 배포 이력이 GitLab CI 로그로 추적 가능

</details>

---

## 시나리오 7 — PVC 자동 프로비저닝

> **"애플리케이션에서 영속 스토리지가 필요하다."**

<details>
<summary><strong>수동 구성이었다면</strong></summary>

1. NFS 서버에 디렉토리 수동 생성
2. PersistentVolume 수동 작성 및 apply
3. PVC 생성 후 Bound 확인
4. Pod에 마운트

</details>

<details>
<summary><strong>이 플랫폼의 대응</strong></summary>
```yaml
# PVC 생성만 하면 끝
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  accessModes: [ReadWriteMany]
  storageClassName: nfs-client
  resources:
    requests:
      storage: 1Gi
```
```
PVC 생성 요청
   │
   ▼
nfs-subdir-provisioner 감지
   │  /nfs/{namespace}/{pvc-name} 자동 생성
   ▼
PV 자동 생성 → PVC Bound
   │
   ▼
✅ Pod 마운트 완료 (ReadWriteMany)
```

> 수동 PV 생성 없음. PVC 하나로 끝

</details>

---

## 시나리오 8 — 장애 알림 수신

> **"밤에 자고 있는데 클러스터에 문제가 생겼다."**

<details>
<summary><strong>모니터링 없었다면</strong></summary>

- 아무도 모름
- 다음 날 출근해서 직접 확인 전까지 서비스 중단 지속

</details>

<details>
<summary><strong>이 플랫폼의 대응</strong></summary>
```
노드 CPU > 80% 1분 지속
   │
   ▼
Alertmanager 감지
   │
   ▼
Slack #qwe 알림 발송

─────────────────────────────
🔴 [FIRING] NodeHighCPUUsage
Instance: k8s-worker-1
Value: 87.3%
─────────────────────────────
```

**구현된 알림 규칙:**

| 규칙 | 조건 | 심각도 |
|------|------|--------|
| NodeHighCPUUsage | CPU > 80%, 1분 지속 | warning |
| NodeHighMemoryUsage | Memory > 85%, 1분 지속 | warning |
| PodCrashLooping | restart rate 초과, 1분 지속 | critical |

> 장애 인지 시간: **실시간**  
> 확인해야 할 곳: Grafana :30300 / Prometheus :30860

</details>

---

## ▍시나리오 요약

| 시나리오 | 수동 소요 시간 | 이 플랫폼 | 사람 개입 |
|----------|--------------|-----------|-----------|
| 전체 재구성 | 반나절 ~ 하루 | 약 1시간 | VM 전원 ON |
| 신규 노드 투입 | 1~2시간 | 10분 내외 | inventory 1줄 추가 |
| 노드 장애 복구 | 30분 ~ 1시간 | 자동 | 없음 |
| CNI 장애 복구 | 20~30분 | 자동 | 없음 |
| Service CIDR 장애 | 10~20분 | 자동 | 없음 |
| 코드 배포 | 수동 build/deploy | Git Push 1회 | Git Push |
| PVC 프로비저닝 | PV 수동 생성 | PVC 1개 | PVC 작성 |
| 장애 알림 | 직접 확인 전까지 모름 | Slack 실시간 | 없음 |

> **이 플랫폼에서 사람이 해야 할 일은 VM 전원 ON과 Git Push뿐이다.**

---

> 시스템 전체 흐름 → [System-Flow](System-Flow)  
> 장애 대응 절차서 → [Incident-Response](Incident-Response)

---
[◀ 이전 시스템 전체 흐름](System-Flow) | 운영 시나리오 | [다음 ▶ PXE 기반 자동 프로비저닝](PXE-Architecture)