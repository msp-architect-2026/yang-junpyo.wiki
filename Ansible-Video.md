# 🎬 Ansible 클러스터 자동화

<details>
<summary>📹 install-platform.yml 통합 플레이북 실행</summary>
<br>

`ansible-playbook install-platform.yml` 명령어 하나로 01~16번 플레이북이 순차 실행되며 전체 인프라가 자동 구성됩니다.
<br>(영상 용량 관계로 플레이북 시작 및 최종 완료 구간만 편집하여 업로드)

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

통합 플레이북 실행 후 전체 노드 상태, CNI, Service-CIDR, etcd 백업까지 정상 구성 여부를 확인합니다.

<br>

<!-- 영상 URL 삽입 -->

</details>


<details>
<summary>📹 Ansible 단일 명령으로 전체 노드 동시 적용 확인</summary>
<br>

pxe-ansible 서버에서 명령어 하나로 전체 노드에 파일을 생성하고 각 노드에서 정상 적용 여부를 확인합니다.

<br>

<!-- 영상 URL 삽입 -->

</details>