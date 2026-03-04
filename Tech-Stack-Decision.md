<h1>기술 스택 선정 근거 (Tech Stack Decision)</h1>
<p>
본 프로젝트에서 사용된 핵심 기술 스택의 선정 이유를 설명한다.
단순 학습 목적이 아닌, 운영 환경 재현성과 자동화 효율성을 기준으로 선정하였다.
</p>
<hr>

<h2>🖥 VMware</h2>
<p>
본 프로젝트는 멀티 노드 클러스터 환경 구성이 필요하였다.
</p>
<ul>
<li>Control Plane 1대, Worker 3대, Storage 1대 등 다수의 노드를 단일 환경에서 구성 가능</li>
<li>멀티 NIC 구성을 통해 클러스터 네트워크와 외부 네트워크를 분리한 실제 운영 환경과 유사한 구조 구현 가능</li>
<li>노드 장애 및 재설치 시나리오를 반복 재현하기에 적합한 스냅샷 및 복구 기능 제공</li>
<li>PXE 부팅 및 네트워크 기반 OS 설치 테스트 환경 구성에 적합</li>
</ul>
<hr>

<h2>🐧 Rocky Linux 9</h2>
<p>
Kubernetes 운영 환경에 적합한 OS 선정이 필요하였다.
</p>
<ul>
<li>CentOS 지원 종료 이후 엔터프라이즈 환경에서 가장 널리 사용되는 RHEL 계열 대안</li>
<li>Kubernetes 및 CRI-O 런타임과의 높은 호환성</li>
<li>Kickstart 기반 무인 설치 지원으로 PXE 자동화 프로비저닝에 최적화</li>
<li>장기 지원(LTS) 기반으로 운영 안정성 확보</li>
</ul>
<hr>

<h2>🌐 PXE (Preboot eXecution Environment)</h2>
<p>
노드 재설치 및 클러스터 재구성이 반복되는 환경에서 수작업 OS 설치는 비효율적이었다.
</p>
<ul>
<li>서버 전원 인가만으로 네트워크 부팅 및 OS 자동 설치 가능</li>
<li>DHCP / TFTP / Kickstart 조합으로 완전 무인 설치 구현</li>
<li>USB 또는 ISO 기반 수동 설치 대비 반복 재현성 확보</li>
<li>다수의 노드를 동시에 프로비저닝 가능한 확장성 제공</li>
<li>Ansible 자동화 계층과 연계하여 OS 설치 이후 클러스터 구성까지 완전 자동화 가능</li>
</ul>
<hr>

<h2>⚙️ Ansible</h2>
<p>
Kubernetes 클러스터 구성 자동화 도구 선정이 필요하였다.
</p>
<ul>
<li>에이전트 없는(Agentless) 구조로 별도 클라이언트 설치 없이 SSH 기반 자동화 가능</li>
<li>Role 기반 모듈화 구조로 기능 단위 분리 및 재사용 가능한 설계 구현</li>
<li>Inventory 기반 노드 역할 분리로 Control Plane / Worker / Storage 계층 명확히 구분</li>
<li>Playbook 재실행만으로 클러스터 재현 및 신규 노드 확장 자동화 가능</li>
<li>Shell Script 대비 멱등성(Idempotency) 보장으로 반복 실행 시 안정성 확보</li>
</ul>
<hr>

<h2>📊 기술 스택 선정 요약</h2>
<pre>
VMware       → 멀티 노드 가상 환경 구성 및 반복 재현
Rocky Linux  → 엔터프라이즈 호환성 및 Kickstart 기반 자동 설치
PXE          → 네트워크 기반 완전 무인 OS 프로비저닝
Ansible      → 에이전트리스 기반 클러스터 자동화 및 재현성 확보
</pre>