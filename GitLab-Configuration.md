<h1>GitLab Configuration Management</h1>

<h2>GitLab 기반 인프라 형상관리 및 DevOps 플랫폼</h2>

<p>
본 페이지에서는 Kubernetes 기반 인프라 환경에서 GitLab을 중심으로 구성한
형상관리(Configuration Management) 구조를 설명한다.
</p>

<p>
GitLab은 단순 코드 저장소가 아니라 인프라 코드 관리,
협업 프로세스, 변경 이력 관리, CI/CD 자동화를 통합적으로 수행하는
DevOps 플랫폼의 중심 역할을 수행한다.
</p>

<hr>

<h2>GitLab Platform Architecture</h2>

<p>
GitLab 서버는 Docker 기반으로 구축되었으며,
데이터 영속성과 안정적인 운영을 위해 다음과 같은 디렉토리 구조를 사용하였다.
</p>

<pre>
/srv/gitlab/config
/srv/gitlab/logs
/srv/gitlab/data
</pre>

<ul>
<li>Docker 기반 GitLab 서버 구축</li>
<li>외부 접속 URL 설정</li>
<li>관리자 계정 및 프로젝트 초기 구성</li>
<li>GitLab 데이터 및 설정 영속성 확보</li>
</ul>

<p>
이를 통해 GitLab 컨테이너 재시작 또는 업데이트 이후에도
설정 및 저장 데이터가 유지되도록 구성하였다.
</p>

<hr>

<h2>Infrastructure as Code Repository Structure</h2>

<p>
인프라 자동화를 위해 Infrastructure as Code 구조를 기반으로
GitLab Repository를 설계하였다.
</p>

<pre>
ansible-k8s/
 ├── inventory/
 ├── playbooks/
 ├── roles/
 ├── templates/
 └── vars/
</pre>

<ul>
<li>Ansible 기반 인프라 자동화 코드 관리</li>
<li>Role 기반 디렉토리 구조 설계</li>
<li>inventory 및 vars 구조 분리</li>
<li>README 기반 구조 설명 체계</li>
</ul>

<p>
이를 통해 코드만으로 인프라 구조를 이해할 수 있도록 설계하여
재현성과 가독성을 확보하였다.
</p>

<hr>

<h2>Branch Strategy</h2>

<p>
안정적인 인프라 코드 관리를 위해 다음과 같은 브랜치 전략을 적용하였다.
</p>

<ul>
<li><strong>main</strong> : 운영 환경 코드</li>
<li><strong>dev</strong> : 개발 환경 코드</li>
<li><strong>feature</strong> : 기능 단위 개발 브랜치</li>
</ul>

<p>
main 브랜치는 Protected Branch 정책을 적용하여
직접 Push를 제한하고 Merge Request를 통해서만 변경이 가능하도록 구성하였다.
</p>

<hr>

<h2>Version Management and Rollback</h2>

<p>
Git 기반 버전 관리 체계를 통해 인프라 변경 이력을 관리한다.
</p>

<ul>
<li>commit history 기반 변경 이력 추적</li>
<li>diff 기반 코드 변경 비교</li>
<li>특정 시점 버전 롤백 가능</li>
</ul>

<p>
이를 통해 인프라 변경 사항을 명확하게 관리하고
문제 발생 시 이전 상태로 복구할 수 있는 구조를 확보하였다.
</p>

<hr>

<h2>Collaboration Workflow</h2>

<p>
GitLab 기반 협업 프로세스는 다음과 같은 흐름으로 운영된다.
</p>

<pre>
Issue 생성
   ↓
Feature Branch 생성
   ↓
코드 수정 및 Commit
   ↓
Merge Request 생성
   ↓
Code Review
   ↓
main 브랜치 Merge
</pre>

<ul>
<li>Issue 기반 작업 관리</li>
<li>Merge Request 기반 코드 리뷰</li>
<li>이슈-커밋 연동 구조</li>
</ul>

<p>
모든 인프라 변경은 이슈 기반으로 관리되며,
코드 리뷰 승인 이후 main 브랜치에 병합된다.
</p>

<hr>

<h2>GitLab Runner Integration</h2>

<p>
GitLab Runner는 Kubernetes 클러스터와 연동되어
CI 작업을 자동으로 실행하도록 구성하였다.
</p>

<ul>
<li>GitLab Runner 설치 및 등록</li>
<li>Runner Registration Token 사용</li>
<li>Kubernetes Executor 구성</li>
<li>CI Pipeline 실행 검증</li>
</ul>

<p>
CI Job 실행 시 Runner는 Kubernetes 클러스터에서
동적으로 Pod를 생성하여 작업을 수행한다.
</p>

<pre>
GitLab CI Job
      ↓
GitLab Runner
      ↓
Kubernetes Pod 생성
      ↓
CI 작업 실행
      ↓
Pod 자동 종료
</pre>

<hr>

<h2>Container Registry Integration</h2>

<p>
GitLab Container Registry를 활용하여
컨테이너 이미지를 중앙에서 관리하도록 구성하였다.
</p>

<ul>
<li>Private Container Registry 사용</li>
<li>Docker Image Build 및 Push</li>
<li>Kubernetes imagePullSecret 구성</li>
<li>Deployment 이미지 Pull 검증</li>
</ul>

<p>
이를 통해 보안성이 높은 이미지 관리 및 배포 구조를 구축하였다.
</p>

<hr>

<h2>CI/CD Pipeline Integration</h2>

<p>
GitLab CI Pipeline을 통해 Kubernetes 자동 배포 구조를 구성하였다.
</p>

<pre>
Code Push
   ↓
GitLab CI Pipeline 실행
   ↓
Docker Image Build
   ↓
GitLab Container Registry Push
   ↓
Helm Upgrade 실행
   ↓
Kubernetes Deployment 업데이트
   ↓
새로운 Pod 생성
</pre>

<p>
CI 성공 시 새로운 컨테이너 이미지가 자동으로 Kubernetes 클러스터에 배포된다.
</p>

<hr>

<h2>Security and Operational Considerations</h2>

<ul>
<li>main 브랜치 보호 정책 적용</li>
<li>GitLab Runner RBAC 최소 권한 설정</li>
<li>Private Registry 접근 제어</li>
<li>imagePullSecret 기반 인증</li>
</ul>

<p>
이를 통해 GitLab 기반 DevOps 플랫폼을
운영 환경에서도 안정적으로 사용할 수 있도록 설계하였다.
</p>