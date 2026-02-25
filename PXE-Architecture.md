<h1>🖥️ PXE 기반 OS 자동 프로비저닝 아키텍처</h1>

<p>
본 아키텍처는 Kubernetes 클러스터 구축의 출발점이 되는
<strong>Provisioning Layer (OS 자동 설치 계층)</strong>를 담당한다.
</p>

<p>
단순 OS 설치 자동화가 아니라,
이후 Ansible 자동화 및 Kubernetes 클러스터 형성을 위한
<strong>표준화된 노드 환경을 반복 생성하기 위한 기반 설계</strong>이다.
</p>

<p>
본 구조는 인프라 생명주기 중
Provisioning → Automation → Cluster Formation
의 첫 단계로 정의된다.
</p>

<hr>

<h2>1️⃣ 설계 목적</h2>

<ul>
  <li>수동 OS 설치 과정 제거</li>
  <li>동일 환경의 노드 반복 생성</li>
  <li>설치 단계 표준화</li>
  <li>자동화 기반 재현성 확보</li>
  <li>Ansible 자동 구성 단계와 자연스러운 연계</li>
</ul>

<p>
PXE 자동 설치는 전체 자동화 구조의
<strong>재현성(Repeatability)</strong>을 보장하는 핵심 요소이다.
</p>

<hr>

<h2>2️⃣ 네트워크 및 서버 구성</h2>

<h3>🔹 PXE-ANSIBLE 서버</h3>
<p>IP: 192.168.0.101</p>
<p>PXE 서버와 Ansible 자동화 서버를 통합 구성하였다.</p>

<h3>🔹 Kubernetes 노드 대역</h3>
<p>192.168.0.0/24</p>

<h3>🔹 Pod CIDR</h3>
<p>10.244.0.0/16 (물리망과 충돌 방지 목적)</p>

<hr>

<h2>3️⃣ 구성 요소 및 역할</h2>

<h3>📦 DHCP Server</h3>
<ul>
  <li>노드에 IP 주소 할당</li>
  <li>Boot 파일 위치 정보 제공</li>
</ul>

<h3>📦 TFTP Server</h3>
<ul>
  <li>pxelinux.0 제공</li>
  <li>vmlinuz, initrd.img 전달</li>
</ul>

<h3>📦 FTP Server</h3>
<ul>
  <li>Rocky Linux ISO 이미지 제공</li>
</ul>

<h3>📦 Kickstart 파일</h3>
<ul>
  <li>무인 자동 설치 스크립트</li>
  <li>네트워크 설정 자동 구성</li>
  <li>기본 패키지 자동 설치</li>
  <li>SSH 및 기본 환경 구성</li>
</ul>

<hr>

<h2>4️⃣ PXE Boot 동작 흐름</h2>

<ol>
  <li>노드 전원 인가 및 PXE Boot 수행</li>
  <li>DHCP 서버에서 IP 및 Boot 정보 수신</li>
  <li>TFTP 서버에서 Boot Loader 및 커널 로드</li>
  <li>Kickstart 파일 경로 전달</li>
  <li>FTP 서버에서 OS 이미지 다운로드</li>
  <li>무인 자동 설치 수행</li>
  <li>설치 완료 후 재부팅</li>
  <li>Ansible 자동화 단계로 전환</li>
</ol>

<hr>

<h2>5️⃣ Boot Chain 설계 구조</h2>

<p>PXE 부팅은 단일 서비스가 아닌 체인 구조로 동작한다.</p>

<pre>
노드
→ DHCP
→ TFTP
→ Kickstart
→ FTP ISO
→ OS 설치 완료
</pre>

<p>
각 단계가 정상 동작해야 다음 단계로 진행된다.
이 구조는 이후 장애 분석 시 문제 지점을 계층별로 분리하여 판단할 수 있도록 설계되었다.
</p>

<hr>

<h2>6️⃣ 실패 및 예외 상황 고려</h2>

<ul>
  <li>DHCP 응답 실패</li>
  <li>Boot 파일 경로 오류</li>
  <li>Kickstart 파일 접근 실패</li>
  <li>ISO 다운로드 실패</li>
  <li>네트워크 구성 오류</li>
</ul>

<p>
Provisioning 단계의 문제는 Cluster 계층과 분리하여
독립적으로 분석하도록 설계하였다.
</p>

<hr>

<h2>7️⃣ Ansible 자동화와의 연계 전략</h2>

<p>
PXE 계층의 역할은 OS 설치 완료까지이며,
클러스터 구성은 수행하지 않는다.
</p>

<p>설치 완료 후 노드는 다음 조건을 만족한다:</p>

<ul>
  <li>네트워크 구성 완료</li>
  <li>SSH 접근 가능</li>
  <li>기본 패키지 설치 완료</li>
</ul>

<p>
이 상태를 기준으로 Ansible Configuration Layer가 실행된다.
즉, PXE는 자동화의 시작점이며
Ansible은 구성 자동화의 실행 계층이다.
</p>

<hr>

<h2>8️⃣ 설계 특징 및 의의</h2>

<ul>
  <li>수동 설치 제거로 구축 시간 단축</li>
  <li>동일한 OS 환경 반복 생성 가능</li>
  <li>Kubernetes 구성 전 표준 환경 확보</li>
  <li>재설치 및 초기화 대응 가능</li>
  <li>운영형 자동화 플랫폼의 기반 계층 확보</li>
</ul>

<p>
Provisioning 단계가 표준화되지 않으면
이후 Automation 및 Cluster 계층의 재현성과 안정성은 보장될 수 없다.
</p>

<p>
따라서 본 아키텍처는 Infrastructure Automation Platform의
기반 계층으로 정의된다.
</p>