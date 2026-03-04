<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<title>전체 아키텍처</title>
<style>

body{
font-family: Arial, Helvetica, sans-serif;
line-height:1.7;
max-width:1000px;
margin:auto;
padding:40px;
}

h1{
border-bottom:3px solid #333;
padding-bottom:10px;
}

h2{
margin-top:40px;
border-left:6px solid #4a6cf7;
padding-left:10px;
}

.arch-box{
border:1px solid #ddd;
padding:20px;
margin:20px 0;
border-radius:8px;
background:#fafafa;
}

.arch-box a{
text-decoration:none;
font-weight:bold;
color:#2c5be4;
}

pre{
background:#f5f5f5;
padding:15px;
border-radius:6px;
}

</style>
</head>

<body>

<h1>🌐 전체 아키텍처</h1>

<p>
본 프로젝트는 단순한 Kubernetes 클러스터 구축이 아니라 
<strong>OS 프로비저닝부터 클러스터 운영까지의 전체 인프라 라이프사이클을 자동화</strong>하는 것을 목표로 설계되었다.
</p>

<p>
인프라는 다음의 네 가지 주요 아키텍처 영역으로 구성된다.
</p>

<hr>

<h2>1️⃣ 인프라 계층 구조</h2>

<pre>
Infrastructure Platform Architecture

PXE Provisioning Layer
        │
        ▼
Automation Layer (Ansible)
        │
        ▼
Kubernetes Cluster Layer
        │
        ▼
Platform Operation Layer
</pre>

<p>
각 계층은 독립적인 역할을 수행하며 서로 연결되어 서버 구축부터 애플리케이션 운영까지의 전체 흐름을 구성한다.
</p>

<hr>

<h2>2️⃣ 아키텍처 참조 문서</h2>

<div class="arch-box">
<h3>PXE 기반 OS 자동 프로비저닝 아키텍처</h3>
<p>
네트워크 부팅을 이용하여 서버 OS 설치를 자동화하고 초기 서버 환경을 구성하는 아키텍처를 설명한다.
</p>
<a href="PXE-Architecture">PXE Architecture 페이지 보기</a>
</div>

<div class="arch-box">
<h3>Ansible 자동화 아키텍처</h3>
<p>
Kubernetes 클러스터 구축 및 노드 구성을 자동화하기 위한 Ansible 기반 자동화 구조를 설명한다.
</p>
<a href="Automation-Architecture">Automation Architecture 페이지 보기</a>
</div>

<div class="arch-box">
<h3>Kubernetes 클러스터 내부 아키텍처</h3>
<p>
Control Plane, Worker Node, Pod 네트워크 및 Kubernetes 내부 컴포넌트 구조를 설명한다.
</p>
<a href="Cluster-Internal-Architecture">Cluster Architecture 페이지 보기</a>
</div>

<div class="arch-box">
<h3>Kubernetes & Platform 통합 운영 아키텍처</h3>
<p>
CI/CD, Monitoring, Storage 및 운영 복구 전략을 포함한 Kubernetes 기반 운영 플랫폼 구조를 설명한다.
</p>
<a href="Overall-Architecture">Platform Architecture 페이지 보기</a>
</div>

<hr>

<h2>3️⃣ 아키텍처 설계 특징</h2>

<ul>

<li>Provisioning → Automation → Platform 운영 구조의 계층형 설계</li>

<li>PXE 기반 자동 OS 설치를 통한 노드 프로비저닝 자동화</li>

<li>Ansible 기반 Kubernetes 클러스터 구축 자동화</li>

<li>Kubernetes 중심의 컨테이너 오케스트레이션 환경 구성</li>

<li>CI/CD 및 모니터링을 포함한 운영 플랫폼 통합 설계</li>

</ul>

<hr>

<h2>4️⃣ 아키텍처 설계 의의</h2>

<p>
본 인프라는 단순한 클러스터 구축이 아니라 
<strong>서버 프로비저닝부터 플랫폼 운영까지의 전체 인프라 구조를 하나의 시스템으로 설계</strong>한 것이다.
</p>

<p>
PXE 기반 자동 OS 설치를 통해 노드 프로비저닝을 자동화하고,
Ansible을 통해 Kubernetes 클러스터 구성을 재현 가능하게 만들며,
Kubernetes 플랫폼 위에서 CI/CD, 모니터링 및 스토리지 연계를 통해 실제 운영 환경에 가까운 플랫폼을 구축하였다.
</p>

<p>
이를 통해 <strong>확장 가능하고 재현 가능한 인프라 플랫폼 구조</strong>를 구현하였다.
</p>

</body>
</html>