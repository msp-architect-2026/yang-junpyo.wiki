<h1>📘 Automation-Recovery-Strategy</h1>
<h2>재현성 검증 및 Reset 이후 복구 자동화 로직</h2>

<h3>1️⃣ 설계 개요</h3>
<p>
본 자동화 구조는 Kubernetes 클러스터를 반복 실행 가능하고
재현 가능한 상태로 유지하기 위해 Recovery 전략을 포함하여 설계되었다.
</p>
<p>
클러스터는 언제든지 초기화 후 재구성 가능해야 하며,
자동화는 실패 상황에서도 복구 가능한 구조를 유지한다.
</p>

<h3>2️⃣ 재현성(Repeatability) 설계 원칙</h3>
<ul>
<li>이미 구성된 노드는 중복 구성하지 않는다.</li>
<li>Node 상태 기반 조건 분기 처리 적용</li>
<li>재실행 시 충돌 발생 요소 자동 정리</li>
<li>Cluster 상태와 자동화 실행 상태를 동기화</li>
</ul>

<h3>3️⃣ Worker 자동 복구 로직</h3>
<p>
Worker Join 단계에서는 Ready 상태를 기준으로 복구 여부를 판단한다.
</p>

<ul>
<li>Control Plane에서 현재 Node Ready 상태 확인</li>
<li>Ready 상태이면 Join 단계 생략</li>
<li>Ready 상태가 아니면 kubeadm reset 수행</li>
<li>CNI 설정 디렉토리 정리</li>
<li>kubelet 재시작</li>
<li>Control Plane에서 Join 명령 동적 생성</li>
<li>Join 재수행</li>
<li>Ready 상태가 될 때까지 대기</li>
</ul>

<p>
이를 통해 Join 실패, 네트워크 충돌, 이전 설정 잔존 문제를 자동으로 복구한다.
</p>

<h3>4️⃣ Reset 이후 재구성 전략</h3>
<ul>
<li>kubeadm reset -f를 통한 클러스터 상태 초기화</li>
<li>CNI 관련 디렉토리 제거</li>
<li>kubelet 재시작으로 서비스 상태 동기화</li>
<li>Join 명령 재생성 후 재등록 수행</li>
</ul>
<img width="487" height="106" alt="image" src="https://github.com/user-attachments/assets/72c453a0-d488-4379-a3c4-f06546588d82" />

<p>
Reset은 단순 초기화가 아닌,
재구성을 위한 준비 단계로 정의된다.
</p>

<h3>5️⃣ 완성 기준 확장 전략</h3>
<ul>
<li>별도 reset Role로 복구 로직 분리</li>
<li>iptables 체인 정리 자동화 추가</li>
<li>Cluster Validation 단계 명시적 분리</li>
<li>Control Plane 장애 복구 전략 확장</li>
</ul>

<h3>6️⃣ 설계 구조의 특징</h3>
<ul>
<li>재실행 가능 구조 보장</li>
<li>Node 상태 기반 복구 자동화</li>
<li>Join 실패 자동 복구 처리</li>
<li>클러스터 재현성 확보</li>
</ul>