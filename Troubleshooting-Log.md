<h1>🛠️ 10. Troubleshooting & Recovery Log</h1>
<h2>실제 트러블슈팅 사례 및 복구 전략 기록</h2>

<p>
본 장에서는 Kubernetes 클러스터 구축 및 자동화 과정에서
발생한 실제 문제 사례와 진단 과정, 복구 전략을 기록한다.
</p>

<p>
단순 해결 결과가 아니라
로그 기반 원인 분석 → 구조적 판단 → 재발 방지 전략까지 포함한
운영형 트러블슈팅 문서이다.
</p>

<hr>

<h2>1️⃣ 컨테이너 런타임 불일치 문제</h2>

<p><strong>증상</strong>: kubelet 기동 실패 및 노드 NotReady 상태 지속</p>

<p><strong>로그 근거</strong>:</p>
<ul>
<li>container runtime endpoint 관련 오류 메시지 확인</li>
<li>kubelet이 서로 다른 runtime socket을 참조</li>
</ul>

<p><strong>원인 분석</strong>:</p>
<p>
containerd와 CRI-O가 혼재된 상태에서
kubelet이 서로 다른 runtime endpoint를 참조하며 충돌 발생.
</p>

<p><strong>해결</strong>:</p>
<ul>
<li>단일 런타임(CRI-O)로 통일</li>
<li>kubelet 설정 파일의 container-runtime-endpoint 재정의</li>
<li>불필요한 런타임 패키지 제거</li>
</ul>

<p><strong>운영 교훈</strong>:</p>
<ul>
<li>컨테이너 런타임은 반드시 단일화해야 한다</li>
<li>자동화 환경에서는 런타임 선택도 설계 요소이다</li>
</ul>

<hr>

<h2>2️⃣ Pod CIDR 충돌 문제</h2>

<p><strong>증상</strong>: Calico Pod Init 상태 지속, 네트워크 초기화 실패</p>

<p><strong>로그 근거</strong>:</p>
<ul>
<li>CNI 초기화 오류</li>
<li>Pod 네트워크 설정 실패 메시지</li>
</ul>

<p><strong>원인 분석</strong>:</p>
<p>
Pod CIDR 대역이 기존 네트워크 또는 호스트 네트워크와 충돌.
라우팅 테이블에서 동일 대역 확인.
</p>

<p><strong>해결</strong>:</p>
<ul>
<li>kubeadm init 시 --pod-network-cidr 재설정</li>
<li>클러스터 초기화 후 재적용</li>
</ul>

<p><strong>운영 교훈</strong>:</p>
<ul>
<li>네트워크 대역 설계는 사전 문서화가 필수</li>
<li>Pod CIDR과 물리 네트워크는 분리해야 한다</li>
</ul>

<hr>

<h2>3️⃣ Kubernetes Minor 버전 불일치</h2>

<p><strong>증상</strong>: Worker Join 실패</p>

<p><strong>로그 근거</strong>:</p>
<ul>
<li>Control Plane과 Worker 버전 mismatch 경고</li>
</ul>

<p><strong>원인 분석</strong>:</p>
<p>
자동 설치 과정에서 kubeadm/kubelet 버전 고정이 누락되어
서로 다른 minor 버전 설치됨.
</p>

<p><strong>해결</strong>:</p>
<ul>
<li>모든 노드에서 동일 버전으로 패키지 고정</li>
<li>Version Management 전략 수립</li>
</ul>

<p><strong>운영 교훈</strong>:</p>
<ul>
<li>Kubernetes는 minor 버전 정합성이 매우 중요</li>
<li>자동화에는 반드시 버전 고정 전략이 필요</li>
</ul>

<hr>

<h2>4️⃣ TLS 재조인 오류</h2>

<p><strong>증상</strong>: Worker 재조인 시 인증 실패</p>

<p><strong>로그 근거</strong>:</p>
<ul>
<li>x509 인증 오류</li>
<li>Node already exists 관련 경고</li>
</ul>

<p><strong>원인 분석</strong>:</p>
<p>
이전 노드 인증 정보와 인증서가 남아 있어
새로운 Join 요청과 충돌.
</p>

<p><strong>해결</strong>:</p>
<ul>
<li>kubeadm reset 수행</li>
<li>노드 리소스 삭제 후 재조인</li>
</ul>

<p><strong>운영 교훈</strong>:</p>
<ul>
<li>인증 관련 문제는 상태 잔존 여부를 먼저 의심</li>
<li>Reset 전략은 운영 문서에 포함되어야 한다</li>
</ul>

<hr>

<h2>5️⃣ CNI 초기화 실패</h2>

<p><strong>증상</strong>: calico-node Init 상태 반복</p>

<p><strong>로그 근거</strong>:</p>
<ul>
<li>NetworkPluginNotReady 오류</li>
<li>iptables 관련 충돌 메시지</li>
</ul>

<p><strong>원인 분석</strong>:</p>
<p>
iptables 체인 충돌 또는 legacy/nft 혼용으로 CNI 적용 실패.
</p>

<p><strong>해결</strong>:</p>
<ul>
<li>iptables 모드 통일</li>
<li>기존 체인 초기화 후 CNI 재적용</li>
</ul>

