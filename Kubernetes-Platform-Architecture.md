<img width="1640" height="946" alt="운영 통합 아키텍처" src="https://github.com/user-attachments/assets/1ebb4ab1-609d-4d89-81dd-605c946c3f47" />

<h2>🌐 Kubernetes & Platform 통합 아키텍처</h2>

<h3>1️⃣ 설계 목적</h3>
<p>
본 아키텍처는 Kubernetes 클러스터를 중심으로 CI/CD, 네트워크, 스토리지,
모니터링, 복구 전략을 통합한 운영 플랫폼 구조를 설명한다.
</p>
<p>
인프라 구축 완료 이후의 서비스 운영 관점을 기준으로 설계되었으며,
배포 자동화부터 장애 감지 및 복구까지의 흐름을 하나의 통합 구조로 표현하였다.
</p>

<hr>

<h3>2️⃣ 아키텍처 개요</h3>
<p>
본 구조는 다음의 다섯 가지 핵심 영역으로 구성된다.
</p>

<h4>① Kubernetes Core Layer</h4>
<ul>
  <li>Control Plane (Dual NIC 구조)</li>
  <li>Worker Nodes (CRI-O 기반)</li>
  <li>Pod Network (Calico CNI)</li>
  <li>Service Network (ClusterIP 기반)</li>
</ul>
<p>
클러스터 내부의 오케스트레이션, 네트워크 격리, 서비스 라우팅을 담당하는 핵심 계층이다.
</p>

<h4>② CI/CD Integration Layer</h4>
<ul>
  <li>GitLab VM</li>
  <li>GitLab Runner (Kubernetes Executor)</li>
  <li>Container Registry</li>
</ul>
<p>
개발자의 코드 변경이 자동 빌드 및 이미지 푸시를 거쳐 Kubernetes API를 통해 배포되는
운영 자동화 흐름을 구성한다.
</p>

<h4>③ Monitoring & Observability Layer</h4>
<ul>
  <li>Prometheus</li>
  <li>kube-state-metrics</li>
  <li>Node Exporter (Cluster / GitLab VM)</li>
  <li>Grafana</li>
  <li>Alertmanager → Slack 알림 연계</li>
</ul>
<p>
클러스터 상태, 노드 자원, CI 서버 상태를 통합 관측하며,
이상 발생 시 외부 알림 체계를 통해 운영 대응을 지원한다.
</p>

<h4>④ Storage Layer</h4>
<ul>
  <li>PersistentVolume / PersistentVolumeClaim</li>
  <li>External NFS Server</li>
</ul>
<p>
상태 저장 워크로드의 영속성을 보장하며,
클러스터 외부 스토리지와 연계하여 데이터 안정성을 확보한다.
</p>

<h4>⑤ Automated Stability & Recovery Layer</h4>
<ul>
  <li>Service CIDR Health Monitoring (10.96.0.1)</li>
  <li>CNI CrashLoop 대응 전략</li>
  <li>kubeadm reset 자동 정리</li>
  <li>VMware Snapshot 기반 복구 전략</li>
  <li>GitLab 및 NFS 백업 전략</li>
</ul>
<p>
수동 개입을 최소화하고 운영 중 발생 가능한 장애에 대해
선제적 감지 및 복구 흐름을 정의하였다.
</p>

<hr>

<h3>3️⃣ 설계 특징</h3>
<ul>
  <li>구축 계층과 운영 계층의 명확한 분리</li>
  <li>네트워크 대역 분리를 통한 구조적 안정성 확보</li>
  <li>CI/CD와 Kubernetes API의 직접 연계</li>
  <li>클러스터 외부 자원(GitLab, NFS)과의 통합 운영</li>
  <li>모니터링 및 복구 전략을 포함한 운영형 설계</li>
</ul>

<hr>

<h3>4️⃣ 아키텍처의 의미</h3>
<p>
본 통합 아키텍처는 단순한 Kubernetes 구성도가 아닌,
서비스가 실제로 운영되는 플랫폼 구조를 표현한다.
</p>
<p>
배포 → 실행 → 관측 → 알림 → 복구로 이어지는 운영 전 주기를
하나의 체계로 정의함으로써 확장 가능하고 재현 가능한 운영 환경을 목표로 한다.
</p>