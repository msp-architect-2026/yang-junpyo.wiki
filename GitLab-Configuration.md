# GitLab 형상 관리

---

## 1️⃣ 개요

이 프로젝트의 형상 관리는 GitLab CE Self-hosted 기반으로 구성된다.  
인프라 코드 / 애플리케이션 코드 / 배포 이력을 단일 플랫폼에서 관리하며  
Git Push 한 번으로 빌드 → 배포까지 자동화된 CI/CD 파이프라인이 실행된다.

| 서비스 | 접속 주소 | 용도 |
|--------|-----------|------|
| GitLab CE | https://192.168.0.112 | 코드 저장소 / CI/CD / Registry |
| Container Registry | 192.168.0.112:5050 | Docker 이미지 저장 |
| ArgoCD | http://192.168.0.120:30499 | GitOps 기반 자동 배포 |
| sample-app | http://192.168.0.120:30080 | 배포 검증용 애플리케이션 |

> GitHub SaaS 대신 Self-hosted GitLab을 선택한 이유 —  
> 온프레미스 환경에서 인프라 코드를 외부에 올리지 않고  
> CI/CD + Container Registry를 단일 내부 플랫폼에서 완결하기 위해서다.

---

## 2️⃣ 구성 요소

| 구성 요소 | 역할 | 위치 |
|-----------|------|------|
| GitLab CE | 코드 저장소 / CI/CD / Registry | gitlab-server (192.168.0.112) |
| GitLab Runner | K8s Executor 기반 CI 실행 | k8s-control-1 |
| ArgoCD | GitOps 기반 자동 배포 | k8s-control-1 (NodePort 30499) |
| Ingress Controller | 클러스터 외부 트래픽 라우팅 | k8s-control-1 |
| Self-signed CA | HTTPS 인증서 / 전체 노드 배포 | gitlab-server → 전체 노드 |

---

## 3️⃣ 동작 흐름
```
[08_gitlab_server.yml]
   └─ gitlab-server
       ├─ Docker 설치
       ├─ GitLab CE 컨테이너 실행
       └─ gitlab.local 호스트명 / 포트 설정

[14_gitlab_cert.yml]
   └─ Worker 노드 전체 Self-signed CA 배포
       └─ update-ca-trust 적용

[15_gitlab_https.yml]
   └─ gitlab-https
       ├─ Self-signed 인증서 생성 (SAN 포함)
       ├─ gitlab.rb external_url HTTPS 설정
       └─ gitlab-ctl reconfigure

[12_argocd.yml]
   └─ argocd
       ├─ ArgoCD 배포 (stable manifests)
       ├─ NodePort 30499 설정
       ├─ admin 비밀번호 설정
       └─ GitLab repo 연동

[13_ingress_nginx.yml]
   └─ ingress-nginx
       └─ Nginx Ingress Controller 배포

[16_gitlab_runner_config.yml]
   └─ gitlab-runner-config
       └─ K8s Executor Runner 등록

Git Push 흐름
git push → GitLab CI 트리거
   │
   ├─ [build] Kaniko → Registry push
   └─ [deploy] Helm upgrade → ArgoCD Sync → sample-app :30080
```

---

아래는 각 구성 요소의 상세 설정이다.

<details>
<summary><strong>GitLab CE 배포 (Docker)</strong></summary>

GitLab CE를 Docker 컨테이너로 배포한다.  
gitlab-server(192.168.0.112) VM에서 단독으로 운영되며  
Code / CI/CD / Container Registry를 단일 컨테이너로 제공한다.
```yaml
- name: Run GitLab container
  shell: |
    docker rm -f gitlab || true
    docker run -d \
      --hostname gitlab.local \
      --name gitlab \
      --restart always \
      -p 80:80 \
      -p 443:443 \
      -p 2222:22 \
      -p 5050:5050 \
      -v /srv/gitlab/config:/etc/gitlab \
      -v /srv/gitlab/logs:/var/log/gitlab \
      -v /srv/gitlab/data:/var/opt/gitlab \
      gitlab/gitlab-ce:latest
```

