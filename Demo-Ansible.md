<details>
<summary>🚀 원클릭 전체 플랫폼 자동화 실행</summary>
<br>

단일 명령어 실행으로 Kubernetes 클러스터 구축부터 NFS 스토리지, GitLab CI/CD, 모니터링, ArgoCD, Ingress까지
전체 플랫폼이 자동으로 구성된다.

<br><br>

<b>실행 명령어</b>
<br>
```bash
ansible-playbook -i ~/ansible-k8s/inventory/inventory.ini ~/ansible-k8s/install-platform.yml
```

<br>

<b>플레이북 자동화 흐름</b>
<br>

**🖥️ 클러스터 구성** — `01_prepare.yml` → `04_worker_join.yml`

- SELinux 비활성화 / Swap 해제 / 커널 모듈 / sysctl 설정
  > 전체 노드 Kubernetes 구동 환경 준비
- CRI-O 컨테이너 런타임 / kubelet / kubeadm / kubectl 자동 설치
  > Control Plane 및 Worker 노드 Kubernetes 실행 환경 구성
- kubeadm init Control Plane 자동 초기화 / Calico CNI 자동 배포
  > 클러스터 API 서버 / etcd / 스케줄러 구동 및 Pod 네트워크 구성
- 동적 토큰 발급 및 Worker 노드 자동 Join
  > 멀티 노드 클러스터 구성 완료
- Service CIDR 네트워크 헬스체크 자동 실행
  > Worker Join 완료 후 클러스터 네트워크 통신 검증

<br>

**💾 스토리지 구성** — `05_storage_server.yml` → `07_storage_dynamic.yml`

- NFS 서버 설치 및 `/nfs` 공유 디렉토리 구성
  > 클러스터 공유 스토리지 환경 준비
- 전체 노드 NFS Client 자동 설치
  > NFS 마운트 가능 상태로 구성
- NFS Subdir External Provisioner 설치 / StorageClass 자동 생성
  > PVC 요청 시 PV 동적 프로비저닝 가능

<br>

**🦊 GitLab CI/CD 구성** — `08_gitlab_server.yml` → `16_gitlab_runner_config.yml`

- GitLab 서버 Docker 컨테이너 자동 설치
  > CI/CD 파이프라인 환경 구성
- GitLab HTTPS 전환 및 자체 서명 SSL 인증서 자동 적용
  > 보안 통신 환경 구성
- GitLab SSL 인증서 Worker 노드 자동 배포 및 CA Trust 등록
  > HTTPS 기반 Container Registry 연동 가능
- GitLab Runner Kubernetes Executor 자동 설치 및 태그 설정
  > CI/CD 파이프라인 실행 환경 완성

<br>

**📊 모니터링 구성** — `11_monitoring.yml`

- Prometheus / Grafana / Node Exporter Helm 자동 설치
  > 전체 노드 메트릭 수집 및 대시보드 구성
- Alertmanager Slack 연동 및 Alert 정책 자동 설정
  > 장애 발생 / 해소 시 Slack 자동 알림 (단일 플레이북에 통합 구성)

<br>

**🔁 GitOps / Ingress 구성** — `12_argocd.yml` → `13_ingress_nginx.yml`

- ArgoCD 자동 설치 및 GitOps 환경 구성
  > GitLab Repository 연동 및 자동 배포 준비
- Nginx Ingress Controller 자동 설치
  > 도메인 기반 서비스 외부 노출 구성

<br>

**🩺 안정성 검증** — `09_healthcheck.yml` → `10_etcd_backup.yml`

- CNI CrashLoop 자동 감지 및 복구
  > 클러스터 네트워크 안정성 검증
- etcd 스냅샷 자동 백업
  > 클러스터 데이터 보호

<br>

<b>실행 결과 (PLAY RECAP)</b>
<br>

> 전체 노드 `failed=0` 확인 → 플랫폼 자동화 구성 완료

<img width="571" height="182" alt="image" src="https://github.com/user-attachments/assets/aabf7b42-9adb-4891-96a8-c27b4ee2eba6" />

</details>

<details>
<summary>⚙️ 공통 시스템 설정 자동화 (SELinux / Swap / 커널 모듈 / sysctl)</summary>
<br>

