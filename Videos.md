# Demo-Videos

> 플랫폼 전체 기능의 시연 영상 모음입니다. 각 항목을 클릭하면 세부 영상 페이지로 이동합니다.

<br>

<details>
<summary>🎬 1. PXE 부팅 · Kickstart 자동 OS 설치</summary>
<br>

VM 전원 ON부터 Rocky Linux 자동 설치, Kickstart 초기 구성까지 전체 흐름

> [[PXE-Video]]

</details>

<br><br>

<details>
<summary>🎬 2. Ansible 클러스터 자동화</summary>
<br>

install-platform.yml 통합 플레이북 실행 → 전체 노드 Ready 확인
etcd 백업, CNI Healthcheck, Service-CIDR Healthcheck 포함

> [[Ansible-Video]]

</details>

<br><br>

<details>
<summary>🎬 3. NFS 스토리지 자동 구성</summary>
<br>

NFS 서버 구성 → StorageClass / PVC 자동 생성 → Bound 상태 확인

> [[NFS-Video]]

</details>

<br><br>

<details>
<summary>🎬 4. GitLab CI/CD 파이프라인</summary>
<br>

코드 Push → 파이프라인 자동 트리거 → 빌드/배포 → sample-app 응답 확인
Nginx Ingress Controller 포함

> [[GitLab-Video]]

</details>

<br><br>

<details>
<summary>🎬 5. 모니터링 및 Slack 알림</summary>
<br>

Prometheus + Grafana + Alertmanager 구성 확인
PodCrashLooping / NodeHighMemoryUsage 장애 발생 → Slack 알림 확인

> [[Monitoring-Video]]

</details>

<br><br>

<details>
<summary>🎬 6. ArgoCD GitOps 자동 배포</summary>
<br>

values.yaml replicaCount 수정 커밋 → ArgoCD 자동 감지 → Syncing → Healthy/Synced 확인

> [[ArgoCD-Video]]

</details>

<br><br>

<details>
<summary>🎬 7. Self-Healing 자동 복구</summary>
<br>

CNI CrashLoop 자동복구, Service-CIDR 장애 복구, 워커 노드 재조인 자동화

> [[SelfHealing-Video]]

</details>