**포트 구성**

| 포트 | 용도 |
|------|------|
| 80 | HTTP |
| 443 | HTTPS |
| 2222 | SSH Git |
| 5050 | Container Registry |

**볼륨 구성**

| 볼륨 | 용도 |
|------|------|
| /srv/gitlab/config | GitLab 설정 파일 |
| /srv/gitlab/logs | 로그 |
| /srv/gitlab/data | 데이터 (저장소 / DB) |

**운영 관점**  
`--restart always`로 설정해 서버 재부팅 시 자동으로 GitLab이 시작된다.  
볼륨이 호스트에 마운트되어 있어 컨테이너를 재생성해도 데이터가 보존된다.

</details>

<br>

<details>
<summary><strong>Self-signed 인증서 생성 및 HTTPS 구성</strong></summary>

공인 인증서 없이 Self-signed 인증서를 생성해 GitLab HTTPS를 구성한다.  
SAN(Subject Alternative Name)에 IP를 포함시켜 브라우저 인증서 오류를 방지했다.
```yaml
- name: Generate self-signed certificate with SAN
  command: >
    openssl req -x509 -nodes -days 365 -newkey rsa:2048
    -keyout /etc/gitlab/ssl/gitlab.local.key
    -out /etc/gitlab/ssl/gitlab.local.crt
    -subj "/CN={{ gitlab_ip }}"
    -addext "subjectAltName=IP:{{ gitlab_ip }}"
  args:
    creates: /etc/gitlab/ssl/gitlab.local.crt
```

**gitlab.rb HTTPS 설정**
```yaml
- name: Set GitLab external_url to HTTPS
  lineinfile:
    path: /srv/gitlab/config/gitlab.rb
    regexp: "^external_url"
    line: "external_url 'https://{{ gitlab_ip }}'"

- name: Set Registry external_url to HTTPS
  lineinfile:
    path: /srv/gitlab/config/gitlab.rb
    regexp: "^registry_external_url"
    line: "registry_external_url 'https://{{ gitlab_ip }}:5050'"
```

**운영 관점**  
`creates: /etc/gitlab/ssl/gitlab.local.crt`로 이미 인증서가 존재하면 재생성을 skip한다.  
인증서 갱신이 필요할 경우 파일을 삭제하고 Playbook을 재실행하면 자동 재생성된다.

</details>

<br>

<details>
<summary><strong>Worker 노드 CA 배포</strong></summary>

Self-signed 인증서를 모든 Worker 노드에 자동으로 배포한다.  
CA 배포 없이는 GitLab Runner / Kaniko / ArgoCD가 GitLab HTTPS에 접속할 때  
인증서 오류로 실패한다.
```yaml
- name: Copy GitLab certificate to worker nodes
  copy:
    src: /tmp/gitlab.local.crt
    dest: /etc/pki/ca-trust/source/anchors/gitlab.local.crt

- name: Update CA trust
  command: update-ca-trust
```

**대상 노드:** k8s-worker-1 / k8s-worker-2 / k8s-worker-3 / k8s-worker-4

**운영 관점**  
인증서가 변경될 경우 `14_gitlab_cert.yml`을 단독 실행하면  
전체 Worker 노드에 새 인증서가 자동 배포된다.  
수동으로 각 노드에 접속해 인증서를 복사할 필요가 없다.

</details>

<br>

<details>
<summary><strong>GitLab Runner 구성 (K8s Executor)</strong></summary>

GitLab Runner를 Kubernetes Executor로 구성한다.  
CI 작업이 트리거되면 Kubernetes Pod을 동적으로 생성해 빌드를 실행한다.
```yaml
- name: Upgrade GitLab Runner with tags and HTTPS
  command: >
    helm upgrade gitlab-runner gitlab/gitlab-runner
    -n gitlab-runner
    --set gitlabUrl=https://{{ gitlab_ip }}
    --set runnerToken={{ runner_token }}
    --set rbac.create=true
    --set runners.executor=kubernetes
    --set runners.privileged=true
    --set certsSecretName=gitlab-tls
    --set "runners.tags=k8s\,build\,deploy"
```

