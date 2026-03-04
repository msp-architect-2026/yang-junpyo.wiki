<h1>운영 정책</h1>

<h2>Kubernetes 기반 인프라 운영 관리 정책</h2>

<p>
본 페이지에서는 Kubernetes 기반 인프라 환경을 안정적으로 운영하기 위한
운영 정책(Operation Policy)을 설명한다.
</p>

<p>
클러스터 운영 환경에서는 서비스 안정성, 보안, 변경 관리,
장애 대응 등을 체계적으로 관리하는 운영 정책이 필요하다.
</p>

<p>
본 인프라에서는 Infrastructure as Code 기반 자동화 환경과
모니터링 및 형상관리 시스템을 활용하여
체계적인 운영 정책을 수립하였다.
</p>

<hr>

<h2>인프라 변경 관리 정책</h2>

<p>
모든 인프라 구성 변경은 Git 기반 형상관리를 통해 수행한다.
</p>

<ul>
<li>Infrastructure as Code 기반 인프라 관리</li>
<li>GitLab Repository를 통한 코드 변경 관리</li>
<li>Merge Request 기반 변경 승인 절차</li>
<li>변경 이력 기록 및 추적</li>
</ul>

<pre>
코드 변경
   ↓
Feature Branch 생성
   ↓
Merge Request 생성
   ↓
Code Review
   ↓
main 브랜치 병합
</pre>

<p>
이를 통해 인프라 변경 사항을 체계적으로 관리하고
운영 환경 안정성을 확보한다.
</p>

<hr>

<h2>클러스터 운영 관리 정책</h2>

<p>
Kubernetes 클러스터는 지속적인 상태 확인과 모니터링을 통해 운영된다.
</p>

<ul>
<li>Node 상태 모니터링</li>
<li>Pod 상태 모니터링</li>
<li>리소스 사용량 분석</li>
<li>장애 발생 시 자동 복구(Self-Healing)</li>
</ul>

<p>
Kubernetes의 Scheduler 및 Controller 기능을 활용하여
클러스터 상태를 안정적으로 유지하도록 구성하였다.
</p>

<hr>

<h2>모니터링 및 장애 대응 정책</h2>

<p>
클러스터 운영 상태는 Prometheus 기반 모니터링 시스템을 통해
지속적으로 관측된다.
</p>

<ul>
<li>Node 리소스 사용량 모니터링</li>
<li>Pod 상태 모니터링</li>
<li>CPU 및 Memory 사용량 분석</li>
<li>Alertmanager 기반 장애 알림</li>
</ul>

<pre>
Node / Pod 상태 발생
        ↓
Prometheus 메트릭 수집
        ↓
Grafana 대시보드 시각화
        ↓
Alertmanager 알림
</pre>

<p>
장애 발생 시 운영자는 즉시 알림을 받고
신속한 대응을 수행할 수 있도록 설계하였다.
</p>

<hr>

<h2>보안 관리 정책</h2>

<p>
클러스터 보안을 위해 다음과 같은 정책을 적용하였다.
</p>

<ul>
<li>RBAC 기반 권한 관리</li>
<li>Kubernetes Secret 기반 인증 정보 관리</li>
<li>네트워크 분리 및 접근 제한</li>
<li>Private Container Registry 사용</li>
</ul>

<p>
이를 통해 클러스터 내부 리소스에 대한 접근을 제한하고
보안성을 강화하였다.
</p>

<hr>

<h2>백업 및 복구 정책</h2>

<p>
클러스터 장애 또는 데이터 손실 상황에 대비하여
백업 및 복구 정책을 적용하였다.
</p>

<ul>
<li>etcd snapshot 기반 클러스터 상태 백업</li>
<li>NFS 기반 스토리지 데이터 백업</li>
<li>GitLab 기반 인프라 코드 관리</li>
<li>PXE + Ansible 기반 클러스터 재구성</li>
</ul>

<p>
이를 통해 장애 발생 시에도 클러스터를 빠르게 복구할 수 있도록 설계하였다.
</p>

<hr>

<h2>클러스터 확장 정책</h2>

<p>
서비스 확장 및 리소스 증가에 대비하여
클러스터 확장 전략을 수립하였다.
</p>

<ul>
<li>Worker Node 추가 확장 가능 구조</li>
<li>Pod Replica 확장</li>
<li>Horizontal Pod Autoscaler(HPA) 적용 가능</li>
</ul>

<p>
서비스 트래픽 증가 시 Pod Replica 수를 확장하여
서비스 처리 능력을 확장할 수 있다.
</p>

<hr>

<h2>운영 정책 요약</h2>

<pre>
GitLab 형상관리
        ↓
Infrastructure as Code
        ↓
PXE 기반 OS 자동 설치
        ↓
Ansible 기반 인프라 구성
        ↓
Kubernetes 클러스터 운영
        ↓
Prometheus 기반 모니터링
        ↓
백업 및 복구 전략 적용
</pre>

<p>
본 운영 정책을 통해 Kubernetes 기반 인프라 환경을
안정적으로 운영하고 관리할 수 있도록 설계하였다.
</p>