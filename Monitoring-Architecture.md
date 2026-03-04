<h1>📊 8. Monitoring & Observability Architecture</h1>
<h2>Prometheus + Grafana + Alertmanager 기반 Kubernetes 운영 관측 체계</h2>

<p>
본 장에서는 Kubernetes 클러스터 운영을 위한
모니터링 및 관측(Observability) 아키텍처를 설명한다.
</p>

<p>
단순 메트릭 수집을 넘어,
자동 배포, 대시보드 자동 구성, 장애 감지, 알림 전달,
재현 가능한 관측 환경까지 포함한
운영형 Observability 플랫폼을 목표로 설계하였다.
</p>

<hr>

<h2>1️⃣ 전체 모니터링 아키텍처 구조</h2>

<pre>
Kubernetes Cluster
        │
        ▼
Node Exporter / kube-state-metrics
        │
        ▼
Prometheus (Metrics 수집 및 저장)
        │
        ▼
Grafana (시각화 Dashboard)
        │
        ▼
Alertmanager (장애 감지 및 알림)
        │
        ▼
Slack / Email Notification
</pre>

<p>
클러스터 내부 리소스 상태 및 노드 자원 사용량을 실시간으로 수집하여
운영자가 시스템 상태를 시각적으로 확인하고,
장애 발생 시 즉시 대응할 수 있도록 설계하였다.
</p>

<hr>

<h2>2️⃣ Prometheus 자동 배포 및 메트릭 수집</h2>

<ul>
<li>Helm 기반 <strong>kube-prometheus-stack</strong> 설치</li>
<li><strong>monitoring namespace</strong> 자동 생성</li>
<li>values.yaml 기반 설정 템플릿 관리</li>
<li>Ansible Playbook을 통한 자동 배포</li>
<li>Idempotent 보장 (재배포 시 안정성 유지)</li>
</ul>

<p>
Prometheus는 Kubernetes 클러스터의
노드, Pod, 컨트롤러 상태 및 리소스 사용량 메트릭을
자동 수집하도록 구성하였다.
</p>

<p>
Prometheus Operator를 활용하여
ServiceMonitor / PodMonitor 리소스를 통해
Kubernetes 서비스 메트릭을 자동 수집하도록 구성하였다.
</p>

<hr>

<h2>3️⃣ Node Exporter 및 kube-state-metrics</h2>

<ul>
<li><strong>Node Exporter</strong> DaemonSet 배포</li>
<li>CPU / Memory / Disk / Network 메트릭 수집</li>
<li><strong>kube-state-metrics</strong> 배포</li>
<li>Pod / Deployment / Node 상태 메트릭 제공</li>
<li>Prometheus Target 정상 등록 확인</li>
</ul>

<p>
Node Exporter는 각 노드의 시스템 메트릭을 수집하고,
kube-state-metrics는 Kubernetes 리소스 상태 정보를 제공한다.
</p>

<p>
이를 통해 클러스터 상태와 노드 자원 사용량을
통합적으로 관측할 수 있도록 구성하였다.
</p>

<hr>

<h2>4️⃣ Grafana 시각화 및 자동 대시보드 구성</h2>

<ul>
<li>Grafana 자동 배포</li>
<li>Prometheus 데이터소스 자동 설정</li>
<li>Dashboard ID 기반 자동 Import</li>
<li>Kubernetes Cluster Dashboard 적용</li>
</ul>

<p>
Grafana를 통해 다음과 같은 클러스터 상태를 시각적으로 확인할 수 있다.
</p>

<ul>
<li>Node CPU / Memory 사용률</li>
<li>Pod 상태 및 리소스 사용량</li>
<li>Container Network 트래픽</li>
<li>Kubernetes Cluster Health 상태</li>
</ul>

<p>
대시보드가 자동 Import 되도록 구성하여
배포 직후 즉시 관측 가능한 환경을 제공한다.
</p>

<hr>

<h2>5️⃣ ServiceMonitor 기반 메트릭 수집 구조</h2>

<p>
Prometheus Operator는 ServiceMonitor 리소스를 통해
Kubernetes 서비스의 메트릭을 자동으로 수집한다.
</p>

<pre>
Service
   │
   ▼
ServiceMonitor
   │
   ▼
Prometheus Target 등록
   │
   ▼
Metrics 수집
</pre>

<p>
이를 통해 새로운 서비스가 배포되더라도
자동으로 Prometheus 메트릭 수집 대상에 포함된다.
</p>

<hr>

<h2>6️⃣ 클러스터 상태 및 네트워크 모니터링 검증</h2>

<ul>
<li>Pod 생성/삭제 시 메트릭 반영 확인</li>
<li>Node 상태 변경 시 Grafana 반영 확인</li>
<li>CoreDNS 상태 모니터링</li>
<li>Pod 간 네트워크 통신 상태 점검</li>
</ul>

<p>
클러스터 상태 변화가 실시간으로 Prometheus에 반영되는지 검증하여
관측 체계의 신뢰성을 확보하였다.
</p>

<hr>

<h2>7️⃣ Alert 정책 및 장애 감지 전략</h2>

<ul>
<li>CPU / Memory 임계값 기반 Alert Rule 설정</li>
<li>Node NotReady 감지 정책</li>
<li>Pod CrashLoopBackOff 감지 정책</li>
<li>Prometheus Alert Rule 적용</li>
<li>Alertmanager 연동</li>
<li>Slack / Email 알림 전송</li>
</ul>

<p>
임계 상황 발생 시 Prometheus Alert Rule이 이벤트를 생성하고,
Alertmanager가 이를 수신하여 운영자에게 알림을 전달한다.
</p>

<hr>

<h2>8️⃣ 재현성 및 안정성 검증</h2>

<ul>
<li>모니터링 스택 재설치 테스트</li>
<li>Prometheus 메트릭 정상 수집 여부 확인</li>
<li>Grafana Dashboard 정상 로드 확인</li>
<li>Alert Rule 동작 검증</li>
</ul>

<p>
클러스터 재구성 이후에도 동일한 관측 환경이 자동 구축되도록 설계하여
운영 환경에서의 재현성과 안정성을 확보하였다.
</p>

<hr>

<h2>🔄 전체 Observability 흐름 요약</h2>

<pre>
Node / Pod 상태 변화 발생
        │
        ▼
Node Exporter / kube-state-metrics 메트릭 생성
        │
        ▼
Prometheus 메트릭 수집 및 저장
        │
        ▼
Grafana Dashboard 시각화
        │
        ▼
Prometheus Alert Rule 평가
        │
        ▼
Alertmanager 알림 처리
        │
        ▼
Slack / Email Notification 전송
</pre>

<hr>

<h2>🔐 운영 관점 설계 특징</h2>

<ul>
<li>Helm + Ansible 기반 모니터링 스택 자동 배포</li>
<li>Prometheus Operator 기반 확장 가능한 구조</li>
<li>ServiceMonitor 기반 자동 메트릭 수집</li>
<li>Grafana 대시보드 자동 구성</li>
<li>Alertmanager 기반 장애 알림 체계</li>
<li>클러스터 재구성 이후에도 동일 환경 재현 가능</li>
</ul>

<p>
본 모니터링 구조는 단순 실습 구성이 아니라
Kubernetes 운영 환경을 고려한 Observability 플랫폼 아키텍처로 설계되었다.
</p>