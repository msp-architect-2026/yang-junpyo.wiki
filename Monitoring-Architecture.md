<h1>📊 8. Monitoring & Observability Architecture</h1>
<h2>Prometheus + Grafana + Alertmanager 기반 운영 관측 체계</h2>

<p>
본 장에서는 Kubernetes 클러스터 운영을 위한
모니터링 및 관측(Observability) 아키텍처를 설명한다.
</p>

<p>
단순 메트릭 수집을 넘어,
자동 배포, 대시보드 자동 구성, 장애 알림, 재현성 검증까지 포함한
운영형 관측 플랫폼을 목표로 설계하였다.
</p>

<hr>

<h2>1️⃣ 전체 모니터링 아키텍처 구조</h2>

<p>
Kubernetes Cluster<br>
→ Node Exporter / kube-state-metrics 메트릭 수집<br>
→ Prometheus 수집 및 저장<br>
→ Grafana 시각화<br>
→ Alertmanager 장애 알림 전파
</p>

<hr>

<h2>2️⃣ Prometheus 자동 배포 및 메트릭 수집</h2>

<ul>
  <li>Helm 기반 Prometheus 설치</li>
  <li>monitoring namespace 자동 생성</li>
  <li>values.yaml 템플릿화</li>
  <li>Ansible 통합 자동 배포</li>
  <li>Idempotent 보장 (재배포 시 안정성 유지)</li>
</ul>

<p>
Prometheus는 Kubernetes 클러스터의 모든 노드 및 리소스 메트릭을
자동 수집하도록 구성하였다.
</p>

<p>
kube-state-metrics와 연동하여
Pod / Deployment / Node 상태를 모니터링한다.
</p>

<hr>

<h2>3️⃣ Node Exporter 및 리소스 메트릭 수집</h2>

<ul>
  <li>Node Exporter DaemonSet 배포</li>
  <li>CPU / Memory / Disk 메트릭 수집</li>
  <li>Prometheus Target 정상 등록 확인</li>
</ul>

<p>
각 노드의 리소스 사용량을 실시간으로 수집하여
운영 상태를 정량적으로 분석할 수 있도록 구성하였다.
</p>

<hr>

<h2>4️⃣ Grafana 시각화 및 자동 대시보드 구성</h2>

<ul>
  <li>Grafana 배포</li>
  <li>Prometheus 데이터소스 자동 설정</li>
  <li>Dashboard ID 자동 Import</li>
  <li>Kubernetes 기본 대시보드 적용</li>
</ul>

<p>
배포 직후 즉시 관측 가능한 상태가 되도록
대시보드와 데이터소스를 자동 구성하였다.
</p>

<p>
Node / Pod / CPU / Memory / 네트워크 상태를
시각적으로 확인할 수 있다.
</p>

<hr>

<h2>5️⃣ 클러스터 상태 및 네트워크 모니터링 검증</h2>

<ul>
  <li>Pod 생성/삭제 시 메트릭 반영 확인</li>
  <li>CoreDNS 상태 모니터링</li>
  <li>Pod 간 통신 상태 점검</li>
</ul>

<p>
클러스터 변화가 실시간으로 반영되는지 검증하여
관측 체계의 신뢰성을 확보하였다.
</p>

<hr>

<h2>6️⃣ Alert 정책 및 장애 감지 전략</h2>

<ul>
  <li>CPU / Memory 임계값 설정</li>
  <li>Node NotReady 감지 정책</li>
  <li>Pod CrashLoop 감지 정책</li>
  <li>Alertmanager 연동</li>
  <li>Slack / Email 알림 구성</li>
</ul>

<p>
임계 상황 발생 시 Alert 이벤트가 생성되며,
운영자가 즉시 인지할 수 있도록 설계하였다.
</p>

<hr>

<h2>7️⃣ 재현성 및 안정성 검증</h2>

<ul>
  <li>모니터링 스택 재설치 테스트</li>
  <li>메트릭 손실 여부 점검</li>
  <li>리소스 사용량 분석</li>
</ul>

<p>
Reset 이후에도 동일한 관측 체계가 자동 복구되도록 설계하여
운영 안정성을 확보하였다.
</p>

<hr>

<h2>🔄 전체 Observability 흐름 요약</h2>

<p>
Node / Pod 상태 발생<br>
→ Node Exporter / kube-state-metrics 메트릭 생성<br>
→ Prometheus 수집 및 저장<br>
→ Grafana 시각화<br>
→ Alertmanager 장애 감지<br>
→ Slack / Email 알림 전송
</p>

<hr>

<h2>🔐 운영 관점 설계 특징</h2>

<ul>
  <li>Helm + Ansible 기반 자동 배포 구조</li>
  <li>Idempotent 보장 (재실행 안전)</li>
  <li>배포 직후 즉시 관측 가능 상태</li>
  <li>장애 발생 시 실시간 알림 체계</li>
</ul>

<p>
본 모니터링 구조는 단순 실습 구성이 아닌,
운영 환경을 고려한 Observability 플랫폼 아키텍처이다.
</p>