**Runner 설정**

| 항목 | 값 | 의미 |
|------|-----|------|
| executor | kubernetes | K8s Pod 기반 CI 실행 |
| privileged | true | Kaniko 컨테이너 빌드 허용 |
| certsSecretName | gitlab-tls | Self-signed 인증서 신뢰 |
| tags | k8s, build, deploy | Job 라우팅 태그 |

**운영 관점**  
`privileged=true`는 Kaniko가 컨테이너 이미지를 빌드하기 위해 필요하다.  
`certsSecretName=gitlab-tls`로 Self-signed 환경에서도 GitLab HTTPS 접속이 가능하다.

</details>

<br>

<details>
<summary><strong>CI/CD 파이프라인 (.gitlab-ci.yml)</strong></summary>

Git Push 한 번으로 빌드 → Registry Push → 배포까지 자동 실행된다.
```yaml
stages:
  - build
  - deploy

variables:
  IMAGE: 192.168.0.112:5050/root/infra-test

build:
  stage: build
  image:
    name: gcr.io/kaniko-project/executor:v1.23.0-debug
    entrypoint: [""]
  script:
    - mkdir -p /kaniko/.docker
    - echo "{\"auths\":{\"192.168.0.112:5050\":{\"username\":\"${CI_REGISTRY_USER}\",\"password\":\"${CI_REGISTRY_PASSWORD}\"}}}" > /kaniko/.docker/config.json
    - /kaniko/executor
        --context "${CI_PROJECT_DIR}/app"
        --dockerfile "${CI_PROJECT_DIR}/app/Dockerfile"
        --destination "${IMAGE}:${CI_COMMIT_SHORT_SHA}"
        --destination "${IMAGE}:latest"
        --insecure
        --skip-tls-verify

deploy:
  stage: deploy
  image: alpine/helm:3.14.0
  before_script:
    - mkdir -p ~/.kube
    - echo "$KUBECONFIG_CONTENT" | base64 -d > ~/.kube/config
  script:
    - helm upgrade --install sample-app app/helm/sample-app
        --set image.repository=${IMAGE}
        --set image.tag=${CI_COMMIT_SHORT_SHA}
  only:
    - main
```

**파이프라인 흐름**
```
git push origin main
   │
   ▼
[build stage]
Kaniko v1.23.0 빌드
   │  --insecure / --skip-tls-verify (Self-signed 환경)
   ▼
192.168.0.112:5050/root/infra-test:{SHA}
192.168.0.112:5050/root/infra-test:latest
   │
   ▼
[deploy stage] (main 브랜치만)
KUBECONFIG_CONTENT 자동 주입
helm upgrade --install sample-app
   │
   ▼
✅ sample-app :30080 배포 완료
```

**운영 관점**  
`only: main`으로 main 브랜치 push 시에만 배포가 실행된다.  
이미지 태그에 `CI_COMMIT_SHORT_SHA`를 사용해  
배포된 이미지가 어느 커밋에서 빌드됐는지 추적 가능하다.  
모든 배포 이력이 GitLab CI 로그로 자동 기록된다.

</details>

<br>

<details>
<summary><strong>ArgoCD GitOps 연동</strong></summary>