Kubernetes 구동에 필요한 공통 시스템 설정을 Ansible이 전체 노드에 자동으로 적용한다.

<br><br>

<b>SELinux Permissive 설정 확인</b>
<br>

- `getenforce` → `Permissive` 확인
  > SELinux 완화 모드 적용 → Kubernetes 구성 시 정책 충돌 방지

<img width="216" alt="SELinux 상태 확인" src="https://github.com/user-attachments/assets/b9ded9ad-f7f7-48e7-abcf-058a264388c9" />

<br><br>

<b>Swap 비활성화 확인</b>
<br>

- `free -h` → `Swap: 0B 0B 0B` 확인
  > Swap 완전 비활성화 → Kubernetes 메모리 관리 정책 충돌 방지

<img width="270" alt="Swap 비활성화 확인" src="https://github.com/user-attachments/assets/c6df8905-8e5d-46f8-8023-98dd321b0926" />

<br><br>

<b>커널 모듈 로드 확인</b>
<br>

- `lsmod | grep -E 'overlay|br_netfilter'` → `overlay` / `br_netfilter` 로드 확인
  > 컨테이너 파일시스템(`overlay`) 및 네트워크 브리지(`br_netfilter`) 모듈 활성화 → Pod 네트워크 통신 가능

<img width="756" alt="커널 모듈 로드 확인" src="https://github.com/user-attachments/assets/7de04b87-bc2c-446d-b76e-19159e185bb8" />

<br><br>

<b>sysctl 네트워크 설정 확인</b>
<br>

- `net.bridge.bridge-nf-call-iptables = 1`
  > 브리지 네트워크 트래픽 iptables 처리 활성화 → Pod 간 네트워크 정책 적용 가능
- `net.bridge.bridge-nf-call-ip6tables = 1`
  > IPv6 브리지 트래픽 처리 활성화
- `net.ipv4.ip_forward = 1`
  > IP 포워딩 활성화 → 노드 간 패킷 라우팅 가능

<img width="734" alt="sysctl 설정 확인" src="https://github.com/user-attachments/assets/2c355f6e-193e-4b1e-8a5d-471656e64b82" />

</details>

<details>
<summary>🐳 CRI-O 컨테이너 런타임 자동 설치</summary>
<br>

Kubernetes Pod 실행에 필요한 CRI-O 컨테이너 런타임이 Ansible에 의해 전체 노드에 자동으로 설치 및 구성된다.

<br><br>

<b>CRI-O 서비스 상태 확인</b>
<br>

- `systemctl status crio` → `active (running)` 확인
  > CRI-O 정상 기동 → Kubernetes kubelet과 컨테이너 런타임 인터페이스 연동 가능

<img width="700" alt="CRI-O 서비스 상태 확인" src="https://github.com/user-attachments/assets/b78c06ef-ab1b-405f-8289-891ee4de6eaa" />

<br><br>

<b>CRI-O 버전 확인</b>
<br>

- `crio --version` → `crio version 1.30.10` 확인
  > Kubernetes v1.30 호환 버전 자동 설치

<img width="700" alt="CRI-O 버전 확인" src="https://github.com/user-attachments/assets/69c5730b-e6cd-4f18-82f3-8c7091c74a17" />

<br><br>

<b>컨테이너 런타임 인터페이스 확인</b>
<br>

- `crictl info | grep -i runtime` → `RuntimeReady` 확인
  > CRI-O 런타임 정상 동작 → Pod 생성 및 컨테이너 실행 가능 상태

<img width="700" alt="컨테이너 런타임 인터페이스 확인" src="https://github.com/user-attachments/assets/787f8ad2-84c1-4fee-a1ef-68562964c321" />

</details>

<details>
<summary>📦 Kubernetes 패키지 자동 설치 (kubelet / kubeadm / kubectl)</summary>
<br>

Kubernetes 클러스터 구성에 필요한 kubelet / kubeadm / kubectl 패키지가 Ansible에 의해 전체 노드에 자동으로 설치된다.

<br><br>

<b>kubelet 버전 확인</b>
<br>

- `kubelet --version` → `Kubernetes v1.30.14` 확인
  > 노드 컨테이너 실행 및 상태 관리 에이전트 자동 설치

<img width="700" alt="kubelet 버전 확인" src="https://github.com/user-attachments/assets/77d99141-78cc-4778-b8dc-6b3e85709400" />

