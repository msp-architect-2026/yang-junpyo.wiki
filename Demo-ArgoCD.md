<details>
<summary>🚀 ArgoCD 자동 설치 및 접속 확인</summary>
<br>

Ansible이 ArgoCD를 Kubernetes 클러스터에 자동으로 설치하고 구성한다.
전체 컴포넌트가 Running 상태로 자동 배포되며 NodePort로 외부 접속이 가능하다.

<br><br>

<b>ArgoCD 전체 컴포넌트 Running 확인</b>
<br>

- `argocd-server` / `argocd-application-controller` / `argocd-repo-server` 전체 Running
  > `argocd-server NodePort 80:30499/TCP,443:32597/TCP` — 외부 접속 자동 구성

<img width="700" alt="ArgoCD 전체 컴포넌트 Running 확인" src="https://github.com/user-attachments/assets/62577b83-c381-4006-9792-81c9be52f96c" />

<br><br>

<b>ArgoCD UI 접속 확인</b>
<br>

- `http://192.168.0.120:30499` — ArgoCD 로그인 화면 접속 확인

<img width="700" alt="ArgoCD UI 접속 확인" src="https://github.com/user-attachments/assets/6f13cbe1-8ba0-4ce1-b2af-531e095f5713" />

</details>

<details>
<summary>🔗 GitLab Repository 연동 확인</summary>
</details>

<details>
<summary>📋 Application 생성 및 설정 확인</summary>
</details>

<details>
<summary>🔄 Auto-Sync 및 Self-Heal 활성화 확인</summary>
</details>

<details>
<summary>✅ [운영] Healthy / Synced 상태 확인</summary>
</details>

<details>
<summary>🧪 [운영] 코드 변경 후 자동 배포 반영 확인</summary>
</details>