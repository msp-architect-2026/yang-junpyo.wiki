<h1>🧠 Design Planning & Architectural Decision</h1>

<p>
본 문서는 Infrastructure Automation Platform의 설계 기획 단계에서 정의한 핵심 의사결정 사항을 정리한 문서이다.
</p>

<p>
구현 방법이 아닌,<br>
왜 이러한 구조와 기술을 선택했는지에 대한 설계 관점의 기록을 다룬다.
</p>

<hr>

<h2>1️⃣ 프로젝트 목표 정의</h2>

<p>
본 프로젝트의 목표는 다음과 같이 정의한다.
</p>

<p>
PXE 기반 OS 자동 설치부터 Kubernetes 클러스터 자동 구성,<br>
GitLab 기반 형상관리 체계 확립,<br>
Monitoring 기반 운영 관측 및 복구 전략까지 포함하는<br>
재현 가능하고 확장 가능한 인프라 자동화 플랫폼을 설계하는 것
</p>

<p>
이는 단순 클러스터 구축이 아니라,
</p>

<ul>
<li>OS 레벨부터 자동화 범위에 포함</li>
<li>반복 실행 가능한 구조 확보</li>
<li>확장 및 재구성 가능 구조 설계</li>
<li>운영 관점(모니터링·형상관리) 포함</li>
</ul>

<p>
을 기준으로 설정되었다.
</p>

<hr>

<h2>2️⃣ 자동화 범위 설정</h2>

<p>
자동화 범위는 다음 기준에 따라 정의하였다.
</p>

<ul>
<li>Provisioning 단계 포함 여부</li>
<li>구성 자동화 범위 정의</li>
<li>운영 요소 포함 여부</li>
<li>복구 전략 포함 여부</li>
</ul>

<p>
최종 자동화 범위는 다음을 포함한다.
</p>

<ul>
<li>PXE 기반 OS 자동 설치</li>
<li>Kubernetes Control / Worker 자동 구성</li>
<li>네트워크(CNI) 정합성 확보</li>
<li>스토리지 연동 구조</li>
<li>형상관리 기반 운영 체계</li>
<li>모니터링 기반 관측 구조</li>
</ul>

<p>
이는 단순 배포 자동화가 아닌,<br>
운영 전 단계부터 운영 이후까지 포함하는 자동화 범위로 정의된다.
</p>

<hr>

<h2>3️⃣ 계층 분리 전략 수립</h2>

<p>
설계 초기 단계에서 인프라를 다음과 같이 계층화하였다.
</p>

<ul>
<li>Provisioning Layer (OS 설치)</li>
<li>Configuration Layer (구성 자동화)</li>
<li>Cluster Layer (Kubernetes)</li>
<li>Operation Layer (Monitoring / CI/CD / Storage)</li>
</ul>

<p>
계층 분리의 목적은 다음과 같다.
</p>

<ul>
<li>책임 범위 명확화</li>
<li>재실행 안전성 확보</li>
<li>확장 시 영향 최소화</li>
<li>설치 단계와 운영 단계의 논리적 분리</li>
</ul>

<p>
이는 단일 스크립트 기반 구축이 아닌,<br>
플랫폼 구조로 확장 가능한 설계를 목표로 한다.
</p>

<hr>

<h2>4️⃣ 기술 스택 선택 기준</h2>

<p>
기술 선택은 단순 편의성이나 익숙함이 아닌 다음 기준에 따라 결정하였다.
</p>

<ul>
<li>운영 환경과의 유사성</li>
<li>자동화 적합성</li>
<li>재현성 확보 가능성</li>
<li>확장 가능성</li>
<li>학습 목적과 실무 연계성</li>
</ul>

<p>
각 기술은 위 기준을 충족하는지 여부를 중심으로 검토하였다.
</p>

<hr>

<h2>5️⃣ 대안 기술 비교 분석</h2>

<h3>🔹 가상화 환경</h3>

<p>
대안: VirtualBox<br>
선정: VMware
</p>