ArgoCD는 GitLab 저장소를 감시하다가 변경이 감지되면 자동으로 클러스터에 동기화한다.
```yaml
- name: Reset ArgoCD admin password
  shell: >
    kubectl -n argocd patch secret argocd-secret -p
    '{"stringData": {"admin.password": "$2a$10$rRyBsGSHK6.uc8fntPwVIuLVHgsAhAX7TcdrqW/RADU0uh7CaChLa", "admin.passwordMtime": "2026-01-01T00:00:00Z"}}'

- name: Login to ArgoCD
  shell: argocd login 192.168.0.120:30499 --username admin --password password --insecure
  changed_when: false

- name: Add GitLab repository to ArgoCD
  shell: |
    argocd repo add https://192.168.0.112/root/infra-test.git \
      --username root \
      --password {{ gitlab_token }} \
      --insecure-skip-server-verification
```

**ArgoCD 서비스 구성**

| 항목 | 값 |
|------|----|
| NodePort | 30499 |
| 관리자 계정 | admin / password |
| GitLab 연동 | https://192.168.0.112/root/infra-test.git |

**운영 관점**  
GitLab Token이 `group_vars/all.yml`에서 자동으로 주입된다.  
ArgoCD가 GitLab 저장소 변경을 감지해 자동 Sync하므로  
kubectl apply나 helm upgrade를 직접 실행할 필요가 없다.

</details>

<br>

<details>
<summary><strong>Ingress Controller 구성</strong></summary>

Nginx Ingress Controller를 배포해 클러스터 외부 트래픽을 내부 서비스로 라우팅한다.  
클라우드 LoadBalancer 없이 NodePort 방식으로 외부 접근을 가능하게 한다.
```yaml
- name: Install Nginx Ingress Controller if not exists
  command: >
    kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.12.1/deploy/static/provider/baremetal/deploy.yaml
  when: ns_check.rc != 0

- name: Wait for Ingress Controller pod to be ready
  command: kubectl wait --for=condition=ready pod -l app.kubernetes.io/component=controller -n ingress-nginx --timeout=300s
  when: ns_check.rc != 0
```

**운영 관점**  
`when: ns_check.rc != 0`으로 이미 배포된 경우 재설치를 skip한다.  
baremetal provider를 사용해 클라우드 환경 없이 온프레미스에서 동작한다.  
Ingress Controller가 Ready 상태가 될 때까지 자동으로 대기한다.

</details>

---

## 5️⃣ 운영 활용

- Git Push 한 번으로 빌드 → Registry Push → 배포 자동 완료
- main 브랜치만 배포 트리거 → 개발 브랜치 push는 빌드만 실행
- 배포 이미지에 커밋 SHA 태그 → 어느 커밋이 배포됐는지 추적 가능
- ArgoCD로 GitLab 저장소 변경 자동 감지 → 수동 배포 불필요
- 인증서 변경 시 `14_gitlab_cert.yml` 단독 실행 → 전체 노드 자동 배포
- Runner Token / GitLab Token 변경 시 Playbook 재실행으로 자동 반영

---

## 6️⃣ 해결한 문제

| 문제 | 기존 방식 | 도입 후 |
|------|-----------|---------|
| 수동 빌드 / 배포 | docker build / kubectl apply 직접 실행 | Git Push 한 번으로 자동 완료 |
| 인증서 수동 배포 | 각 노드에 직접 복사 | Playbook으로 전체 노드 자동 배포 |
| 배포 이력 추적 불가 | 누가 언제 배포했는지 모름 | GitLab CI 로그로 자동 기록 |
| 외부 SaaS 의존 | GitHub에 인프라 코드 노출 | Self-hosted로 완전 내부 관리 |
| 수동 GitOps | kubectl 직접 실행 | ArgoCD 자동 Sync |

---

> OS / 보안 정책 → [Security-Hardening](Security-Hardening)

---
# GitLab 형상 관리 페이지 맨 아래 추가
> 📹 실제 동작 증빙 → [Verification - GitLab CI/CD 파이프라인](Verification#4️⃣-gitlab-cicd-파이프라인) · [ArgoCD GitOps 자동 배포](Verification#6️⃣-argocd-gitops-자동-배포) · [Ingress 기반 외부 서비스 접근](Verification#7️⃣-ingress-기반-외부-서비스-접근)