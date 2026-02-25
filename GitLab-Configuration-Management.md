<h1>🗂️ 7. Configuration & CI/CD Platform (GitLab)</h1>
<h2>GitLab 기반 인프라 형상관리 및 CI/CD 자동화 체계</h2>

<p>
본 장에서는 Kubernetes 기반 인프라 환경에서
GitLab을 중심으로 구성한 형상관리 및 CI/CD 자동화 플랫폼 구조를 설명한다.
</p>

<p>
목표는 단순 CI 실행이 아닌,
운영 환경에서 사용 가능한 DevOps 자동화 플랫폼을 설계하는 것이다.
</p>

<hr>

<h2>1️⃣ GitLab 플랫폼 구성</h2>

<ul>
  <li>Docker 기반 GitLab 서버 구축</li>
  <li>외부 접속 URL 설정</li>
  <li>관리자 계정 구성</li>
  <li>데이터 / 로그 / config 디렉토리 분리 (영속성 확보)</li>
</ul>

<p>
GitLab은 단순 코드 저장소가 아니라
CI/CD 자동화를 수행하는 중앙 제어 서버로 동작한다.
</p>

<hr>

<h2>2️⃣ 인프라 코드 저장소 구조 (Infrastructure as Code)</h2>

<ul>
  <li>Ansible 전용 인프라 Repository 분리</li>
  <li>Role 기반 디렉토리 구조 설계</li>
  <li>inventory / vars 구조 명확화</li>
  <li>README 기반 구조 설명 체계화</li>
</ul>

<p>
코드만으로 인프라 전체 구조를 이해할 수 있도록 설계하여
재현성과 가독성을 확보하였다.
</p>

<hr>

<h2>3️⃣ 브랜치 전략 및 버전 관리 (Branch Strategy)</h2>

<ul>
  <li>main / dev 브랜치 분리</li>
  <li>기능 단위 feature 브랜치 전략 정의</li>
  <li>커밋 메시지 규칙 수립</li>
  <li>Merge Request 기반 병합 전략</li>
</ul>

<p>
main 브랜치는 운영 안정성을 위해 보호되며,
dev 브랜치에서 충분한 검증 후 병합하는 구조로 설계하였다.
</p>

<hr>

<h2>4️⃣ 버전 관리 및 롤백 전략</h2>

<ul>
  <li>Git 기반 변경 이력 관리</li>
  <li>diff 기반 변경 내역 비교</li>
  <li>특정 시점 버전 롤백 테스트</li>
</ul>

<p>
버전 관리 체계를 통해 인프라 변경 이력을 명확히 추적하고,
이전 상태로 복구 가능한 구조를 확보하였다.
</p>

<hr>

<h2>5️⃣ 협업 및 코드 리뷰 프로세스</h2>

<ul>
  <li>Issue → Branch → Merge Request → Merge 흐름 확립</li>
  <li>MR 기반 코드 리뷰 체계</li>
  <li>이슈-커밋 연동 구조 적용</li>
</ul>

<p>
모든 인프라 변경은 이슈 기반으로 관리되며,
코드 리뷰 후 병합하는 운영형 협업 구조를 따른다.
</p>

<hr>

<h2>6️⃣ GitLab Runner 및 Kubernetes 연동</h2>

<ul>
  <li>GitLab Runner 자동 설치</li>
  <li>Registration Token 자동 주입</li>
  <li>Kubernetes Executor 설정</li>
  <li>CI 파이프라인 실행 검증</li>
</ul>

<p>
Runner는 Kubernetes와 연동되어
Job 실행 시 동적으로 Pod를 생성하고 작업 완료 후 자동 정리된다.
</p>

<p>
코드 변경 → CI 실행 → 빌드 Pod 생성 → 작업 수행 → 자동 종료
구조로 동작한다.
</p>

<hr>

<h2>7️⃣ Container Registry 연동 및 보안 배포 구조</h2>

<ul>
  <li>GitLab Container Registry 활성화</li>
  <li>Private 이미지 Push</li>
  <li>imagePullSecret 자동 생성</li>
  <li>Kubernetes Deployment 연동 테스트</li>
</ul>

<p>
Private Registry 기반 이미지 배포 구조를 구성하여
보안성을 확보하였다.
</p>

<hr>

<h2>8️⃣ CI 기반 Helm 자동 배포 전략</h2>

<ul>
  <li>Docker 이미지 Build</li>
  <li>Registry Push</li>
  <li>Helm upgrade 자동 실행</li>
  <li>배포 성공 여부 확인</li>
</ul>

<p>
CI 성공 시 자동으로 Kubernetes에 배포되는
Full CI/CD 파이프라인을 구성한다.
</p>

<p>
Build → Registry → Helm → Deployment 업데이트
흐름으로 동작한다.
</p>

<hr>

<h2>✅ 전체 CI/CD 흐름 요약</h2>

<p>
개발자가 코드를 Push하면 GitLab CI가 이미지를 빌드하고
Registry에 저장한다.
이후 Helm을 통해 Kubernetes에 자동 배포되며,
imagePullSecret을 통해 Private 이미지를 안전하게 가져온다.
</p>

<p>
본 구조는 형상관리, 자동화, 보안, 배포까지 포함한
운영형 DevOps 플랫폼 설계를 목표로 한다.
</p>