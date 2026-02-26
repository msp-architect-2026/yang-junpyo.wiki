<h1>📘 Automation-Version-Management</h1>
<h2>Kubernetes Minor 버전 통일 전략</h2>

<h3>1️⃣ 설계 개요</h3>
<p>
본 자동화 구조는 Kubernetes 클러스터의 안정성과 호환성을 유지하기 위해
Control Plane과 Worker 노드 간 Minor 버전을 통일하는 전략을 기반으로 설계되었다.
</p>
<p>
버전 불일치는 kubeadm, kubelet, API Server 및 CNI 동작에 영향을 줄 수 있으므로,
클러스터 구성 단계에서 명시적 버전 관리 전략을 적용한다.
</p>

<h3>2️⃣ 버전 통일 원칙</h3>
<ul>
<li>Control Plane과 Worker는 동일 Minor 버전을 사용한다.</li>
<li>kubeadm, kubelet, kubectl은 동일 Minor 버전으로 설치한다.</li>
<li>설치 시 명시적 버전 변수를 사용하여 예측 가능한 배포를 수행한다.</li>
<li>자동 최신 업데이트는 허용하지 않는다.</li>
</ul>

<h3>3️⃣ 자동화 적용 전략</h3>
<p>
Kubernetes 설치 Role에서는 변수 기반 버전 관리를 적용한다.
</p>
<ul>
<li>예: k8s_version: 1.30.14</li>
<li>kubeadm, kubelet, kubectl에 동일 버전 명시</li>
<li>kubeadm init 시 --kubernetes-version 옵션 지정</li>
<li>패키지 versionlock 적용으로 자동 업데이트 방지</li>
</ul>

<h3>4️⃣ Control 기준 버전 동기화 전략</h3>
<ul>
<li>Control Plane 초기화 시 정의된 버전을 기준 버전으로 사용</li>
<li>Worker Join 전 kubelet 버전 확인</li>
<li>Minor 버전 불일치 시 Join 차단</li>
<li>Control → Worker 순서로 버전 동기화</li>
</ul>

<p>
Control Plane은 항상 기준 버전(Source of Truth) 역할을 수행한다.
</p>
<img width="543" height="60" alt="image" src="https://github.com/user-attachments/assets/baacc8d6-2426-4ccf-8470-290f2ab62ab5" />

<h3>5️⃣ 업그레이드 전략</h3>
<ul>
<li>Minor 업그레이드는 Control Plane부터 수행</li>
<li>API Server 안정성 확인 후 Worker 순차 업그레이드</li>
<li>각 노드 Ready 상태 검증 후 다음 단계 진행</li>
</ul>

<h3>6️⃣ 설계 구조의 특징</h3>
<ul>
<li>Minor 버전 통일을 통한 클러스터 일관성 확보</li>
<li>예측 가능한 자동화 배포</li>
<li>Join 오류 및 버전 충돌 방지</li>
<li>운영 환경 재현성 확보</li>
</ul>