# ☸️ Kubernetes Platform Architecture

본 클러스터는 kubeadm 기반 멀티 노드 구성으로 설계되었다.  
PXE + Ansible 자동화 이후 단계로, 클러스터 내부 컴포넌트 / 리소스 / 네트워크 구조를 정의한다.

---

## 📐 클러스터 구성도

<img width="1693" height="1090" alt="Kubernetes Platform Architecture" src="https://github.com/user-attachments/assets/be7f90d0-457d-46bc-9411-8f2132f4e1fb" />

---

## 🖥️ 노드 구성

| 노드 | IP | 역할 |
|------|----|------|
| k8s-control-1 | 192.168.0.120 | Control Plane (API Server / etcd / Scheduler / Controller Manager) |
| k8s-worker-1 | 192.168.0.118 | Worker Node |
| k8s-worker-2 | 192.168.0.181 | Worker Node |
| k8s-worker-3 | 192.168.0.166 | Worker Node |
| k8s-worker-4 | 192.168.0.156 | Worker Node |
| k8s-worker-5 | 192.168.0.180 | Worker Node |
| k8s-storage-1 | 192.168.0.155 | NFS Storage (클러스터 외부 독립 운영) |

---

<details>
<summary><strong>1️⃣ Control Plane 구성</strong></summary>

Control Plane은 단일 노드(k8s-control-1)로 구성되며  
kubeadm init으로 초기화된다.

**초기화 옵션**
```bash
kubeadm init \
  --apiserver-advertise-address=192.168.0.120 \
  --pod-network-cidr=10.244.0.0/16
```

**구성 컴포넌트**
- `kube-apiserver` — 클러스터 API 진입점
- `etcd` — 클러스터 상태 저장소
- `kube-scheduler` — Pod 배치 결정
- `kube-controller-manager` — 클러스터 상태 유지

</details>

---

<details>
<summary><strong>2️⃣ Worker Node 구성</strong></summary>

Worker Node 5대는 kubeadm join으로 클러스터에 합류한다.

**Join 방식**
- Control Plane에서 `kubeadm token create --print-join-command` 1회 실행
- Worker 노드에서 join 명령 실행
- `--cri-socket=unix:///var/run/crio/crio.sock` 강제 지정
- Ready 상태 대기 (retries=20, delay=10)

**멱등성 설계**
- 이미 Ready 상태인 노드는 `meta: end_host`로 skip
- 재실행 시 불필요한 reset 없이 안전하게 처리

</details>

---

<details>
<summary><strong>3️⃣ 네트워크 구성 (Calico CNI)</strong></summary>

**CIDR 구성**
| 항목 | 대역 |
|------|------|
| Pod CIDR | 10.244.0.0/16 |
| Service CIDR | 10.96.0.0/12 |
| 노드 네트워크 | 192.168.0.0/24 |

**Calico 설치**
```bash
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.5/manifests/calico.yaml
```

**멀티 NIC 대응**  
VMware 환경에서 NIC 2개 이상 구성 시 kubelet이 잘못된 IP를 node-ip로 등록하는 문제 발생  
→ `/etc/systemd/system/kubelet.service.d/20-node-ip.conf`로 node-ip 명시적 고정

</details>

---

<details>
<summary><strong>4️⃣ 컨테이너 런타임 (CRI-O)</strong></summary>

- CRI-O v1.30 (Kubernetes v1.30과 동일 버전)
- `unix:///var/run/crio/crio.sock` 소켓 기반 통신
- systemd cgroup driver 사용
- pkgs.k8s.io 레포지토리에서 설치

</details>

---

<details>
<summary><strong>5️⃣ Self-Healing 구조</strong></summary>

**CNI 장애 자동 복구 (cni-healthcheck role)**
- calico-node Pod 상태 JSON 파싱
- Running 아닌 Pod 자동 감지 → delete → 재스케줄링
- `kubectl rollout status ds/calico-node --timeout=120s` 확인
- CrashLoopBackOff / Error 지속 시 playbook fail 처리

**Service CIDR 장애 자동 복구 (service-cidr-healthcheck role)**
- svc-check Pod 생성 후 `curl -k -m 3 https://10.96.0.1:443/readyz` 테스트
- 실패 시 `kubectl rollout restart daemonset kube-proxy -n kube-system`
- 2회 실패 시 playbook fail

</details>

---

<details>
<summary><strong>6️⃣ etcd 백업</strong></summary>

- 백업 경로: `/var/backups/etcd` (mode 0700)
- 스냅샷명: `etcd-snapshot-YYYY-MM-DD-HHMMSS.db`
- 실행 방식: `kubectl exec etcd-k8s-control-1 -- etcdctl snapshot save`
- stat으로 파일 존재 확인 후 완료 처리

</details>

---

## 🔄 클러스터 구성 자동화 흐름
```
Ansible 실행
  → common role (SELinux / swap / kernel 설정)
    → container-runtime role (CRI-O 설치)
      → kubernetes-install role (kubeadm / kubelet / kubectl)
        → control-plane-init role (kubeadm init)
          → cni-calico role (Calico 적용)
            → worker-join role (노드 Join)
              → cni-healthcheck (CNI 상태 검증)
                → service-cidr-healthcheck (Service CIDR 검증)
```

---

> 전체 아키텍처 → [Overall-Architecture](Overall-Architecture)  
> Ansible 자동화 → [Ansible-Architecture](Ansible-Architecture)  
> Platform Integration Architecture → [Platform-Integration-Architecture](Platform-Integration-Architecture)