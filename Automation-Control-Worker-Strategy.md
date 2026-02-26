<h1>📘 Automation-Control-Worker-Strategy</h1>
<h2>Control / Worker 자동 구성 전략</h2>

<hr>

<h2>1️⃣ 설계 개요</h2>

<p>
본 자동화 구조는 Kubernetes 클러스터를 Control Plane과 Worker 역할로 명확히 분리하여 자동 구성하는 전략을 기반으로 설계되었다.
구성 흐름은 항상 Control → Worker 순차 실행을 기준으로 한다.
</p>

<p>
Control Plane은 단일 기준 노드로 정의되며,
Worker 노드는 해당 기준 상태(Base Cluster State)에 종속적으로 참여하는 구조로 설계된다.
</p>

<hr>

<h2>2️⃣ 전체 구성 흐름</h2>

<p>클러스터 자동화는 다음 순서를 따른다.</p>

<ul>
  <li>Control Plane 초기화</li>
  <li>클러스터 기준 상태 생성</li>
  <li>Join 명령 생성</li>
  <li>Worker 노드 자동 Join</li>
  <li>Ready 상태 검증</li>
</ul>

<p>
Control Plane이 기준 상태를 먼저 생성하고,
Worker는 해당 기준 상태에 참여하는 구조로 설계된다.
</p>
<img width="486" height="176" alt="image" src="https://github.com/user-attachments/assets/4776b455-36da-4baa-95dd-ee76aed14ce1" />


<hr>

<h2>3️⃣ Control Plane 자동 구성 전략</h2>

<p>
Control Plane은 클러스터의 기준 상태(Base Cluster State)를 생성한다.
</p>

<ul>
  <li>컨테이너 런타임 설치</li>
  <li>Kubernetes 패키지 설치</li>
  <li>kubeadm init 수행</li>
  <li>API Server advertise address 설정</li>
  <li>Pod Network CIDR 설정</li>
  <li>Join Token 생성</li>
  <li>CNI 적용</li>
</ul>

<p>
Join Token은 Control Plane에서만 생성되며, Worker는 독립적으로 토큰을 생성하지 않는다.
</p>

<hr>

<h2>4️⃣ Worker 자동 Join 전략</h2>

<p>
Worker는 Control Plane 구성 완료 이후 자동으로 Join된다.
</p>

<ul>
  <li>Control Plane에서 현재 Node Ready 상태 확인</li>
  <li>Ready 상태이면 Join 생략</li>
  <li>Ready 상태가 아니면 reset 수행</li>
  <li>CNI 설정 정리</li>
  <li>kubelet 재시작</li>
  <li>Control Plane에서 Join 명령 생성</li>
  <li>Join 수행</li>
  <li>Ready 상태가 될 때까지 대기</li>
</ul>

<hr>

<h2>5️⃣ 확장 전략</h2>

<p>
Worker 확장은 Inventory에 노드를 추가하는 방식으로 수행된다.
</p>

<ul>
  <li>신규 Worker 추가</li>
  <li>Worker Playbook 재실행</li>
  <li>자동 Join 처리</li>
</ul>

<p>
수동 Join 명령 입력 없이 확장 가능하도록 설계되었다.
</p>

<hr>

<h2>6️⃣ 재실행 및 안정성 전략</h2>

<ul>
  <li>이미 Ready 상태인 노드는 변경하지 않음</li>
  <li>Join 충돌 시 reset 수행</li>
  <li>CNI 설정 정리 후 재시도</li>
  <li>Ready 상태 검증 기반 완료 처리</li>
</ul>