<p><strong>운영 교훈</strong>:</p>
<ul>
<li>네트워크 계층 문제는 CNI 증상으로 나타난다</li>
<li>OS 레벨 설정과 K8s 네트워크는 분리해서 분석해야 한다</li>
</ul>

<hr>

<h2>6️⃣ Service CIDR 접근 실패</h2>

<p><strong>증상</strong>: ClusterIP 접근 불가</p>

<p><strong>로그 근거</strong>:</p>
<ul>
<li>CoreDNS 통신 실패</li>
<li>kube-proxy 관련 오류</li>
</ul>

<p><strong>원인 분석</strong>:</p>
<p>
Service CIDR 라우팅이 정상 구성되지 않았거나
kube-proxy 규칙 미적용 상태.
</p>

<p><strong>해결</strong>:</p>
<ul>
<li>kube-proxy 재배포</li>
<li>Service CIDR 설정 재검증</li>
</ul>

<p><strong>운영 교훈</strong>:</p>
<ul>
<li>Service 네트워크는 CNI와 별개로 점검해야 한다</li>
</ul>

<hr>

<h2>7️⃣ iptables 체인 꼬임 문제</h2>

<p><strong>증상</strong>: 네트워크 정책 미적용</p>

<p><strong>원인 분석</strong>:</p>
<p>
nftables와 legacy iptables 혼용으로 규칙 충돌 발생.
</p>

<p><strong>해결</strong>:</p>
<ul>
<li>iptables 모드 통일</li>
<li>자동화로 정책 고정</li>
</ul>

<p><strong>운영 교훈</strong>:</p>
<ul>
<li>OS 방화벽 정책은 자동화 대상이다</li>
</ul>

<hr>

<h2>8️⃣ 멀티 NIC 환경 오류</h2>

<p><strong>증상</strong>: Node IP 잘못 감지</p>

<p><strong>원인 분석</strong>:</p>
<p>
kubelet이 의도하지 않은 NIC를 선택.
</p>

<p><strong>해결</strong>:</p>
<ul>
<li>node-ip 명시적 지정</li>
</ul>

<p><strong>운영 교훈</strong>:</p>
<ul>
<li>멀티 NIC 환경에서는 자동 감지를 신뢰하면 안 된다</li>
</ul>

<hr>

<h2>9️⃣ kubeadm 중복 실행으로 인한 Control Plane 꼬임</h2>

<p><strong>문제</strong>: kubeadm init 재실행 시 다수 preflight 오류 발생</p>

<ul>
  <li>Port 6443 already in use</li>
  <li>/etc/kubernetes/manifests 존재</li>
  <li>/var/lib/etcd 데이터 잔존</li>
</ul>

<p><strong>원인 분석</strong>:</p>

<p>
Control Plane 일부가 이미 생성된 상태에서 init을 재실행하여
포트 점유 및 etcd 데이터 충돌이 발생한 구조적 문제였다.
</p>

<p><strong>해결</strong>:</p>

<ul>
  <li>kubeadm reset 수행</li>
  <li>etcd 및 manifests 정리</li>
  <li>정상 상태에서 재-init</li>
</ul>

<p><strong>운영 교훈</strong>:</p>

<ul>
  <li>kubeadm init은 멱등(idempotent)하지 않다</li>
  <li>중복 실행 시 클러스터 상태가 쉽게 꼬일 수 있다</li>
  <li>Reset 전략 또는 스냅샷 복구 전략이 필수</li>
</ul>

<hr>

<h2>🔟 CNI 완료 기준 오판 사례 (apply ≠ Running)</h2>

<p><strong>문제</strong>: calico apply 성공 이후에도 kube-controllers가 ErrImagePull 상태</p>

<p><strong>원인</strong>:</p>

<ul>
  <li>외부 레지스트리 접근 불가</li>
  <li>HTTPS 통신 불안정</li>
</ul>

<p><strong>진단 과정</strong>:</p>

<ol>
  <li>ip route 확인</li>
  <li>ping 8.8.8.8 (L3 확인)</li>
  <li>curl -I https://registry-1.docker.io/v2/ (HTTPS 확인)</li>
  <li>crictl pull 직접 수행</li>
</ol>

<p><strong>해결</strong>:</p>

<ul>
  <li>외부 통신 정상화</li>
  <li>이미지 수동 pull 후 Pod 재생성</li>
  <li>calico 관련 Pod 모두 Running 확인</li>
</ul>

<p><strong>운영 교훈</strong>:</p>

<ul>
  <li>kubectl apply 성공은 완료 기준이 아니다</li>
  <li>CNI는 모든 관련 Pod가 Running/Ready일 때 완료</li>
  <li>네트워크 문제는 쿠버 문제로 오인하기 쉽다</li>
</ul>

<hr>

<h2>🔎 최종 운영 원칙</h2>

<ul>
<li>네트워크부터 확인하고 쿠버를 의심하라</li>
<li>버전은 반드시 고정하라</li>
<li>런타임은 단일화하라</li>
<li>apply 성공이 끝이 아니다</li>
<li>Reset 전략을 항상 준비하라</li>
</ul>