<br><br>

<b>kubeadm 버전 확인</b>
<br>

- `kubeadm version` → `v1.30.14` 확인
  > 클러스터 초기화 및 노드 Join 자동화 도구 설치

<img width="700" alt="kubeadm 버전 확인" src="https://github.com/user-attachments/assets/ec3bd0ad-91e5-41ad-bc8c-bb43846808c1" />

<br><br>

<b>kubectl 버전 확인</b>
<br>

- `kubectl version --client` → `v1.30.14` 확인
  > 클러스터 제어 CLI 도구 자동 설치

<img width="700" alt="kubectl 버전 확인" src="https://github.com/user-attachments/assets/87df195a-5fe3-4d24-b8db-4c862eec4377" />

</details>

<details>
<summary>🌐 멀티 NIC 환경 자동 감지 및 node-ip 자동 설정</summary>
<br>

멀티 NIC 환경에서 Ansible이 Kubernetes 통신에 사용할 NIC를 자동으로 감지하여 `--node-ip` 를 kubelet에 자동으로 설정한다.

<br><br>

<b>멀티 NIC 환경 확인</b>
<br>

- `ip addr` → `ens160` (192.168.0.120) / `ens224` (192.168.2.129) 멀티 NIC 확인
  > 복수의 NIC가 존재하는 환경에서 Ansible이 Kubernetes 통신용 NIC를 자동 감지

<img width="700" alt="멀티 NIC 환경 확인" src="https://github.com/user-attachments/assets/17c16c82-a761-419e-a35d-a87d7b4f22b9" />

<br><br>

<b>node-ip 자동 설정 확인</b>
<br>

- `cat /etc/systemd/system/kubelet.service.d/20-node-ip.conf` → `--node-ip=192.168.0.120` 확인
  > 감지된 NIC IP가 kubelet 설정 파일에 자동 주입 → 클러스터 통신 IP 명확하게 고정

<img width="700" alt="node-ip 설정 확인" src="https://github.com/user-attachments/assets/6fc43584-e9ff-4740-8143-105447bafe47" />

<br><br>

<b>전체 노드 INTERNAL-IP 할당 확인</b>
<br>

- `kubectl get nodes -o wide` → 전체 노드 INTERNAL-IP 정상 할당 확인
  > 멀티 NIC 환경에서도 모든 노드가 올바른 IP로 클러스터에 등록

<img width="700" alt="전체 노드 IP 확인" src="https://github.com/user-attachments/assets/29877f40-1618-4476-b77c-8be833124eb6" />

</details>

<details>
<summary>🎛️ Control Plane 자동 초기화 (kubeadm init)</summary>
<br>

Ansible이 `kubeadm init` 명령어를 자동으로 실행하여 Control Plane을 초기화하고
클러스터 API 서버 / etcd / 스케줄러 / 컨트롤러 매니저를 자동으로 구동한다.

<br><br>

<b>Control Plane 컴포넌트 상태 확인</b>
<br>

- `kubectl get pods -n kube-system` → 전체 컴포넌트 `Running` 확인
  > etcd / kube-apiserver / kube-controller-manager / kube-scheduler 자동 구동

<img width="700" alt="Control Plane 컴포넌트 상태 확인" src="https://github.com/user-attachments/assets/69d188b4-2b85-445d-90d8-4f0c3a0daac0" />

<br><br>

<b>클러스터 API 서버 동작 확인</b>
<br>

- `kubectl cluster-info` → `https://192.168.0.120:6443` 정상 응답 확인
  > Control Plane API 서버 정상 기동 → kubectl 명령어 및 노드 통신 가능

<img width="700" alt="클러스터 API 서버 동작 확인" src="https://github.com/user-attachments/assets/291f2ea2-8371-4495-a94e-3f36b369369d" />

<br><br>

<b>kubeadm 초기화 설정 확인</b>
<br>

- `kubectl -n kube-system get configmap kubeadm-config` → 초기화 설정 확인
  > `podSubnet: 10.244.0.0/16` / `serviceSubnet: 10.96.0.0/12` 자동 설정
  > `kubernetesVersion: v1.30.14` 자동 적용

<img width="700" alt="kubeadm 초기화 설정 확인" src="https://github.com/user-attachments/assets/51d2fd68-d6e0-4ee2-ba32-c031f5ea823e" />

