<h1>🗂️ 7. Configuration & CI/CD Platform (GitLab)</h1>
<h2>GitLab 기반 인프라 형상관리 및 CI/CD 자동화 체계</h2>

<p>
본 장에서는 Kubernetes 기반 인프라 환경에서
GitLab을 중심으로 구성한 형상관리 및 CI/CD 자동화 플랫폼 구조를 설명한다.
</p>

<p>
목표는 단순 CI 실행이 아닌,
운영형 DevOps 플랫폼 구조를 설계하는 것이다.
</p>

<hr>

<h2>1️⃣ GitLab Platform Infrastructure</h2>

<ul>
  <li>Docker 기반 GitLab 서버 구축</li>
  <li>외부 접속 URL 설정</li>
  <li>관리자 계정 구성</li>
  <li>데이터 / 로그 / config 디렉토리 분리 (영속성 확보)</li>
</ul>

<p>
GitLab은 단순 코드 저장소가 아닌
CI/CD 플랫폼의 핵심 제어 서버로 동작한다.
</p>

<hr>

<h2>2️⃣ Infrastructure as Code Repository Architecture</h2>

<ul>
  <li>Ansible 전용 인프라 Repository 분리</li>
  <li>Role 기반 디렉토리 구조 설계</li>
  <li>inventory / vars 구조 명확화</li>
  <li>README 기반 구조 설명 체계</li>
</ul>

<p>
코드만으로 인프라 구조를 이해할 수 있도록 설계하여
재현성과 가독성을 확보하였다.
</p>

<hr>

<h2>3️⃣ Branch Strategy & Version Governance</h2>

<ul>
  <li>main / dev 브랜치 분리</li>
  <li>기능 단위 feature 브랜치 전략</li>
  <li>커밋 메시지 규칙 수립</li>
  <li>Merge Request 기반 병합 전략</li>
</ul>

<p>
운영 환경 안정성을 위해 main 브랜치는 보호되며,
dev 브랜치에서 검증 후 Merge 방식으로 관리한다.
</p>

<hr>

<h2>4️⃣ Version Control & Rollback Strategy</h2>

<ul>
  <li>커밋 단위 변경 이력 관리</li>
  <li>Git diff 기반 변경 검증</li>
  <li>특정 버전 롤백 테스트 수행</li>
</ul>

<p>
Git 기반 버전 관리 체계를 통해
인프라 변경 이력 추적 및 재현성을 확보하였다.
</p>

<hr>

<h2>5️⃣ Collaboration & Code Review Workflow</h2>

<ul>
  <li>Issue → Branch → Merge Request → Merge 흐름 확립</li>
  <li>MR 기반 코드 리뷰 체계</li>
  <li>이슈-커밋 연동 구조</li>
</ul>

<p>
운영형 인프라 코드 관리 체계를 통해
변경 사항을 투명하게 관리한다.
</p>

<hr>

<h2>6️⃣ GitLab Runner & Kubernetes Executor</h2>

<ul>
  <li>GitLab Runner 자동 설치</li>
  <li>Registration Token 자동 주입</li>
  <li>Kubernetes Executor 연동</li>
  <li>CI 테스트 파이프라인 실행 검증</li>
</ul>

<p>
Runner는 Kubernetes 클러스터와 연동되어
Job 실행 시 동적으로 Pod를 생성한다.
</p>

<p>
CI 실행 흐름:
코드 변경 → Runner 실행 → 빌드 Pod 생성 → 작업 수행 → 자동 정리
</p>

<hr>

<h2>7️⃣ Container Registry Integration</h2>

<ul>
  <li>GitLab Container Registry 활성화</li>
  <li>Private 이미지 Push</li>
  <li>imagePullSecret 자동 생성</li>
  <li>Kubernetes Deployment 연동</li>
</ul>

<p>
보안 기반 이미지 배포 구조를 구현하여
Private Registry 기반 운영 환경을 구성한다.
</p>

<hr>

<h2>8️⃣ CI 기반 Helm 자동 배포 전략</h2>

<ul>
  <li>Docker 이미지 Build</li>
  <li>Registry Push</li>
  <li>Helm upgrade 자동 실행</li>
  <li>배포 성공 여부 검증</li>
</ul>

<p>
CI 성공 시 자동으로 Kubernetes에 배포되는
Full CI/CD 파이프라인을 완성한다.
</p>

<p>
빌드 → Registry → Helm → Deployment 업데이트
구조로 동작한다.
</p>

<hr>

<h2>✅ CI/CD 전체 흐름 요약</h2>

<p>
개발자가 코드를 Push하면,
GitLab CI가 이미지를 빌드하고 Registry에 저장한다.
이후 Helm을 통해 Kubernetes에 자동 배포되며,
imagePullSecret을 통해 Private 이미지를 안전하게 가져온다.
</p>

<p>
본 구조는 형상관리, 자동화, 보안, 배포까지 포함한
운영형 DevOps 플랫폼 구조를 목표로 한다.
</p>