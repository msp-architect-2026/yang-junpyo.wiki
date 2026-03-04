<h1>Secret Management Strategy</h1>

<h2>Kubernetes Secret 기반 인증 정보 및 민감 데이터 관리 전략</h2>

<p>
본 페이지에서는 Kubernetes 클러스터 환경에서 사용되는
Secret 관리 전략을 설명한다.
</p>

<p>
Secret은 비밀번호, 토큰, 인증 정보와 같은
민감 데이터를 안전하게 저장하고 사용하는 Kubernetes 리소스이다.
본 인프라 환경에서는 컨테이너 이미지 인증과
CI/CD 배포 과정에서 필요한 보안 정보를 관리하기 위해
Kubernetes Secret을 활용하였다.
</p>

<hr>

<h2>Kubernetes Secret 개요</h2>

<p>
Kubernetes Secret은 민감한 데이터를
Base64 인코딩 형태로 저장하는 리소스이다.
</p>

<ul>
<li>비밀번호</li>
<li>API Token</li>
<li>Container Registry 인증 정보</li>
<li>서비스 계정 인증 정보</li>
</ul>

<p>
Secret은 Pod 환경 변수 또는
파일 형태로 컨테이너 내부에 전달될 수 있다.
</p>

<hr>

<h2>Secret Architecture</h2>

<p>
Secret을 사용하는 기본 구조는 다음과 같다.
</p>

<pre>
Secret Resource
      ↓
Pod / Deployment
      ↓
Container Runtime
      ↓
Application Access
</pre>

<p>
Pod는 Kubernetes API를 통해 Secret을 참조하며,
컨테이너 내부에서는 환경 변수 또는 파일로 사용할 수 있다.
</p>

<hr>

<h2>Container Registry 인증 관리</h2>

<p>
컨테이너 이미지는 GitLab Container Registry에 저장되며,
Kubernetes 클러스터는 인증을 통해 이미지를 Pull한다.
</p>

<p>
이를 위해 imagePullSecret을 사용하였다.
</p>

<pre>
kubectl create secret docker-registry gitlab-registry-secret \
  --docker-server=registry.gitlab.com \
  --docker-username=USERNAME \
  --docker-password=PASSWORD
</pre>

<p>
생성된 Secret은 Deployment에서 다음과 같이 사용된다.
</p>

<pre>
spec:
  imagePullSecrets:
  - name: gitlab-registry-secret
</pre>

<p>
이를 통해 Kubernetes 노드가 Private Registry에서
컨테이너 이미지를 안전하게 Pull할 수 있도록 구성하였다.
</p>

<hr>

<h2>Secret 전달 방식</h2>

<p>
Secret은 두 가지 방식으로 Pod에 전달할 수 있다.
</p>

<h3>Environment Variable 방식</h3>

<pre>
env:
- name: DB_PASSWORD
  valueFrom:
    secretKeyRef:
      name: db-secret
      key: password
</pre>

<h3>Volume Mount 방식</h3>

<pre>
volumes:
- name: secret-volume
  secret:
    secretName: db-secret
</pre>

<p>
Volume 방식은 Secret 데이터를
파일 형태로 컨테이너 내부에 제공한다.
</p>

<hr>

<h2>Secret 보안 관리 원칙</h2>

<ul>
<li>민감 정보는 Git Repository에 저장하지 않음</li>
<li>Secret은 Kubernetes 리소스로 별도 관리</li>
<li>필요한 Pod에만 Secret 접근 허용</li>
<li>ServiceAccount 권한을 통해 접근 제어</li>
</ul>

<p>
이를 통해 인증 정보가 코드 또는 컨테이너 이미지에
직접 포함되는 것을 방지하였다.
</p>

<hr>

<h2>Secret Lifecycle Management</h2>

<p>
Secret은 다음과 같은 생명주기 관리 전략을 따른다.
</p>

<ul>
<li>Secret 생성</li>
<li>Kubernetes 리소스 참조</li>
<li>Pod 실행 시 Secret 전달</li>
<li>Pod 종료 시 자동 제거</li>
</ul>

<p>
Secret 자체는 Kubernetes etcd에 저장되며,
Pod 실행 시 필요한 시점에만 사용된다.
</p>

<hr>

<h2>Secret Management Summary</h2>

<p>
본 인프라 환경에서는 다음과 같은 Secret 관리 구조를 사용한다.
</p>

<pre>
GitLab Container Registry
        ↓
Kubernetes Secret (imagePullSecret)
        ↓
Deployment / Pod
        ↓
Container Image Pull
</pre>

<p>
이를 통해 민감한 인증 정보를 안전하게 관리하고,
CI/CD 및 Kubernetes 배포 과정에서
보안성을 유지하도록 설계하였다.
</p>