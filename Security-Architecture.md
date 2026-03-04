<h1>Security Architecture</h1>

<h2>Kubernetes 기반 인프라 보안 정책 및 접근 제어 구조</h2>

<p>
본 페이지에서는 Kubernetes 기반 인프라 환경에서 적용된
보안 정책(Security Policy) 및 접근 제어 구조를 설명한다.
</p>

<p>
단순 네트워크 차단 수준이 아니라,
인프라 접근 제어, 컨테이너 이미지 보안, Git 기반 형상관리 보안 정책을 포함한
운영 환경 수준의 보안 아키텍처를 목표로 설계하였다.
</p>

<hr>

<h2>Kubernetes RBAC (Role Based Access Control)</h2>

<p>
Kubernetes 클러스터 접근 제어를 위해
RBAC 기반 권한 관리 체계를 적용하였다.
</p>

<ul>
<li>ServiceAccount 기반 인증</li>
<li>Role / ClusterRole 권한 정의</li>
<li>RoleBinding / ClusterRoleBinding 권한 연결</li>
</ul>

<p>
RBAC 정책을 통해 Kubernetes API 접근 권한을 제한하여
불필요한 권한 상승을 방지하도록 구성하였다.
</p>

<pre>
User / ServiceAccount
        ↓
Role / ClusterRole
        ↓
RoleBinding / ClusterRoleBinding
        ↓
Kubernetes API Access Control
</pre>

<hr>

<h2>GitLab Access Control</h2>

<p>
GitLab 기반 형상관리 환경에서는
코드 변경에 대한 보안 정책을 적용하였다.
</p>

<ul>
<li>Protected Branch 정책 적용</li>
<li>main 브랜치 직접 Push 제한</li>
<li>Merge Request 기반 변경 관리</li>
<li>코드 리뷰 승인 이후 병합</li>
</ul>

<p>
이를 통해 운영 환경 코드 변경이
검증되지 않은 상태로 적용되는 것을 방지하였다.
</p>

<hr>

<h2>Container Registry Security</h2>

<p>
컨테이너 이미지 배포 과정에서는
GitLab Container Registry 기반 보안 구조를 적용하였다.
</p>

<ul>
<li>Private Container Registry 사용</li>
<li>Docker Image Build 후 Registry Push</li>
<li>Kubernetes imagePullSecret 기반 인증</li>
</ul>

<pre>
Docker Image Build
        ↓
GitLab Container Registry
        ↓
Kubernetes imagePullSecret 인증
        ↓
Deployment Image Pull
</pre>

<p>
Private Registry를 사용하여
인증된 클러스터만 이미지를 Pull 할 수 있도록 구성하였다.
</p>

<hr>

<h2>Kubernetes Secret Management</h2>

<p>
민감한 정보는 Kubernetes Secret을 사용하여 관리하였다.
</p>

<ul>
<li>Container Registry 인증 정보</li>
<li>imagePullSecret 구성</li>
<li>Kubernetes Deployment 연동</li>
</ul>

<p>
이를 통해 비밀번호 및 인증 정보가
컨테이너 이미지 또는 코드에 직접 포함되지 않도록 구성하였다.
</p>

<hr>

<h2>Network Isolation</h2>

<p>
인프라 네트워크는 다음과 같이 분리하여 구성하였다.
</p>

<ul>
<li>Management Network : PXE / Ansible 관리 구간</li>
<li>Internal Network : Kubernetes Node 간 통신</li>
<li>External Network : 외부 접근 및 인터넷 통신</li>
</ul>

<p>
네트워크 영역을 분리하여
관리 트래픽과 클러스터 내부 트래픽을 분리하였다.
</p>

<hr>

<h2>GitLab Runner Security</h2>

<p>
GitLab Runner는 Kubernetes 클러스터와 연동되며
최소 권한 원칙(Least Privilege Principle)에 따라 구성하였다.
</p>

<ul>
<li>Kubernetes Executor 사용</li>
<li>CI Job 실행 시 Pod 동적 생성</li>
<li>Job 완료 후 Pod 자동 삭제</li>
</ul>

<p>
이를 통해 CI 작업이
클러스터 리소스를 안전하게 사용하도록 구성하였다.
</p>

<hr>

<h2>Security Architecture Summary</h2>

<p>
본 보안 구조는 다음과 같은 계층으로 구성된다.
</p>

<pre>
GitLab Access Control
        ↓
Infrastructure Configuration Management
        ↓
Container Registry Security
        ↓
Kubernetes RBAC Access Control
        ↓
Secret Management
        ↓
Network Isolation
</pre>

<p>
이를 통해 코드 관리, 컨테이너 배포, 클러스터 접근 제어까지
통합적인 보안 정책을 적용하였다.
</p>