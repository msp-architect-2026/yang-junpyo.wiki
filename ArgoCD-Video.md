# 🎬 ArgoCD GitOps 자동 배포

<details>
<summary>📹 ArgoCD UI 접속 및 GitLab 레포 연동 확인</summary>
<br>

`12_argocd.yml` 플레이북으로 ArgoCD가 자동 설치되며 admin 비밀번호 리셋, NodePort 노출, GitLab 레포 등록까지 자동 구성됩니다.
GitLab 레포를 ArgoCD에 등록해두면 코드 변경을 자동 감지하여 클러스터 상태를 항상 Git과 동기화된 상태로 유지합니다.

<br>

| 운영 기능 | 내용 |
|---|---|
| GitOps 자동화 | Git 상태와 클러스터 상태를 자동으로 동기화 |
| 자동 감지 | GitLab 레포 변경사항을 주기적으로 감지하여 자동 Sync |
| 배포 이력 관리 | 배포 히스토리 및 롤백을 UI에서 직접 관리 가능 |
| 상태 가시성 | 애플리케이션 Healthy / Synced 상태를 UI에서 실시간 확인 |

<br>

| 확인 항목 | 내용 |
|---|---|
| ArgoCD UI 접속 | `http://192.168.0.120:30499` admin / password 로그인 확인 |
| GitLab 레포 연동 | Settings → Repositories → `infra-test` 레포 등록 상태 확인 |
| 애플리케이션 상태 | Applications → sample-app Healthy / Synced 상태 확인 |

<br>

> Ansible 플레이북 하나로 ArgoCD 설치부터 GitLab 레포 등록까지 자동 구성되어 별도 설정 없이 즉시 GitOps 기반 배포 자동화가 가능합니다.

<br>

[ArgoCD UI 접속 및 GitLab 레포 연동 확인.zip](https://github.com/user-attachments/files/25825282/ArgoCD.UI.GitLab.zip)

</details>

<details>
<summary>📹 values.yaml 수정 → ArgoCD 자동 감지 → Syncing → Healthy/Synced 확인</summary>
<br>

<!-- 영상 URL 삽입 -->

</details>