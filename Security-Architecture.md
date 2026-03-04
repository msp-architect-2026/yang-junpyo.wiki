<h1>보안 아키텍처 (Security Architecture)</h1>
<h2>Kubernetes 기반 인프라 보안 정책 및 접근 제어 구조</h2>
<p>
본 페이지에서는 Kubernetes 기반 인프라 환경에서 적용된
보안 정책 및 접근 제어 구조를 설명한다.
</p>
<p>
단순 네트워크 차단 수준이 아니라,
인프라 접근 제어, 컨테이너 이미지 보안, Git 기반 형상관리 보안 정책을 포함한
운영 환경 수준의 보안 아키텍처를 목표로 설계하였다.
</p>
<hr>

<h2>역할 기반 접근 제어 (RBAC)</h2>
<p>
Kubernetes 클러스터 접근 제어를 위해 역할 기반 권한 관리 체계를 적용하였다.
</p>
<ul>
<li>서비스 계정(ServiceAccount) 기반 인증</li>
<li>역할(Role / ClusterRole) 권한 정의</li>
<li>역할 바인딩(RoleBinding / ClusterRoleBinding) 권한 연결</li>
</ul>
<pre>
사용자 / 서비스 계정
        ↓
역할 / 클러스터 역할
        ↓
역할 바인딩
        ↓
Kubernetes API 접근 제어
</pre>
<hr>

<h2>GitLab 접근 제어</h2>
<p>
GitLab 기반 형상관리 환경에서 코드 변경에 대한 보안 정책을 적용하였다.
</p>
<ul>
<li>보호 브랜치(Protected Branch) 정책 적용</li>
<li>main 브랜치 직접 Push 제한</li>
<li>Merge Request 기반 변경 관리</li>
<li>코드 리뷰 승인 이후 병합</li>
</ul>
<hr>

<h2>컨테이너 레지스트리 보안</h2>
<p>
컨테이너 이미지 배포 과정에서 GitLab 프라이빗 레지스트리 기반 보안 구조를 적용하였다.
</p>
<ul>
<li>프라이빗 컨테이너 레지스트리 사용</li>
<li>이미지 빌드 후 레지스트리 Push</li>
<li>이미지 인증(imagePullSecret) 기반 접근 제어</li>
</ul>
<pre>
이미지 빌드
        ↓
GitLab 프라이빗 레지스트리
        ↓
imagePullSecret 인증
        ↓
Kubernetes 배포
</pre>
<hr>

<h2>민감 정보 관리 (Secret Management)</h2>
<p>
민감한 정보는 Kubernetes Secret을 사용하여 관리하였다.
</p>
<ul>
<li>컨테이너 레지스트리 인증 정보</li>
<li>imagePullSecret 구성</li>
<li>Kubernetes Deployment 연동</li>
</ul>
<p>
코드 또는 이미지에 인증 정보가 직접 포함되지 않도록 구성하였다.
</p>
<hr>

<h2>네트워크 분리 구조</h2>
<p>
인프라 네트워크는 다음과 같이 분리하여 구성하였다.
</p>
<ul>
<li>관리 네트워크 : PXE / Ansible 관리 구간</li>
<li>내부 네트워크 : Kubernetes 노드 간 통신</li>
<li>외부 네트워크 : 외부 접근 및 인터넷 통신</li>
</ul>
<hr>

<h2>GitLab Runner 보안</h2>
<p>
GitLab Runner는 최소 권한 원칙에 따라 구성하였다.
</p>
<ul>
<li>Kubernetes Executor 사용</li>
<li>CI 작업 실행 시 Pod 동적 생성</li>
<li>작업 완료 후 Pod 자동 삭제</li>
</ul>
<hr>

<h2>보안 구조 요약</h2>
<pre>
GitLab 접근 제어
        ↓
인프라 형상관리 보안
        ↓
컨테이너 레지스트리 보안
        ↓
Kubernetes RBAC 접근 제어
        ↓
민감 정보 관리
        ↓
네트워크 분리
</pre>