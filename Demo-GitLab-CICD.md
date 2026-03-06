<details>
<summary>🐳 GitLab 서버 Docker 컨테이너 실행 확인</summary>
<br>

Ansible이 GitLab 서버에 Docker 컨테이너 기반 GitLab CE를 자동으로 설치하고 실행한다.
80 / 443 / 5050 / 2222 포트가 자동으로 구성되어 GitLab 서비스가 정상 동작한다.

<br><br>

<b>GitLab 컨테이너 실행 상태 확인</b>
<br>

- `sudo docker ps | grep gitlab` → `Up (healthy)` 확인
  > GitLab CE 컨테이너 정상 실행 중
  > `80/443` — GitLab Web / HTTPS, `5050` — Container Registry, `2222` — SSH 포트 자동 구성

<img width="700" alt="GitLab 컨테이너 실행 상태 확인" src="https://github.com/user-attachments/assets/442cf75e-3f9d-45d7-9869-3fddffc206b7" />

<br><br>

<b>GitLab 컨테이너 상태 상세 확인</b>
<br>

- `sudo docker inspect gitlab --format '{{.State.Status}}'` → `running` 확인
  > GitLab 컨테이너 정상 동작 중

<img width="700" alt="GitLab 컨테이너 상태 상세 확인" src="https://github.com/user-attachments/assets/4aa3cec6-a0eb-408f-8399-b7acf3c9046f" />

</details>

<details>
<summary>🔐 GitLab HTTPS 전환 및 SSL 인증서 확인</summary>
<br>

Ansible이 자체 서명 SSL 인증서를 자동으로 생성하고 GitLab HTTPS 전환을 자동으로 처리한다.
외부에서 HTTPS로 GitLab에 접근할 수 있는 보안 통신 환경이 자동으로 구성된다.

<br><br>

<b>SSL 인증서 자동 생성 확인</b>
<br>

- `sudo ls -la /etc/gitlab/ssl/` → `gitlab.local.crt` / `gitlab.local.key` 확인
  > 자체 서명 SSL 인증서 자동 생성 → HTTPS 통신 환경 구성 완료

<img width="700" alt="SSL 인증서 확인" src="https://github.com/user-attachments/assets/00065874-2b1f-49f6-8e3c-b9ca0cb055d0" />

<br><br>

<b>GitLab HTTPS 설정 확인</b>
<br>

- `external_url 'https://192.168.0.112'` → GitLab HTTPS 전환 확인
  > `registry_external_url 'https://192.168.0.112:5050'` → Container Registry HTTPS 연동 자동 설정

<img width="700" alt="GitLab HTTPS 설정 확인" src="https://github.com/user-attachments/assets/e2099d08-451a-404c-80a8-b2b8c5b4b37b" />

<br><br>

<b>HTTPS 접속 확인</b>
<br>

- `curl -k -I https://192.168.0.112` → `HTTP/2 302` 확인
  > HTTPS 정상 응답 → `/users/sign_in` 로그인 페이지로 리다이렉트
  > `strict-transport-security` 헤더 → HTTPS 강제 적용 확인

<img width="700" alt="HTTPS 접속 확인" src="https://github.com/user-attachments/assets/5d939443-978d-4b45-abfe-df45f2e0501c" />

</details>

<details>
<summary>🏃 GitLab Runner Kubernetes Executor 동작 확인</summary>
<br>

Ansible이 GitLab Runner를 Kubernetes Executor 방식으로 자동 설치한다.
CI/CD 파이프라인 실행 시 Kubernetes Pod로 Runner가 자동 생성되어 빌드 및 배포 작업을 처리한다.

<br><br>

<b>GitLab Runner Pod 상태 확인</b>
<br>

- `kubectl get pods -n gitlab-runner` → `Running` 확인
  > GitLab Runner Kubernetes Executor Pod 정상 기동
  > Kubernetes 클러스터 내에서 CI/CD 파이프라인 실행 가능 상태

<img width="700" alt="GitLab Runner Pod 상태 확인" src="https://github.com/user-attachments/assets/4550a778-109b-4319-86dc-7248d1fea458" />

<br><br>

<b>Runner 등록 상태 확인</b>
<br>

- `gitlab-runner list` → `Executor=kubernetes` / `URL=https://192.168.0.112` 확인
  > Kubernetes Executor로 GitLab 서버(`192.168.0.112`) HTTPS 연동 자동 등록 완료

<img width="700" alt="Runner 등록 상태 확인" src="https://github.com/user-attachments/assets/e76457d6-fe85-44b1-9c2d-89df9ba8e9b3" />

</details>

<details>
<summary>🏷️ Runner 태그 전략 확인 (k8s / build / deploy)</summary>
<br>

Ansible이 GitLab Runner 등록 시 태그 전략을 자동으로 설정한다.
`.gitlab-ci.yml` 파이프라인에서 태그 기반으로 Runner를 선택하여 빌드 및 배포 작업을 분리 실행한다.

<br><br>

<b>Runner 태그 설정 확인</b>
<br>

