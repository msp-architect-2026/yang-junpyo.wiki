<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <title>전체 아키텍처</title>
  <style>
    body{
      font-family: Arial, Helvetica, sans-serif;
      line-height: 1.7;
      max-width: 980px;
      margin: 0 auto;
      padding: 32px 18px;
    }
    h1{
      margin: 0 0 10px 0;
      padding-bottom: 10px;
      border-bottom: 3px solid #222;
    }
    p{ margin: 8px 0; }
    .grid{
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 14px;
      margin-top: 18px;
    }
    .card{
      border: 1px solid #ddd;
      border-radius: 10px;
      padding: 16px;
      background: #fafafa;
    }
    .card h2{
      margin: 0 0 8px 0;
      font-size: 18px;
    }
    .card a{
      display: inline-block;
      margin-top: 8px;
      font-weight: bold;
      text-decoration: none;
      color: #1f5be3;
    }
    .card a:hover{ text-decoration: underline; }
    .note{
      margin-top: 18px;
      padding: 12px 14px;
      border-left: 6px solid #1f5be3;
      background: #f5f8ff;
      border-radius: 8px;
    }
    @media (max-width: 760px){
      .grid{ grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>

  <h1>🌐 전체 아키텍처</h1>

  <p>
    본 프로젝트는 <strong>PXE 기반 OS 프로비저닝</strong>부터
    <strong>Ansible 자동화</strong>, <strong>Kubernetes 운영 플랫폼</strong>까지
    이어지는 계층형 구조로 설계되었다.
  </p>

  <p>
    아래 문서는 각 계층의 아키텍처를 분리하여 정리한 <strong>참조 페이지</strong>이다.
  </p>

  <div class="grid">

    <div class="card">
      <h2>1) PXE Architecture</h2>
      <p>DHCP → TFTP → Kickstart 흐름 기반 OS 자동 설치 구조</p>
      <a href="PXE-Architecture">페이지 열기 →</a>
    </div>

    <div class="card">
      <h2>2) Ansible Architecture</h2>
      <p>Inventory → Playbook → Role 기반 Kubernetes 구성 자동화 구조</p>
      <a href="Ansible-Architecture">페이지 열기 →</a>
    </div>

    <div class="card">
      <h2>3) Kubernetes Platform Architecture</h2>
      <p>클러스터 내부 구성(컴포넌트/네트워크/리소스 동작) 중심 구조</p>
      <a href="Kubernetes-Platform-Architecture">페이지 열기 →</a>
    </div>

    <div class="card">
      <h2>4) Overall Architecture</h2>
      <p>CI/CD · 모니터링 · 스토리지 · 복구 전략까지 포함한 운영 통합 구조</p>
      <a href="Overall-Architecture">페이지 열기 →</a>
    </div>

  </div>

  <div class="note">
    <strong>정리 기준</strong><br>
    PXE(프로비저닝) → Ansible(구성 자동화) → Kubernetes(클러스터) → Overall(운영 통합)
  </div>

</body>
</html>