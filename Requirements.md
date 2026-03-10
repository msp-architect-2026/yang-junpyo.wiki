# 요구사항 및 제약

> 프로젝트 설계 전 정의한 기능 요구사항, 비기능 요구사항, 환경 제약 조건을 기술한다.  
> 각 제약은 기술 스택 선정과 아키텍처 설계에 직접 영향을 미쳤다.

---

## ✅ 기능 요구사항

| ID | 요구사항 | 구현 방법 |
|----|----------|-----------|
| FR-01 | VM 전원 인가만으로 OS 자동 설치 | PXE + Kickstart |
| FR-02 | 단일 명령어로 전체 플랫폼 자동 구성 | `ansible-playbook install-platform.yml` |
| FR-03 | 멀티 노드 Kubernetes 클러스터 자동 구성 | kubeadm + Ansible |
| FR-04 | PVC 요청 시 PV 자동 생성 | NFS Dynamic Provisioning |
| FR-05 | 코드 Push만으로 빌드 → 배포 자동화 | GitLab CI/CD + ArgoCD |
| FR-06 | 클러스터 상태 실시간 모니터링 | Prometheus + Grafana |
| FR-07 | 임계치 초과 시 Slack 실시간 알림 | Alertmanager |
| FR-08 | CNI 장애 자동 탐지 및 복구 | cni-healthcheck role (09_healthcheck) |
| FR-09 | Service CIDR 장애 자동 복구 | service-cidr-healthcheck role |
| FR-10 | etcd 스냅샷 백업 자동화 | etcdctl + Ansible |
| FR-11 | 노드 재조인 자동화 | 99_reset_recovery.yml |

---

## 📐 비기능 요구사항

| ID | 요구사항 | 기준 |
|----|----------|------|
| NFR-01 | **멱등성** — 몇 번 실행해도 동일한 결과 | Playbook 재실행 시 오류 없음 |
| NFR-02 | **재현성** — 언제든 동일 환경 재구성 가능 | 코드로 정의된 인프라 |
| NFR-03 | **자동화율** — 수동 개입 없이 전체 구성 완료 | 명령어 1회 실행으로 완결 |
| NFR-04 | **가용성** — 단일 노드 장애 시 서비스 유지 | Worker 5대 분산 운영 |
| NFR-05 | **관측 가능성** — 전체 클러스터 상태 가시화 | Grafana 대시보드 상시 운영 |
| NFR-06 | **보안** — HTTPS 기반 내부 서비스 통신 | GitLab Self-signed TLS |
| NFR-07 | **복구 시간** — 노드 장애 후 재구성 20분 내 | reset_recovery 자동화 |

---

## ⚠️ 환경 제약

<details>
<summary><strong>🏢 온프레미스 전용 환경</strong></summary>

- 클라우드 로드밸런서 없음 → Ingress NodePort 방식으로 대체
- 외부 DNS 없음 → `/etc/hosts` 기반 내부 이름 해석
- 공인 IP 없음 → Self-signed 인증서로 HTTPS 구성
- GitLab 컨테이너 레지스트리 → 외부 DockerHub 대신 내부 레지스트리 사용

</details>

<details>
<summary><strong>🖥️ VMware 멀티 NIC 환경</strong></summary>

- VM당 NIC 2개 이상 구성 → kubelet이 잘못된 NIC IP를 node-ip로 등록하는 문제 발생
- 해결: `/etc/systemd/system/kubelet.service.d/20-node-ip.conf`에 node-ip 명시적 고정
- Control Plane: `ansible_host` 기준 IP 고정
- Worker: `ansible_default_ipv4.address` 기준 IP 고정

</details>

<details>
<summary><strong>🔐 Self-signed 인증서 환경</strong></summary>

- GitLab HTTPS → 공인 CA 인증서 없이 Self-signed 인증서 사용
- 모든 Worker 노드에 CA 인증서 배포 및 `update-ca-trust` 적용 필요
- GitLab Runner → `certsSecretName=gitlab-tls` 설정으로 인증서 신뢰 처리
- Kaniko 빌드 시 `--insecure`, `--skip-tls-verify` 옵션 적용

</details>

<details>
<summary><strong>⚡ 단일 Control Plane 구성</strong></summary>

- HA Control Plane 미구성 (단일 Control Plane)
- Control Plane 장애 시 클러스터 관리 불가 (신규 Pod 스케줄링 중단)
- 단, 기존 실행 중인 Pod는 Worker에서 계속 동작
- etcd 스냅샷 백업으로 데이터 보호

</details>

---

## 🔒 기술 제약

| 제약 항목 | 내용 | 대응 방법 |
|-----------|------|-----------|
| Kubernetes v1.30 고정 | pkgs.k8s.io 레포 버전 고정 | v1.30 pin 적용 |
| CRI-O v1.30 | K8s 버전과 동일 버전 유지 필요 | 동일 버전 설치 |
| Docker 런타임 제외 | K8s 1.24+ dockershim 제거 | CRI-O 전환 |
| NFS 단일 스토리지 | 스토리지 노드 장애 시 PV 접근 불가 | 독립 노드 분리 운영 |
| SELinux Permissive | Kubernetes CNI 동작을 위해 Enforcing 불가 | Permissive 모드 고정 |
| Swap 비활성화 | Kubernetes kubelet 동작 조건 | swapoff + fstab 제거 |
| Pod CIDR | 10.244.0.0/16 (Calico 기본값) | 노드 IP 대역과 분리 |
| Service CIDR | 10.96.0.0/12 (kubeadm 기본값) | kube-proxy 정상 동작 확인 필요 |

---

## 📌 제약이 설계에 미친 영향
```
온프레미스 환경
  → 클라우드 LB 없음 → Ingress NodePort 방식 채택
  → 공인 인증서 없음 → Self-signed TLS + CA 배포 자동화
  → 외부 레지스트리 없음 → GitLab 내장 컨테이너 레지스트리 활용

멀티 NIC 환경
  → kubelet node-ip 오등록 → 20-node-ip.conf 강제 고정

단일 Control Plane
  → HA 미구성 → etcd 자동 백업으로 보완
```

---

> 전체 아키텍처 → [Overall-Architecture](Overall-Architecture)  
> 기술 스택 선정 근거 → [Tech-Stack-Decision](Tech-Stack-Decision)