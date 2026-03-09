<p align="center">
<img width="964" height="449" alt="image" src="https://github.com/user-attachments/assets/50c09f7f-9906-4579-994e-3d2e26f37262" />
</p>
<h1>🌐 Platform Integration Architecture</h1>

<p>
본 페이지는 Kubernetes 클러스터를 중심으로 
CI/CD, 모니터링, 스토리지 및 운영 복구 전략을 포함한 
<strong>플랫폼 통합 아키텍처</strong>를 설명한다.
</p>

<p>
Kubernetes 클러스터 내부 구성뿐 아니라 
외부 운영 시스템과의 연계를 포함하여 
애플리케이션이 실제로 운영되는 플랫폼 구조를 표현한다.
</p>

<hr>

<h2>1️⃣ 플랫폼 구성 요소</h2>

<ul>

<li>
<strong>Kubernetes Cluster</strong><br>
Control Plane과 Worker Node로 구성된 컨테이너 오케스트레이션 환경
</li>

<li>
<strong>CI/CD Platform</strong><br>
GitLab 기반 소스 관리 및 자동 빌드 및 배포 파이프라인
</li>

<li>
<strong>Monitoring Stack</strong><br>
Prometheus, Grafana, Alertmanager 기반 클러스터 관측 환경
</li>

<li>
<strong>Storage Layer</strong><br>
External NFS 기반 Persistent Volume 제공
</li>

<li>
<strong>Recovery Strategy</strong><br>
Snapshot 및 자동화 기반 장애 복구 전략
</li>

</ul>

<hr>

<h2>2️⃣ 플랫폼 통합 구조</h2>

<pre>
Developer
   │
   ▼
Git Repository (GitLab)
   │
   ▼
CI Pipeline
   │
   ▼
Container Image Build
   │
   ▼
Container Registry
   │
   ▼
Kubernetes Cluster
   │
   ▼
Application Pods
   │
   ▼
Monitoring & Observability
</pre>

<hr>

<h2>3️⃣ Monitoring & Observability</h2>

<ul>

<li>Prometheus 기반 클러스터 메트릭 수집</li>

<li>Node Exporter 및 kube-state-metrics 활용</li>

<li>Grafana 대시보드를 통한 시각화</li>

<li>Alertmanager 기반 장애 알림</li>

</ul>

<hr>

<h2>4️⃣ Storage Integration</h2>

<p>
상태 저장 워크로드를 위해 Kubernetes 클러스터는 
외부 NFS 스토리지와 연동되어 Persistent Volume을 제공한다.
</p>

<ul>

<li>PersistentVolume (PV)</li>

<li>PersistentVolumeClaim (PVC)</li>

<li>StorageClass 기반 동적 프로비저닝</li>

</ul>

<hr>

<h2>5️⃣ Stability & Recovery Strategy</h2>

<ul>

<li>kubeadm reset 기반 클러스터 재구성 전략</li>

<li>VM Snapshot 기반 복구 전략</li>

<li>노드 자동 재구성 및 재등록</li>

<li>GitLab 및 데이터 백업 전략</li>

</ul>

<hr>

<h2>6️⃣ 아키텍처 설계 의의</h2>

<p>
본 아키텍처는 단순한 Kubernetes 클러스터 구성도가 아니라 
CI/CD, 모니터링, 스토리지 및 복구 전략을 포함한 
<strong>운영 플랫폼 구조</strong>를 표현한다.
</p>

<p>
이를 통해 애플리케이션 배포, 실행, 관측 및 장애 대응까지 
전체 운영 흐름을 하나의 플랫폼 구조로 통합하였다.
</p>