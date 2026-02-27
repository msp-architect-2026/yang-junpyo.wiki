<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <title>Design Planning & Architectural Decision</title>
    <style>
        body {
            font-family: Arial, Helvetica, sans-serif;
            line-height: 1.6;
            margin: 40px;
            color: #222;
        }
        h1, h2, h3 {
            color: #1f4e79;
        }
        h1 {
            border-bottom: 2px solid #ddd;
            padding-bottom: 10px;
        }
        ul {
            margin-left: 20px;
        }
        blockquote {
            background: #f5f5f5;
            padding: 15px;
            border-left: 5px solid #1f4e79;
        }
        hr {
            margin: 40px 0;
        }
    </style>
</head>
<body>

<h1>🧠 Design Planning & Architectural Decision</h1>

<p>
본 문서는 Infrastructure Automation Platform의 설계 기획 단계에서 정의한 핵심 의사결정 사항을 정리한 문서이다.
구현 방법이 아닌, <strong>왜 이러한 구조와 기술을 선택했는지에 대한 설계 관점의 기록</strong>을 다룬다.
</p>

<hr>

<h2>1️⃣ 프로젝트 목표 정의</h2>

<blockquote>
PXE 기반 OS 자동 설치부터 Kubernetes 클러스터 자동 구성,
GitLab 기반 형상관리 체계 확립,
Monitoring 기반 운영 관측 및 복구 전략까지 포함하는
재현 가능하고 확장 가능한 인프라 자동화 플랫폼을 설계하는 것
</blockquote>

<ul>
    <li>OS 레벨부터 자동화 범위에 포함</li>
    <li>반복 실행 가능한 구조 확보</li>
    <li>확장 및 재구성 가능 구조 설계</li>
    <li>운영 관점(모니터링·형상관리) 포함</li>
</ul>

<hr>

<h2>2️⃣ 자동화 범위 설정</h2>

<p>자동화 범위는 다음 기준에 따라 정의하였다.</p>

<ul>
    <li>Provisioning 단계 포함 여부</li>
    <li>구성 자동화 범위 정의</li>
    <li>운영 요소 포함 여부</li>
    <li>복구 전략 포함 여부</li>
</ul>

<p><strong>최종 자동화 범위</strong></p>
<ul>
    <li>PXE 기반 OS 자동 설치</li>
    <li>Kubernetes Control / Worker 자동 구성</li>
    <li>네트워크(CNI) 정합성 확보</li>
    <li>스토리지 연동 구조</li>
    <li>형상관리 기반 운영 체계</li>
    <li>모니터링 기반 관측 구조</li>
</ul>

<hr>

<h2>3️⃣ 계층 분리 전략 수립</h2>

<ul>
    <li>Provisioning Layer (OS 설치)</li>
    <li>Configuration Layer (구성 자동화)</li>
    <li>Cluster Layer (Kubernetes)</li>
    <li>Operation Layer (Monitoring / CI/CD / Storage)</li>
</ul>

<p>
계층 분리의 목적은 책임 범위 명확화, 재실행 안전성 확보,
확장 시 영향 최소화에 있다.
</p>

<hr>

<h2>4️⃣ 기술 스택 선택 기준</h2>

<ul>
    <li>운영 환경과의 유사성</li>
    <li>자동화 적합성</li>
    <li>재현성 확보 가능성</li>
    <li>확장 가능성</li>
    <li>학습 목적과 실무 연계성</li>
</ul>

<hr>

<h2>5️⃣ 대안 기술 비교 분석</h2>

<h3>🔹 가상화 환경</h3>
<ul>
    <li>대안: VirtualBox</li>
    <li>선정: VMware</li>
</ul>
<p>멀티 NIC 안정성 및 PXE 네트워크 테스트 적합성 고려.</p>

<h3>🔹 운영체제</h3>
<ul>
    <li>대안: Ubuntu</li>
    <li>선정: Rocky Linux</li>
</ul>
<p>RHEL 계열 호환성과 Enterprise 환경 유사성 고려.</p>

<h3>🔹 Provisioning 방식</h3>
<ul>
    <li>대안: Vagrant</li>
    <li>선정: PXE</li>
</ul>
<p>OS 레벨 자동 설치 및 재현성 확보 가능.</p>

<h3>🔹 구성 자동화 도구</h3>
<ul>
    <li>대안: Terraform</li>
    <li>선정: Ansible</li>
</ul>
<p>Idempotent 구조 및 Kubernetes 초기 구성 적합성 고려.</p>

<h3>🔹 형상관리 플랫폼</h3>
<ul>
    <li>대안: GitHub SaaS</li>
    <li>선정: GitLab</li>
</ul>
<p>Self-hosted 가능 및 CI/CD 내장 구조 고려.</p>

<hr>

<h2>6️⃣ 설계 제약 조건 및 환경 한계</h2>

<ul>
    <li>단일 물리 장비 기반 Lab 환경</li>
    <li>Control Plane HA 미구성</li>
    <li>상용 Load Balancer 미사용</li>
    <li>Public Cloud 환경 미포함</li>
</ul>

<hr>

<h2>7️⃣ 운영 관측 전략 정의</h2>

<h3>🔹 시스템 상태 관측</h3>
<ul>
    <li>Prometheus 기반 메트릭 수집</li>
    <li>Grafana 시각화</li>
    <li>Alertmanager 장애 알림</li>
</ul>

<h3>🔹 변경 이력 및 배포 관측</h3>
<ul>
    <li>GitLab 기반 코드 변경 이력 관리</li>
    <li>CI 실행 로그 기록</li>
    <li>배포 성공/실패 이력 추적</li>
</ul>

<p>
시스템 상태 관측과 변경 이력 관측을 분리하여
운영 안정성과 추적 가능성을 동시에 확보하도록 설계하였다.
</p>

<hr>

<h2>8️⃣ 설계 철학 요약</h2>

<ul>
    <li>OS 레벨부터 자동화</li>
    <li>상태 기반 복구 가능 구조</li>
    <li>계층 분리 기반 플랫폼 설계</li>
    <li>버전 통일 전략 적용</li>
    <li>시스템 관측 + 변경 관측 병행</li>
    <li>재현성과 확장성 동시 고려</li>
</ul>

</body>
</html>