<h1>확장 계획</h1>

<h2>Kubernetes 기반 인프라 향후 확장 및 고도화 전략</h2>

<p>
본 프로젝트는 PXE 기반 OS 자동 프로비저닝과
Ansible 기반 인프라 자동화, Kubernetes 클러스터 구축을 중심으로
플랫폼 인프라를 설계하였다.
</p>

<p>
향후 운영 환경 적용을 고려하여
보안, 자동화, 고가용성, 운영 관측 측면에서
다음과 같은 확장 전략을 고려하고 있다.
</p>

<hr>

<h2>1️⃣ Provisioning / Management Plane 분리</h2>

<p>
현재 PXE 서버와 Ansible 관리 노드를 하나의 서버에서 운영하고 있으나
운영 환경에서는 역할 분리를 통해 장애 영향 범위를 줄이고
관리 구조를 명확히 할 수 있다.
</p>

<ul>
<li>⬜ PXE 서버 : OS 프로비저닝 전용 서버</li>
<li>⬜ Ansible 관리 노드 : Day-2 운영 자동화 전용</li>
</ul>

<hr>

<h2>2️⃣ PXE 서비스 보안 강화 (FTP → HTTP/HTTPS 전환)</h2>

<p>
현재 OS 설치 리포지토리는 FTP 방식으로 제공되고 있으나
운영 환경에서는 HTTP 또는 HTTPS 기반 리포지토리 서버로 전환할 수 있다.
</p>

<ul>
<li>⬜ HTTP 기반 패키지 제공</li>
<li>⬜ HTTPS 인증 기반 보안 통신</li>
<li>⬜ 접근 제어 및 인증 적용</li>
</ul>

<hr>

<h2>3️⃣ GitOps 기반 운영 전환 (ArgoCD)</h2>

<p>
클러스터 운영 단계에서는 수동 배포 대신
GitOps 기반 운영 모델을 적용할 수 있다.
</p>

<ul>
<li>⬜ Git을 단일 Source of Truth로 사용</li>
<li>⬜ ArgoCD 기반 자동 동기화</li>
<li>⬜ 버전 기반 롤백 지원</li>
<li>⬜ 운영 변경 이력 관리</li>
</ul>

<hr>

<h2>4️⃣ 운영 자동화 플랫폼 확장 (AWX / Ansible Tower)</h2>

<ul>
<li>⬜ Web 기반 Ansible 실행 관리</li>
<li>⬜ RBAC 기반 접근 제어</li>
<li>⬜ 실행 이력 및 감사 로그</li>
<li>⬜ 승인 기반 배포 프로세스</li>
<li>⬜ Controller 이중화(HA)</li>
</ul>

<hr>

<h2>5️⃣ DHCP Failover 기반 PXE 고가용성</h2>

<ul>
<li>⬜ DHCP Primary / Secondary 구성</li>
<li>⬜ Lease 동기화</li>
<li>⬜ PXE 프로비저닝 고가용성 확보</li>
</ul>

<hr>

<h2>6️⃣ 모니터링 및 운영 관측 체계</h2>

<ul>
<li>✅ Prometheus 메트릭 수집</li>
<li>✅ Grafana 대시보드 시각화</li>
<li>✅ Alertmanager 기반 장애 알림</li>
</ul>

<hr>

<h2>7️⃣ Kubernetes Secret 관리 체계</h2>

<ul>
<li>⬜ Kubernetes Secret 기반 인증 관리</li>
<li>⬜ Hashicorp Vault 연동</li>
<li>⬜ CI/CD Secret 자동 주입</li>
</ul>

<hr>

<h2>8️⃣ Private Container Registry 운영</h2>

<ul>
<li>✅ GitLab Container Registry 구축</li>
<li>✅ Docker 이미지 Build 및 Push</li>
<li>✅ Kubernetes imagePullSecret 구성</li>
</ul>

<hr>

<h2>9️⃣ Kubernetes NetworkPolicy 적용</h2>

<ul>
<li>⬜ Namespace 간 통신 제한</li>
<li>⬜ Pod 간 접근 제어</li>
<li>⬜ Zero-Trust 네트워크 정책</li>
</ul>

<hr>

<h2>🔟 etcd 백업 자동화</h2>

<ul>
<li>⬜ etcd snapshot 자동 생성</li>
<li>⬜ 외부 백업 스토리지 저장</li>
<li>⬜ snapshot 기반 클러스터 복구</li>
</ul>

<hr>

<h2>1️⃣1️⃣ 외부 접근 구조 개선 (NodePort → Ingress 전환)</h2>
<p>
현재 외부 접근은 NodePort 방식으로 구성되어 있으나
운영 환경에서는 Ingress Controller 기반 구조로 전환하여
도메인 기반 라우팅 및 TLS 적용이 가능하다.
</p>
<ul>
<li>⬜ Ingress Controller 배포 (NGINX Ingress)</li>
<li>⬜ 도메인 기반 서비스 라우팅</li>
<li>⬜ TLS 인증서 적용</li>
<li>⬜ 단일 진입점 기반 트래픽 관리</li>
</ul>

<h2>확장 전략 요약</h2>

<pre>
Provisioning Layer
   ├ PXE 서비스 분리
   └ DHCP Failover

Automation Layer
   ├ Ansible 플랫폼(AWX)
   └ GitOps(ArgoCD)

Security Layer
   ├ Secret 관리
   ├ Private Registry
   └ NetworkPolicy

Observability Layer
   ├ Prometheus
   ├ Grafana
   └ Alertmanager
</pre>