</details>

<details>
<summary>🔗 Worker 노드 자동 Join</summary>
<br>

Ansible이 Control Plane에서 동적으로 Join 토큰을 발급하고 Worker 노드에 자동으로 전달하여
수동 개입 없이 전체 Worker 노드가 클러스터에 자동으로 Join된다.

<br><br>

<b>전체 노드 Join 상태 확인</b>
<br>

- `kubectl get nodes` → 전체 노드 `Ready` 확인
  > Control Plane 1대 + Worker 4대 클러스터 구성 완료

<img width="700" alt="전체 노드 Join 상태 확인" src="https://github.com/user-attachments/assets/4282c998-9abb-41f9-b568-a4631136fca2" />

<br><br>

<b>Worker 노드 상세 정보 확인</b>
<br>

- `kubectl get nodes -o wide` → 전체 노드 INTERNAL-IP / OS / 컨테이너 런타임 확인
  > 전체 노드 `Rocky Linux 9.3` / `cri-o://1.30.10` 자동 구성 확인

<img width="700" alt="Worker 노드 상세 정보 확인" src="https://github.com/user-attachments/assets/da43d275-7ba3-4c06-9b9b-538ba0a6551c" />

</details>

<details>
<summary>🦅 Calico CNI 자동 배포 및 통신 검증</summary>
<br>

Ansible이 Calico CNI를 자동으로 배포하여 Pod 간 네트워크 통신 환경을 구성한다.
전체 노드에 `calico-node` Pod가 배포되어 Pod 네트워크가 정상적으로 동작하는지 확인한다.

<br><br>

<b>Calico Pod 상태 확인</b>
<br>

- `kubectl get pods -n kube-system | grep calico` → 전체 노드 `Running` 확인
  > calico-node 전체 노드 배포 완료 → Pod 간 네트워크 통신 가능

<img width="700" alt="Calico Pod 상태 확인" src="https://github.com/user-attachments/assets/5a8a768c-38b2-4116-b1f6-1bab1bc76445" />

<br><br>

<b>Pod 네트워크 통신 검증</b>
<br>

- `kubectl get pods -o wide -A` → 전체 네임스페이스 Pod IP 할당 및 `Running` 확인
  > Calico CNI를 통해 각 Pod에 `10.244.x.x` 대역 IP 자동 할당
  > 전체 노드에 걸쳐 Pod 정상 배포 → 클러스터 네트워크 통신 검증 완료

<img width="700" alt="Pod 네트워크 통신 검증" src="https://github.com/user-attachments/assets/dc7653f7-e2e1-4fd6-865e-29f1238d1e55" />

</details>

<details>
<summary>🔄 CNI CrashLoop 자동 감지 및 복구</summary>
<br>

Calico CNI Pod 강제 삭제 시 ReplicaSet이 자동으로 감지하여 Pod를 재생성한다.
장애 상황에서도 클러스터 네트워크가 자동으로 복구되는 흐름을 확인한다.

<br><br>

<b>① 삭제 전 — 정상 Running 상태 확인</b>
<br>

- 전체 calico-node Pod `Running` 상태 확인
  > 클러스터 네트워크 정상 동작 중

<img width="700" alt="CNI 정상 상태 확인" src="https://github.com/user-attachments/assets/4d26ee46-8cad-4956-8a45-72de64e2be36" />

<br><br>

<b>② 강제 삭제 후 — 자동 재생성 감지</b>
<br>

- `kubectl delete pod -n kube-system -l k8s-app=calico-node` 실행
  > Pod 삭제 즉시 Kubernetes가 자동 감지 → 새 Pod 재생성 시작

<img width="700" alt="CNI Pod 강제 삭제" src="https://github.com/user-attachments/assets/79b49ac9-16c7-435b-ab39-cfc690af7ad9" />

<br><br>

<b>③ 복구 완료 — Running 상태 복원 확인</b>
<br>

- 전체 calico-node Pod 다시 `Running` 상태 확인
  > 수동 개입 없이 자동 복구 완료 → 클러스터 네트워크 정상 복원

<img width="700" alt="CNI 자동 복구 완료" src="https://github.com/user-attachments/assets/6cc7f857-9832-4876-9bc8-40979343674a" />

