<h1>🚀 11. Improvement & Future Expansion</h1>
<h2>운영 고도화 및 확장 전략</h2>

<p>
현재 클러스터는 PXE 기반 OS 자동 설치,
Ansible 기반 구성 자동화,
GitLab CI 기반 자동 배포까지 구현된 상태이다.
</p>

<p>
향후에는 단순 자동 구축을 넘어
운영 안정성과 확장성을 강화하는 방향으로 고도화를 진행한다.
</p>

<hr>

<h2>1️⃣ Control Plane 고가용성(HA) 확장</h2>

<p>
현재 단일 Control Plane 구조는 SPOF(Single Point of Failure)를 가진다.
</p>

<ul>
<li>다중 Control Plane 구성 검토</li>
<li>외부 etcd 클러스터 구성 가능성 분석</li>
<li>로드밸런서 기반 API 서버 이중화 설계</li>
</ul>

<p>
노트북 환경 제약을 고려하여
물리적 확장이 아닌 구조 설계 수준까지 정리한다.
</p>

<hr>

<h2>2️⃣ GitLab CI 고도화 전략</h2>

<p>
현재 CI → Helm 자동 배포 구조를 다음 단계로 확장한다.
</p>

<ul>
<li>Protected Branch 정책 강화</li>
<li>Merge 승인 프로세스 고도화</li>
<li>다중 Runner 구조 설계</li>
<li>보안 스캔 단계 추가</li>
</ul>

<p>
단순 자동 배포를 넘어
운영 통제 기반 CI 체계로 확장한다.
</p>

<hr>

<h2>3️⃣ GitOps(ArgoCD) 연계 전략</h2>

<p>
현재는 CI 기반 직접 배포 구조이며,
향후에는 GitOps 모델로 전환을 검토한다.
</p>

<ul>
<li>ArgoCD 기반 선언적 배포 구조 설계</li>
<li>Git 상태와 클러스터 상태 동기화 자동화</li>
<li>Drift 감지 및 자동 복구 체계 구축</li>
</ul>

<p>
이는 기존 CI 구조를 대체하는 것이 아니라
운영 안정성을 강화하는 확장 전략이다.
</p>

<hr>

<h2>4️⃣ 분산 스토리지 확장 검토</h2>

<p>
현재는 NFS 기반 외부 스토리지를 사용하고 있다.
</p>

<ul>
<li>Ceph 등 분산 스토리지 구조 검토</li>
<li>고가용성 스토리지 설계 비교 분석</li>
<li>동적 프로비저닝 구조 고도화</li>
</ul>

<p>
단일 스토리지 서버 의존성을 줄이는 방향으로 설계 확장한다.
</p>

<hr>

<h2>5️⃣ HPA 기반 자동 스케일링 고도화</h2>

<ul>
<li>metrics-server 기반 HPA 구성</li>
<li>CPU/Memory 기준 자동 확장 정책 설계</li>
<li>부하 테스트 기반 스케일링 검증</li>
</ul>

<p>
정적 클러스터를 동적 확장 가능한 구조로 전환한다.
</p>

<hr>

<h2>6️⃣ 운영 안정성 자동 복구 전략 강화</h2>

<ul>
<li>Self-Healing 구조 검증</li>
<li>Alert 기반 자동 대응 전략 설계</li>
<li>HealthCheck 자동화 강화</li>
<li>스냅샷 기반 복구 전략 정립</li>
</ul>

<p>
장애 발생 시 수동 개입을 최소화하는
운영 자동 복구 체계를 목표로 한다.
</p>

<hr>

<h2>6️⃣ 운영 안정성 자동 복구 전략 강화</h2>

<ul>
  <li>Kubernetes Self-Healing 동작 검증 (Pod 재기동, Replica 유지)</li>
  <li>Alert 기반 대응 프로세스 설계 (Slack 알림 → 원인 분석 → 조치 흐름 문서화)</li>
  <li>Service CIDR / CNI 상태 자동 점검 로직 강화</li>
  <li>kubeadm reset 이후 자동 복구 플레이북 정립</li>
  <li>VM 스냅샷 기반 복구 시나리오 문서화</li>
</ul>

<p>
클러스터 및 GitLab 서버 장애 발생 시
수동 개입을 최소화하고,
탐지 → 알림 → 복구 → 재검증까지 이어지는
운영 자동 복구 체계를 강화하는 것을 목표로 한다.
</p>

<hr>

<h2>🔎 최종 확장 방향</h2>

<p>
본 프로젝트는 단순 구축 과제가 아니라,
“자동화 → 운영 통제 → 고가용성 → GitOps 기반 선언적 운영”
단계로 발전하는 구조를 목표로 한다.
</p>