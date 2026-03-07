<details>
<summary>🚀 ArgoCD 자동 설치 및 접속 확인</summary>
<br>

Ansible이 ArgoCD를 Kubernetes 클러스터에 자동으로 설치하고 구성한다.
전체 컴포넌트가 Running 상태로 자동 배포되며 NodePort로 외부 접속이 가능하다.

<br><br>

<b>ArgoCD 전체 컴포넌트 Running 확인</b>
<br>

- `argocd-server` / `argocd-application-controller` / `argocd-repo-server` 전체 Running
  > `argocd-server NodePort 80:30499/TCP, 443:32597/TCP` — 외부 접속 자동 구성

<img width="700" alt="ArgoCD 전체 컴포넌트 Running 확인" src="https://github.com/user-attachments/assets/62577b83-c381-4006-9792-81c9be52f96c" />

<br><br>

<b>ArgoCD UI 접속 확인</b>
<br>

- `http://192.168.0.120:30499` — ArgoCD 로그인 화면 접속 확인

<img width="700" alt="ArgoCD UI 접속 확인" src="https://github.com/user-attachments/assets/6f13cbe1-8ba0-4ce1-b2af-531e095f5713" />

</details>

<details>
<summary>🔗 GitLab Repository 연동 확인</summary>
<br>

Ansible이 ArgoCD CLI를 자동 설치하고 GitLab Repository를 자동으로 등록한다.
자체 서명 인증서(HTTPS) 환경에서도 `--insecure-skip-server-verification` 옵션으로 자동 연동된다.

<br><br>

<b>GitLab Repository Connection Successful 확인</b>
<br>

- `https://192.168.0.112/root/infra-test.git` — GitLab Repository 자동 등록
  > `--insecure-skip-server-verification` — 자체 서명 인증서 환경 자동 처리
  > `Connection Status: Successful` — ArgoCD Repository 연결 정상 확인

<img width="700" alt="GitLab Repository Successful 확인" src="https://github.com/user-attachments/assets/714d6e4b-3313-4369-87a6-db49e89ba0fc" />

</details>

<details>
<summary>📋 Application 생성 및 설정 확인</summary>
<br>

Ansible이 ArgoCD Application을 자동으로 생성하고 GitLab Repository와 Kubernetes 클러스터를 연결한다.
Git Repository에 정의된 Helm Chart를 기반으로 Kubernetes 리소스가 자동 배포된다.

<br><br>

<b>ArgoCD Application 생성 확인</b>
<br>

- Repository: `https://192.168.0.112/root/infra-test.git` / Target Revision: `main`
  > Path: `app/helm/sample-app` — Helm Chart 경로 자동 설정
  > Cluster: `in-cluster` / Namespace: `sample-app` — 배포 대상 자동 구성

<img width="700" alt="ArgoCD Application 생성 확인" src="https://github.com/user-attachments/assets/5e74da0f-c4d3-420f-9e0a-a1242df32c4b" />

<br><br>

<b>Application Resource Tree 확인</b>
<br>

- Git Repository 기반으로 Kubernetes 리소스 자동 생성
  > `Service` / `Deployment` / `ReplicaSet` / `Pod` — 전체 리소스 자동 구성

<img width="700" alt="Application Resource Tree 확인" src="https://github.com/user-attachments/assets/7601b633-fbd7-4c89-815e-51cd95291546" />

</details>

<details>
<summary>🔄 Auto-Sync 및 Self-Heal 활성화 확인</summary>
<br>

Ansible이 ArgoCD Auto-Sync 정책을 자동으로 활성화한다.
Git Repository 변경사항이 수동 개입 없이 Kubernetes 클러스터에 자동 반영된다.

<br><br>

<b>Auto-Sync 및 Self-Heal 설정 확인</b>
<br>

- `Auto-Sync` — Git 변경사항 자동 감지 및 배포
  > `Prune Resources` — Git에서 삭제된 리소스 자동 제거
  > `Self-Heal` — 클러스터 리소스 변경 시 자동 복구

<img width="700" alt="Auto-Sync 및 Self-Heal 설정 확인" src="https://github.com/user-attachments/assets/1067d8e3-ed4d-4663-a94f-d6834f8f08af" />

<br><br>

<b>Auto-Sync 동작 결과 확인</b>
<br>

- `Operation: Sync` / `Phase: Succeeded` — 자동 Sync 정책에 의한 배포 성공
  > `Initiated By: automated sync policy` — 수동 개입 없이 자동 배포 완료

<img width="700" alt="Auto-Sync 동작 결과 확인" src="https://github.com/user-attachments/assets/29ceb382-04a0-4531-9234-678aa82e0650" />

</details>

<details>
<summary>✅ [운영] Healthy / Synced 상태 확인</summary>
<br>

ArgoCD가 GitLab Repository의 최신 상태를 자동으로 감지하고
Kubernetes 클러스터와 동기화하여 Healthy / Synced 상태를 유지한다.

<br><br>

<b>sample-app Healthy / Synced 상태 확인</b>
<br>

- `APP HEALTH: Healthy` — 전체 리소스 정상 동작 확인
  > `SYNC STATUS: Synced to HEAD (55b14fb)` — GitLab 최신 커밋과 동기화 완료
  > `Auto sync is enabled` — 자동 동기화 정책 활성화 확인
  > `Sync OK` — Service / Deployment 전체 리소스 정상 배포 확인

<img width="700" alt="sample-app Healthy Synced 상태 확인" src="https://github.com/user-attachments/assets/d8d8e8c1-7a5c-4eb5-9641-8d4ace9e6701" />

</details>

<details>
<summary>🧪 [운영] 코드 변경 후 자동 배포 반영 확인</summary>
<br>

GitLab Repository에 코드 변경이 발생하면 ArgoCD가 자동으로 감지하여
수동 개입 없이 Kubernetes 클러스터에 자동 배포한다.

<br><br>

<b>values.yaml replicaCount 변경 확인</b>
<br>

- GitLab에서 `replicaCount: 1` → `replicaCount: 2` 변경 커밋
  > ArgoCD Auto-Sync 정책에 의해 변경사항 자동 감지 및 배포 반영

<img width="700" alt="values.yaml replicaCount 변경 확인" src="https://github.com/user-attachments/assets/7cbc9362-9942-4258-93ee-f26d4f859850" />

</details>