</details>

<details>
<summary>🩺 Service CIDR 네트워크 헬스체크 자동 실행</summary>
<br>

Worker 노드 Join 완료 후 Ansible이 자동으로 Service CIDR 네트워크 헬스체크를 실행하여
클러스터 내부 서비스 통신 및 DNS 동작 여부를 검증한다.

<br><br>

<b>Service CIDR 내 ClusterIP 할당 확인</b>
<br>

- `kubectl get svc -A` → 전체 서비스 `10.96.x.x` / `10.97.x.x` 대역 ClusterIP 할당 확인
  > Service CIDR(`10.96.0.0/12`) 범위 내 ClusterIP 정상 할당 → 서비스 내부 통신 가능

<img width="700" alt="Service CIDR ClusterIP 할당 확인" src="https://github.com/user-attachments/assets/3e34f509-3cd8-4800-9b2f-0d069ed58666" />

<br><br>

<b>CoreDNS 동작 확인</b>
<br>

- `kubectl get pods -n kube-system | grep coredns` → CoreDNS Pod `Running` 확인
  > 클러스터 내부 DNS 정상 동작 → Pod 간 서비스 이름 기반 통신 가능

<img width="700" alt="CoreDNS 동작 확인" src="https://github.com/user-attachments/assets/b7ad20e8-616f-46b8-bcb2-ee32b7a203f9" />

</details>

<details>
<summary>♻️ kubeadm Reset 원클릭 자동 복구</summary>
<br>

단일 명령어 실행으로 Worker 노드 Reset부터 재Join까지 전체 복구 과정이 자동으로 진행된다.
장애 발생 시 수동 개입 없이 클러스터 정상 상태로 자동 복구된다.

<br><br>

<b>실행 명령어</b>
<br>
```bash
ansible-playbook -i ~/ansible-k8s/inventory/inventory.ini ~/ansible-k8s/playbooks/99_reset_recovery.yml --limit k8s-worker-4
```

<br>

<b>자동 복구 흐름</b>
<br>

- Node 객체 삭제 → kubelet 정지 → kubeadm reset
  > 기존 클러스터 설정 완전 초기화
- CNI / kubelet 데이터 정리 → iptables 정리
  > 네트워크 잔존 설정 제거
- CRI-O / kubelet 재시작 → Worker 재Join
  > 클러스터 재합류
- Node Ready 상태 자동 확인
  > 복구 완료 검증

<br>

<b>복구 실행 결과 (PLAY RECAP)</b>
<br>

> `failed=0` 확인 → Worker 노드 자동 복구 완료

<img width="700" alt="kubeadm Reset 복구 PLAY RECAP" src="https://github.com/user-attachments/assets/460f19e7-a6e6-480f-ac8e-ac7c460c9711" />

<br><br>

<b>복구 후 노드 상태 확인</b>
<br>

- `kubectl get nodes` → k8s-worker-4 `Ready` 상태 복원 확인
  > 수동 개입 없이 클러스터 정상 상태로 자동 복구 완료

<img width="700" alt="복구 후 노드 상태 확인" src="https://github.com/user-attachments/assets/ca5e2f9e-4285-4abc-81ee-3bbffaa8f750" />

</details>

<details>
<summary>✅ 전체 노드 클러스터 상태 확인</summary>
<br>

전체 플랫폼 자동화 구성 완료 후 클러스터 전체 노드 및 Pod 상태를 최종 확인한다.

<br><br>

<b>전체 노드 상태 확인</b>
<br>

- `kubectl get nodes` → 전체 노드 `Ready` 확인
  > Control Plane 1대 + Worker 4대 모든 노드 정상 동작 중

<img width="700" alt="전체 노드 상태 확인" src="https://github.com/user-attachments/assets/a4407f1c-34fb-4a15-ad16-62ffd98eb89c" />

<br><br>

<b>전체 Pod 상태 확인</b>
<br>

- `kubectl get pods -A` → 전체 네임스페이스 Pod `Running` 확인
  > argocd / monitoring / ingress-nginx / gitlab-runner 전체 스택 정상 동작 중

<img width="700" alt="전체 Pod 상태 확인" src="https://github.com/user-attachments/assets/2325e11b-711d-42f2-b14b-f3003d38d946" />

</details>