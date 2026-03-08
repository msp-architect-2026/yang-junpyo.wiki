# 🎬 Self-Healing 자동 복구

<details>
<summary>📹 CNI CrashLoop 자동복구</summary>
<br>

`09_healthcheck.yml` 플레이북으로 calico-node Pod 비정상 상태를 자동 감지하고 복구합니다.
수동으로 Pod 상태를 확인하고 삭제하는 작업 없이 플레이북 실행 하나로 CNI 장애를 자동 복구합니다.

<br>

| 운영 기능 | 내용 |
|---|---|
| 자동 감지 | calico-node Pod 비정상 상태 자동 감지 |
| 자동 복구 | 비정상 Pod 자동 삭제 후 DaemonSet rollout 대기 |
| 운영 연속성 | CNI 장애 시 클러스터 네트워크 통신 자동 복구 |
| 장애 최소화 | 수동 개입 없이 즉시 복구되어 서비스 중단 시간 최소화 |

<br>

| 단계 | 명령어 | 내용 |
|---|---|---|
| Pod 상태 확인 | `kubectl -n kube-system get pods -l k8s-app=calico-node` | calico-node 전체 Pod 상태 확인 |
| Pod 강제 삭제 | `kubectl -n kube-system delete pod [pod-name]` | calico-node Pod 하나 강제 삭제로 장애 유발 |
| 비정상 상태 확인 | `kubectl -n kube-system get pods -l k8s-app=calico-node` | 삭제 후 비정상 상태 확인 |
| 자동복구 실행 | `ansible-playbook ~/ansible-k8s/playbooks/09_healthcheck.yml` | 플레이북으로 자동 감지 및 복구 실행 |
| 복구 확인 | `kubectl -n kube-system get pods -l k8s-app=calico-node` | 전체 Pod Running 상태 복구 확인 |

<br>

> CNI 장애 발생 시 Ansible 플레이북 하나로 자동 복구되어 수동 개입 없이 클러스터 네트워크가 정상화됩니다.
> 운영 중 calico-node 장애로 인한 Pod 간 통신 단절을 즉시 복구하여 서비스 연속성을 보장합니다.

<br>

[CNI CrashLoop 자동복구.zip](https://github.com/user-attachments/files/25825871/CNI.CrashLoop.zip)

</details>

<details>
<summary>📹 Service-CIDR 장애 자동복구</summary>
<br>

`04_worker_join.yml` 플레이북 실행 후 `service-cidr-healthcheck`가 자동으로 실행되며 Service CIDR 접근 가능 여부를 자동 검증합니다.
접근 불가 시 kube-proxy를 자동 재시작하고 재검증까지 자동으로 처리되어 수동 개입 없이 복구됩니다.

<br>

| 운영 기능 | 내용 |
|---|---|
| 자동 검증 | 워커 조인 후 Service CIDR 접근 가능 여부 자동 테스트 |
| 자동 복구 | 접근 불가 시 kube-proxy 자동 재시작 후 재검증 |
| 운영 연속성 | Service CIDR 장애로 인한 Pod 간 서비스 통신 단절 자동 복구 |
| 이중 검증 | 1차 실패 시 kube-proxy 재시작 후 2차 검증까지 자동 수행 |

<br>

| 단계 | 내용 |
|---|---|
| 플레이북 실행 | `ansible-playbook ~/ansible-k8s/playbooks/04_worker_join.yml` |
| 테스트 Pod 생성 | `svc-check` Pod 자동 생성 후 `10.96.0.1:443/readyz` 접근 테스트 |
| 장애 감지 | 접근 불가 시 kube-proxy 자동 재시작 |
| 재검증 | 재시작 후 Service CIDR 재접근 테스트 자동 수행 |
| 정상 확인 | 검증 통과 후 `svc-check` Pod 자동 정리 |

<br>

> Service CIDR 장애 발생 시 수동 개입 없이 자동 감지 및 복구되어 Kubernetes 서비스 네트워크 안정성이 보장됩니다.

<br>

[Service-CIDR 장애 자동복구.zip](https://github.com/user-attachments/files/25825951/Service-CIDR.zip)

</details>

<details>
<summary>📹 Worker 노드 재조인 자동화</summary>
<br>

`99_reset_recovery.yml` 플레이북으로 클러스터에서 제거된 워커 노드를 자동으로 reset하고 재조인합니다.
장애로 인해 노드가 클러스터에서 이탈하더라도 플레이북 하나로 완전한 상태로 복구되어 수동 복구 작업이 필요 없습니다.

<br>

| 운영 기능 | 내용 |
|---|---|
| 자동 Reset | kubeadm reset으로 노드 초기화 및 이전 클러스터 설정 자동 제거 |
| 자동 재조인 | 새 토큰 발급 후 클러스터 자동 재조인 |
| 상태 복구 | 재조인 후 Ready 상태까지 자동 검증 |
| 운영 연속성 | 노드 이탈로 인한 워크로드 감소를 최소 시간 내에 복구 |
| 확장 적용 | 동일한 플레이북으로 여러 노드 동시 복구 가능 |

<br>

| 단계 | 내용 |
|---|---|
| 노드 제거 | `kubectl drain` → `kubectl delete node k8s-worker-4` 로 클러스터에서 제거 |
| 제거 확인 | `kubectl get nodes` → worker-4 없는 상태 확인 |
| 재조인 실행 | `ansible-playbook ~/ansible-k8s/playbooks/99_reset_recovery.yml` |
| 자동 reset | kubeadm reset으로 노드 초기화 및 NFS 마운트 해제 |
| Ready 확인 | `kubectl get nodes` → k8s-worker-4 Ready 상태 복구 확인 |

<br>

> 노드 장애 발생 시 Ansible 플레이북 하나로 reset부터 재조인, Ready 상태까지 완전 자동 복구되어 수동 복구 작업 없이 클러스터 운영이 유지됩니다.

<br>

[Worker 노드 재조인 자동화.zip](https://github.com/user-attachments/files/25826094/Worker.zip)

</details>