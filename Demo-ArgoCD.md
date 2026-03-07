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
<br>

ArgoCD가 GitLab Repository와 정상적으로 연동되는지 확인한다.  
Repository 연결 시 Personal Access Token을 사용하여 인증하며,
Self-Signed TLS 환경을 고려하여 Skip server verification 옵션을 적용하였다.

<br><br>

<b>GitLab Repository 연결 상태 확인</b>
<br>

- `infra-test.git` Repository 정상 등록
- `Connection Status : Successful` — ArgoCD에서 Git Repository 접근 가능 상태

<img width="700" alt="GitLab Repository 연결 확인" src="https://github.com/user-attachments/assets/714d6e4b-3313-4369-87a6-db49e89ba0fc" />

</details>

<details>
<summary>📋 Application 생성 및 설정 확인</summary>

### 증빙 1️⃣ ArgoCD Application 생성 확인

ArgoCD 대시보드에서 Git Repository 기반의 Application을 생성하였다.  
Application 생성 시 Git Repository와 Kubernetes 클러스터를 연결하기 위해 다음과 같은 설정을 적용하였다.

- **Repository** : `https://192.168.0.112/root/infra-test.git`
- **Target Revision** : `main`
- **Path** : `app/helm/sample-app`
- **Cluster** : `in-cluster`
- **Namespace** : `sample-app`

이를 통해 Git Repository에 정의된 Helm Chart를 기반으로 Kubernetes 리소스를 자동으로 배포하도록 구성하였다.

<img width="750" alt="ArgoCD Application 생성 확인" src="https://github.com/user-attachments/assets/5e74da0f-c4d3-420f-9e0a-a1242df32c4b" />

---

### 증빙 2️⃣ Application 상세 및 Resource Tree 확인

Application 생성 후 ArgoCD의 Application 상세 화면에서 배포 상태를 확인하였다.  
ArgoCD는 Git Repository의 설정을 기반으로 Kubernetes 리소스를 자동으로 생성하며,  
Resource Tree를 통해 다음과 같은 리소스 구성을 확인할 수 있다.

- **Service**
- **Deployment**
- **ReplicaSet**
- **Pod**

이를 통해 Git Repository → Kubernetes 클러스터로 이어지는 **GitOps 기반 배포 흐름**이 정상적으로 동작함을 확인하였다.

<img width="750" alt="Application Resource Tree 확인" src="https://github.com/user-attachments/assets/7601b633-fbd7-4c89-815e-51cd95291546" />

</details>

<details>
<summary>🔄 Auto-Sync 및 Self-Heal 활성화 확인</summary>

### 증빙 1️⃣ Auto-Sync 및 Self-Heal 설정 확인

ArgoCD Application 설정에서 **Auto-Sync 정책을 활성화**하였다.  
이를 통해 Git Repository의 변경사항이 발생하면 **수동 개입 없이 자동으로 Kubernetes 클러스터에 반영**되도록 구성하였다.

또한 다음 옵션을 함께 활성화하였다.

- **Auto-Sync** : Git 변경 사항 자동 배포  
- **Prune Resources** : Git에서 삭제된 리소스 자동 제거  
- **Self-Heal** : 클러스터 리소스 변경 시 자동 복구  

<img width="750" alt="Auto Sync 및 Self Heal 설정" src="https://github.com/user-attachments/assets/1067d8e3-ed4d-4663-a94f-d6834f8f08af" />

---

### 증빙 2️⃣ Auto-Sync 동작 결과 확인

Application Sync 상태 화면을 통해 **자동 Sync 정책에 의해 배포 작업이 수행된 것**을 확인하였다.

다음 정보가 확인된다.

- **Operation** : Sync  
- **Phase** : Succeeded  
- **Initiated By** : automated sync policy  

이를 통해 Git Repository 변경 → Kubernetes 클러스터 반영까지의 **GitOps 자동 배포 흐름**이 정상적으로 동작함을 확인하였다.

<img width="750" alt="Auto Sync 결과 확인" src="https://github.com/user-attachments/assets/29ceb382-04a0-4531-9234-678aa82e0650" />

</details>

<details>
<summary>✅ [운영] Healthy / Synced 상태 확인</summary>
</details>

<details>
<summary>🧪 [운영] 코드 변경 후 자동 배포 반영 확인</summary>
</details>