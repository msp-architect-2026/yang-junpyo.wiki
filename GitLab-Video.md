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

<!-- 영상 URL 삽입 -->

</details>