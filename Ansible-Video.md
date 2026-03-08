# 🎬 Ansible 클러스터 자동화

<details>
<summary>📹 install-platform.yml 통합 플레이북 실행</summary>
<br>

`ansible-playbook install-platform.yml` 명령어 하나로 01~16번 플레이북이 순차 실행되며 전체 인프라가 자동 구성됩니다.
(영상 용량 관계로 플레이북 시작 및 최종 완료 구간만 편집하여 업로드)

<br>

| 운영 기능 | 내용 |
|---|---|
| 단일 명령 전체 자동화 | 명령어 하나로 OS 구성부터 GitOps까지 전체 인프라 자동 구축 |
| 멱등성 보장 | 이미 구성된 항목은 건너뛰고 변경된 항목만 재적용 |
| 순차 실행 | 의존성 순서에 맞게 01~16번 플레이북 자동 순차 실행 |
| 다중 노드 동시 적용 | Control, Worker, Storage, GitLab 7대 노드에 동시 구성 |

<br>

| 단계 | 플레이북 | 대상 노드 | 구성 내용 |
|---|---|---|---|
| 01 | prepare | 전체 노드 | SELinux permissive, swap 비활성화, 커널 모듈, sysctl, hostname 설정 |
| 02~03 | worker/control plane | Control + Worker | CRI-O v1.30, kubelet/kubeadm/kubectl v1.30 설치, kubeadm init |
| 04 | worker join | Worker 4대 | 클러스터 조인, Service-CIDR Healthcheck 자동 검증 |
| 05~07 | NFS | Storage + Control | NFS 서버 구성, nfs-client 설치, Dynamic Provisioner Helm 배포 |
| 08 | GitLab | gitlab-server | Docker GitLab CE 컨테이너 실행 |
| 14~15 | GitLab HTTPS | gitlab-server + Worker | 자체서명 인증서 생성, HTTPS 적용, CA 배포 |
| 11~11-1 | Monitoring | Control Plane | kube-prometheus-stack Helm 배포, Alert 룰 3개 적용 |
| 09~10 | Healthcheck / etcd | Control Plane | CNI CrashLoop 자동복구, etcd 스냅샷 백업 |
| 12 | ArgoCD | Control Plane | ArgoCD 설치, GitLab repo 등록 |
| 13 | Ingress | Control Plane | Nginx Ingress Controller 설치 |
| 16 | GitLab Runner | Control Plane | Runner Helm 배포, k8s/build/deploy 태그 등록 |

<br>

> 명령어 하나로 7대 노드 전체에 Kubernetes 클러스터, 스토리지, CI/CD, 모니터링, GitOps까지 완전 자동 구성됩니다.

<br>

https://github.com/user-attachments/assets/e2d3b32d-e154-4529-9e9b-5f448b85b63c

</details>

<details>
<summary>📹 클러스터 구성 결과 확인</summary>
<br>

통합 플레이북 실행 후 전체 노드 상태부터 각 구성 요소까지 정상 구성 여부를 한번에 확인합니다.

<br>

| 운영 기능 | 내용 |
|---|---|
| 클러스터 가시성 | 전체 노드 및 Pod 상태를 단일 명령으로 한눈에 확인 |
| 구성 요소 검증 | 모니터링, ArgoCD, Ingress, Runner 등 전체 스택 정상 기동 확인 |
| 스토리지 검증 | StorageClass 및 PVC Bound 상태로 스토리지 자동 구성 확인 |
| 백업 검증 | etcd 스냅샷 파일 생성으로 데이터 백업 자동화 확인 |

<br>

| 확인 항목 | 명령어 | 결과 |
|---|---|---|
| 전체 노드 Ready 상태 | `kubectl get nodes` | Control 1대 + Worker 4대 Ready 확인 |
| 전체 Pod 정상 기동 | `kubectl get pods -A` | 전체 네임스페이스 Pod Running 확인 |
| NFS StorageClass 생성 | `kubectl get storageclass` | `nfs-client` 기본 StorageClass 자동 생성 확인 |
| PVC Bound 상태 | `kubectl get pvc` | `auto-test-pvc` Bound 상태 확인 |
| 모니터링 스택 | `kubectl get pods -n monitoring` | Prometheus / Grafana / Alertmanager Pod Running 확인 |
| ArgoCD | `kubectl get pods -n argocd` | ArgoCD 전체 Pod Running 확인 |
| Ingress Controller | `kubectl get pods -n ingress-nginx` | Nginx Ingress Controller Pod Running 확인 |
| GitLab Runner | `kubectl get pods -n gitlab-runner` | Runner Pod Running 확인 |
| etcd 스냅샷 백업 | `ls /var/lib/etcd/` | 타임스탬프 기반 스냅샷 파일 자동 생성 확인 |

<br>

> 플레이북 한 번 실행으로 7대 노드 전체 구성 요소가 정상 기동됨을 증명합니다.

<br>

[클러스터 구성 결과 확인.zip](https://github.com/user-attachments/files/25824460/default.zip)

</details>

<details>
<summary>📹 Ansible 단일 명령으로 전체 노드 동시 적용 확인</summary>
<br>

pxe-ansible 서버에서 명령어 하나로 전체 워커 노드에 동시 적용되며, 각 노드에서 직접 결과를 확인합니다.

<br>

| 운영 기능 | 내용 |
|---|---|
| 동시 다중 노드 적용 | 단일 명령으로 전체 워커 노드에 동시 실행 |
| 확장성 | 노드 추가 시 인벤토리 등록만으로 동일하게 적용 |
| 운영 자동화 | 설정 변경, 패키지 배포, 파일 전송 등 모든 운영 작업 자동화 가능 |
| 일관성 보장 | 모든 노드에 동일한 설정이 적용되어 환경 불일치 방지 |

<br>

| 단계 | 명령어 | 설명 |
|---|---|---|
| 파일 생성 | `ansible k8s_workers -m file -a "path=/tmp/ansible-test.txt state=touch"` | pxe-ansible에서 워커 4대에 동시 파일 생성 |
| worker-1 확인 | `ssh yangpyo@192.168.0.118` → `ls -la /tmp/ansible-test.txt` | k8s-worker-1 파일 생성 확인 |
| worker-2 확인 | `ssh yangpyo@192.168.0.181` → `ls -la /tmp/ansible-test.txt` | k8s-worker-2 파일 생성 확인 |
| worker-3 확인 | `ssh yangpyo@192.168.0.166` → `ls -la /tmp/ansible-test.txt` | k8s-worker-3 파일 생성 확인 |
| worker-4 확인 | `ssh yangpyo@192.168.0.156` → `ls -la /tmp/ansible-test.txt` | k8s-worker-4 파일 생성 확인 |

<br>

> 단일 명령어로 전체 노드에 동시 적용되어 수동 반복 작업 없이 운영 자동화가 가능합니다.
> 설정 변경, 패키지 배포, 파일 전송 등 모든 운영 작업을 동일한 방식으로 확장 적용할 수 있습니다.

<br>

[Ansible 단일 명령으로 전체 노드 동시 적용 확인.zip](https://github.com/user-attachments/files/25824501/Ansible.zip)

</details>