<p>
선정 이유:
</p>

<ul>
<li>멀티 NIC 구성 안정성</li>
<li>PXE 네트워크 테스트 적합성</li>
<li>데이터센터 환경과의 구조적 유사성</li>
</ul>

<h3>🔹 운영체제</h3>

<p>
대안: Ubuntu<br>
선정: Rocky Linux
</p>

<p>
선정 이유:
</p>

<ul>
<li>RHEL 계열과의 높은 호환성</li>
<li>Enterprise 환경 유사성</li>
<li>CRI-O 공식 지원</li>
</ul>

<h3>🔹 Provisioning 방식</h3>

<p>
대안: Vagrant<br>
선정: PXE
</p>

<p>
선정 이유:
</p>

<ul>
<li>OS 레벨 자동 설치 가능</li>
<li>네트워크 기반 재설치 구조 지원</li>
<li>대규모 환경 확장 적합성</li>
</ul>

<h3>🔹 구성 자동화 도구</h3>

<p>
대안: Terraform<br>
선정: Ansible
</p>

<p>
선정 이유:
</p>

<ul>
<li>SSH 기반 Agentless 구조</li>
<li>Idempotent 실행 구조</li>
<li>Kubernetes 초기 구성 자동화 적합성</li>
</ul>

<h3>🔹 형상관리 및 운영 플랫폼</h3>

<p>
대안: GitHub SaaS<br>
선정: GitLab
</p>

<p>
선정 이유:
</p>

<ul>
<li>Self-hosted 가능</li>
<li>CI/CD 내장 구조</li>
<li>Private 인프라 코드 관리 적합성</li>
<li>GitOps 확장 가능 기반 확보</li>
</ul>

<hr>

<h2>6️⃣ 설계 제약 조건 및 환경 한계 정의</h2>

<p>
본 프로젝트는 다음 제약 조건을 가진다.
</p>

<ul>
<li>단일 물리 장비 기반 Lab 환경</li>
<li>Control Plane 고가용성 구성 제한</li>
<li>상용 Load Balancer 미구성</li>
<li>Public Cloud 환경 미포함</li>
</ul>

<p>
따라서 본 설계는<br>
운영형 구조를 Lab 환경에서 재현하는 플랫폼 모델로 정의된다.
</p>

<hr>

<h2>7️⃣ 운영 관측 전략 정의</h2>

<p>
본 설계는 운영 관측을 단일 모니터링 체계로 정의하지 않는다.
</p>

<h3>🔹 시스템 상태 관측</h3>

<ul>
<li>Prometheus 기반 메트릭 수집</li>
<li>Grafana 기반 시각화</li>
<li>Alertmanager 기반 장애 알림</li>
</ul>

<p>
이는 리소스 상태 및 클러스터 동작 상태를 관측한다.
</p>

<h3>🔹 변경 이력 및 배포 관측</h3>

<ul>
<li>GitLab 기반 코드 변경 이력 관리</li>
<li>CI 실행 로그 기록</li>
<li>배포 실패 및 성공 이력 추적</li>
</ul>

<p>
이는 인프라 변경 및 배포 흐름을 관측한다.
</p>

<p>
즉,<br>
시스템 상태 관측과 변경 이력 관측을 분리하여<br>
운영 안정성과 추적 가능성을 동시에 확보하도록 설계하였다.
</p>

<hr>

<h2>8️⃣ 설계 철학 요약</h2>

<p>
본 프로젝트의 설계 철학은 다음과 같다.
</p>

<ul>
<li>OS 레벨부터 자동화</li>
<li>상태 기반 복구 가능 구조</li>
<li>계층 분리 기반 플랫폼 설계</li>
<li>버전 통일 전략 적용</li>
<li>시스템 상태 관측 + 변경 이력 관측 병행</li>
<li>재현성과 확장성을 동시에 고려</li>
</ul>

<p>
이는 단순 실습이 아닌,<br>
운영형 인프라 자동화 플랫폼 설계 문서를 목표로 한다.
</p>