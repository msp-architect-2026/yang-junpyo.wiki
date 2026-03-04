<h1>RBAC Access Control</h1>

<h2>Kubernetes Role-Based Access Control (RBAC) 권한 관리 구조</h2>

<p>
본 페이지에서는 Kubernetes 클러스터에서 적용된
RBAC(Role Based Access Control) 기반 권한 관리 구조를 설명한다.
</p>

<p>
RBAC은 Kubernetes API 접근 권한을 제어하기 위한
핵심 보안 메커니즘이며,
사용자 및 서비스 계정에 필요한 최소 권한만 부여하는
Least Privilege 원칙을 기반으로 설계하였다.
</p>

<hr>

<h2>RBAC Architecture</h2>

<p>
Kubernetes RBAC 구조는 다음과 같은 구성 요소로 이루어진다.
</p>

<pre>
User / ServiceAccount
        ↓
Role / ClusterRole
        ↓
RoleBinding / ClusterRoleBinding
        ↓
Kubernetes API Access
</pre>

<ul>
<li><strong>User / ServiceAccount</strong> : Kubernetes API에 접근하는 주체</li>
<li><strong>Role</strong> : 특정 Namespace 내 권한 정의</li>
<li><strong>ClusterRole</strong> : 클러스터 전체 권한 정의</li>
<li><strong>RoleBinding</strong> : Role을 사용자 또는 서비스 계정에 연결</li>
<li><strong>ClusterRoleBinding</strong> : ClusterRole을 사용자 또는 서비스 계정에 연결</li>
</ul>

<hr>

<h2>Service Account 기반 접근 제어</h2>

<p>
Kubernetes 내부 서비스 및 자동화 작업은
ServiceAccount 기반 인증 구조를 사용한다.
</p>

<ul>
<li>Pod 실행 시 ServiceAccount 자동 연결</li>
<li>Kubernetes API 접근 시 ServiceAccount 인증 사용</li>
<li>필요 권한만 RoleBinding을 통해 부여</li>
</ul>

<p>
이를 통해 Pod 또는 CI 작업이
필요한 권한 범위 내에서만 Kubernetes 리소스에 접근하도록 구성하였다.
</p>

<hr>

<h2>Role / ClusterRole 권한 정의</h2>

<p>
권한 정의는 Role 또는 ClusterRole 리소스를 통해 관리된다.
</p>

<pre>
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: default
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "watch", "list"]
</pre>

<p>
위 예시는 특정 Namespace에서
Pod 조회 권한만 허용하는 Role 정의 예시이다.
</p>

<hr>

<h2>RoleBinding을 통한 권한 연결</h2>

<p>
RoleBinding은 Role을 특정 사용자 또는 ServiceAccount와 연결한다.
</p>

<pre>
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: default
subjects:
- kind: ServiceAccount
  name: default
  namespace: default
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
</pre>

<p>
이를 통해 ServiceAccount는
정의된 Role 권한 범위 내에서만 API를 사용할 수 있다.
</p>

<hr>

<h2>GitLab Runner RBAC 권한</h2>

<p>
GitLab Runner는 Kubernetes Executor를 사용하여
CI 작업을 Pod 형태로 실행한다.
</p>

<ul>
<li>GitLab Runner ServiceAccount 생성</li>
<li>Runner 전용 Role 또는 ClusterRole 정의</li>
<li>RoleBinding을 통해 Runner 권한 연결</li>
</ul>

<p>
Runner는 Kubernetes Job 실행에 필요한 최소 권한만
부여하도록 구성하였다.
</p>

<pre>
GitLab CI Pipeline
        ↓
GitLab Runner
        ↓
Kubernetes Pod 생성
        ↓
CI 작업 수행
</pre>

<hr>

<h2>RBAC 적용 효과</h2>

<ul>
<li>Kubernetes API 접근 권한 제한</li>
<li>Pod 및 서비스 계정 권한 분리</li>
<li>CI/CD 자동화 작업 권한 관리</li>
<li>권한 상승(Privilege Escalation) 방지</li>
</ul>

<p>
RBAC 정책을 통해 Kubernetes 클러스터 접근 권한을
명확하게 분리하고,
운영 환경에서의 보안성을 강화하였다.
</p>

<hr>

<h2>RBAC Security Summary</h2>

<p>
본 RBAC 구조는 다음과 같은 접근 제어 계층을 기반으로 한다.
</p>

<pre>
User / CI System
        ↓
ServiceAccount 인증
        ↓
Role / ClusterRole 권한 정의
        ↓
RoleBinding / ClusterRoleBinding 권한 연결
        ↓
Kubernetes API 접근 제어
</pre>

<p>
이를 통해 Kubernetes 클러스터에서
사용자, 서비스, 자동화 시스템의 권한을
안전하게 관리하도록 설계하였다.
</p>