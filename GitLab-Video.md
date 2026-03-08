# 🎬 GitLab CI/CD 파이프라인

<details>
<summary>📹 GitLab CE HTTPS 접속 및 Runner 등록 확인</summary>
<br>

`08_gitlab_server.yml`, `15_gitlab_https.yml`, `16_gitlab_runner_config.yml` 플레이북 실행으로 GitLab CE 컨테이너 기동, HTTPS 인증서 적용, Runner 등록까지 자동 구성됩니다.

<br>

| 운영 기능 | 내용 |
|---|---|
| HTTPS 자동 적용 | 자체서명 인증서 자동 생성 및 GitLab 컨테이너에 적용 |
| Runner 자동 등록 | Helm으로 gitlab-runner 배포 및 k8s/build/deploy 태그 자동 등록 |
| Kubernetes 실행 환경 | Runner가 Kubernetes Pod으로 CI/CD 잡을 실행 |
| Instance Runner | 프로젝트 공통 Runner로 모든 프로젝트에서 사용 가능 |

<br>

| 확인 항목 | 결과 |
|---|---|
| HTTPS 접속 | `https://192.168.0.112` 자체서명 인증서로 접속 확인 |
| infra-test 레포지토리 | GitLab UI에서 정상 접근 확인 |
| Runner 상태 | Instance 탭 Runner `Online / Idle` 상태 확인 |
| Runner 태그 | `k8s`, `build`, `deploy` 태그 자동 등록 확인 |

<br>

> Ansible 플레이북으로 GitLab CE 기동부터 HTTPS 설정, Runner 등록까지 완전 자동화되어 별도 설정 없이 즉시 CI/CD 파이프라인 운영이 가능합니다.

<br>

[GitLab CE HTTPS 접속 및 Runner 등록 확인.zip](https://github.com/user-attachments/files/25824847/GitLab.CE.HTTPS.Runner.zip)

</details>

<details>
<summary>📹 코드 Push → 파이프라인 트리거 → 빌드/배포 → sample-app 응답 확인</summary>
<br>

`main` 브랜치에 코드를 Push하는 순간 GitLab CI/CD가 자동으로 감지하여 빌드부터 배포까지 전 과정이 자동 실행됩니다.
개발자는 코드 변경만 하면 되고 빌드, 이미지 생성, 클러스터 배포까지 수동 개입 없이 자동으로 처리됩니다.

<br>

| 운영 기능 | 내용 |
|---|---|
| 자동 트리거 | main 브랜치 Push 즉시 파이프라인 자동 실행 |
| 컨테이너 빌드 자동화 | kaniko로 Docker 이미지 빌드 후 GitLab Registry(192.168.0.112:5050)에 자동 Push |
| 자동 배포 | Helm으로 Kubernetes 클러스터에 sample-app 자동 배포 |
| 무중단 배포 | `helm upgrade --install`로 기존 서비스 중단 없이 업데이트 |
| 배포 추적 | 커밋 SHA 기반 이미지 태그로 어떤 커밋이 배포됐는지 추적 가능 |

<br>

| 단계 | 내용 |
|---|---|
| Push | `app/index.html` 수정 후 Commit → main 브랜치 Push |
| build 잡 | kaniko로 Docker 이미지 빌드 → GitLab Registry Push |
| deploy 잡 | Helm으로 `sample-app` Kubernetes 배포 → `gitlab-runner` 네임스페이스 |
| 서비스 확인 | `http://192.168.0.120:30080` 접속 → "MSP Infrastructure Platform" 응답 확인 |
| Pod/Service 확인 | `kubectl get pods/svc -n gitlab-runner` → sample-app Running / NodePort 30080 확인 |

<br>

> 코드 변경 하나로 빌드부터 배포까지 완전 자동화되어 운영자의 수동 개입 없이 안정적인 배포 사이클이 유지됩니다.
> 커밋 단위로 이미지가 관리되어 문제 발생 시 이전 버전으로 즉시 롤백이 가능합니다.

<br>

[코드 Push → 파이프라인 트리거 → 빌드배포 → sample-app 응답 확인.zip](https://github.com/user-attachments/files/25825018/Push.sample-app.zip)

</details>