- `Tags` → `k8s` / `build` / `deploy` 태그 자동 설정 확인
  > `k8s` — Kubernetes 클러스터 내 실행 대상
  > `build` — Docker 이미지 빌드 작업 담당
  > `deploy` — Kubernetes 배포 작업 담당
- `Online` 상태 확인 → Runner 정상 동작 중
- `Runs untagged jobs` → 태그 미지정 Job도 실행 가능

<img width="1155" height="415" alt="image" src="https://github.com/user-attachments/assets/6ae87749-fc67-4387-906a-ccd7dd55136d" />

</details>

<details>
<summary>🐋 Container Registry HTTPS 연동 확인</summary>
<br>

Ansible이 GitLab Container Registry를 HTTPS로 자동 연동한다.
클러스터 노드에서 HTTPS 기반으로 Container Registry에 접근하여 이미지 Push / Pull이 가능한 환경이 자동으로 구성된다.

<br><br>

<b>GitLab 서버에서 Registry HTTPS 접속 확인</b>
<br>

- `curl -k -I https://192.168.0.112:5050/v2/` → `HTTP/1.1 401 Unauthorized` 확인
  > `401 Unauthorized` — Registry HTTPS 정상 응답 → 인증 요구 상태로 HTTPS 연동 완료
  > `Docker-Distribution-Api-Version: registry/2.0` → Container Registry API 정상 동작

<img width="700" alt="GitLab 서버 Registry HTTPS 접속 확인" src="https://github.com/user-attachments/assets/d73b75be-381a-4f23-a40b-80d3cbebc41a" />

<br><br>

<b>Control Plane에서 Registry HTTPS 접속 확인</b>
<br>

- `curl -k -I https://192.168.0.112:5050/v2/` → `HTTP/1.1 401 Unauthorized` 확인
  > 클러스터 노드에서 GitLab Container Registry HTTPS 접근 가능 확인
  > `Www-Authenticate: Bearer realm="https://192.168.0.112/jwt/auth"` → JWT 인증 방식 자동 설정

<img width="700" alt="Control Plane Registry HTTPS 접속 확인" src="https://github.com/user-attachments/assets/b7f51291-efe2-4284-b7fd-8e8a40945bd2" />

</details>

<details>
<summary>🔑 imagePullSecret 자동 생성 확인</summary>
<br>

Ansible이 GitLab Container Registry 접근을 위한 imagePullSecret을 자동으로 생성한다.
Kubernetes가 GitLab Registry에서 이미지를 Pull할 때 자동으로 인증 정보를 사용한다.

<br><br>

<b>imagePullSecret 생성 확인</b>
<br>

- `kubectl get secret -n gitlab-runner | grep registry` → `gitlab-registry-secret` 확인
  > `kubernetes.io/dockerconfigjson` 타입으로 Registry 인증 Secret 자동 생성

<img width="700" alt="imagePullSecret 생성 확인" src="https://github.com/user-attachments/assets/5473e56e-3c1a-4f58-916c-90e470545558" />

<br><br>

<b>imagePullSecret 상세 확인</b>
<br>

- `kubectl describe secret gitlab-registry-secret -n gitlab-runner` → Secret 상세 확인
  > `Type: kubernetes.io/dockerconfigjson` → Docker Registry 인증 정보 자동 주입
  > Pod 생성 시 GitLab Registry 이미지 자동 Pull 가능

<img width="700" alt="imagePullSecret 상세 확인" src="https://github.com/user-attachments/assets/1af6164c-c3d6-4238-9960-2ccbbfda88b2" />

</details>

<details>
<summary>⚙️ .gitlab-ci.yml 파이프라인 구성 확인</summary>
<br>

`.gitlab-ci.yml` 파이프라인은 `build` → `deploy` 2단계로 구성되며
Kaniko 기반 이미지 빌드 및 Helm 기반 Kubernetes 자동 배포를 처리한다.

<br><br>

<b>파이프라인 구성 확인</b>
<br>

- `stages: build → deploy` — 빌드 후 배포 순서로 자동 실행
  > `build` 단계 — Kaniko로 Docker 이미지 빌드 및 GitLab Registry Push
  > `deploy` 단계 — Helm으로 Kubernetes 자동 배포
- `tags: k8s / build` — build 단계 Runner 태그 지정
- `tags: k8s / deploy` — deploy 단계 Runner 태그 지정
- `only: main` — main 브랜치 Push 시에만 파이프라인 자동 실행
- `IMAGE: 192.168.0.112:5050/root/infra-test` — GitLab Registry 자동 연동

<img width="1042" height="862" alt="image" src="https://github.com/user-attachments/assets/6986ea1d-4bf9-440d-a957-2f3dec7e54b9" />


</details>

<details>
<summary>🔨 Docker 이미지 빌드 및 Registry Push 자동화</summary>
</details>

<details>
<summary>🚀 Helm 기반 Kubernetes 자동 배포</summary>
</details>

<details>
<summary>✅ 파이프라인 전체 흐름 실행 결과 확인</summary>
</details>

<details>
<summary>📁 [설계] 인프라 전용 Repository 구조 확인</summary>
</details>

<details>
<summary>🌿 [설계] 브랜치 전략 및 커밋 정책 확인</summary>
</details>