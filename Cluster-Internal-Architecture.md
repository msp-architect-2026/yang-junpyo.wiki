<h1>🗂️ 6. Cluster Internal Architecture</h1>
<h2>Kubernetes 내부 컴포넌트 및 네트워크 구조</h2>

<p>
본 페이지는 현재 구축된 Kubernetes 클러스터의 내부 컴포넌트 구조와
Control Plane과 Worker 간 상호작용 흐름을 설명한다.
</p>

<ul>
  <li>Kubernetes v1.30.14</li>
  <li>Container Runtime: CRI-O 1.30.10</li>
  <li>Pod CIDR: 10.244.0.0/16</li>
  <li>Service CIDR: 10.96.0.0/12</li>
  <li>1 Control Plane + 3 Worker 구성</li>
</ul>

<hr>

<h2>1️⃣ Control Plane 컴포넌트</h2>

<h3>🔹 kube-apiserver</h3>
<ul>
  <li>클러스터의 모든 요청을 처리하는 중앙 진입점</li>
  <li>kubectl, kubelet, scheduler, controller-manager와 통신</li>
  <li>Service Cluster IP Range: 10.96.0.0/12</li>
</ul>

<h3>🔹 etcd</h3>
<ul>
  <li>클러스터 상태 저장소</li>
  <li>Pod, Service, Node, Config 정보 저장</li>
  <li>Control Plane 내부에서 로컬 실행</li>
</ul>

<h3>🔹 kube-scheduler</h3>
<ul>
  <li>새 Pod 생성 시 배치될 Node 결정</li>
  <li>리소스 사용량 및 정책 기반 스케줄링</li>
</ul>

<h3>🔹 kube-controller-manager</h3>
<ul>
  <li>Replica 수 유지</li>
  <li>Node 상태 감시</li>
  <li>Endpoint 자동 관리</li>
</ul>
<img width="604" height="479" alt="image" src="https://github.com/user-attachments/assets/50bedaf7-0705-496a-b1ba-1843fd0afd9e" />

<hr>

<h2>2️⃣ Worker Node 컴포넌트</h2>

<h3>🔹 kubelet</h3>
<ul>
  <li>각 Node에서 실행되는 핵심 에이전트</li>
  <li>API Server와 TLS 기반 통신</li>
  <li>CRI-O와 연동하여 컨테이너 실행</li>
</ul>

<p>
kubelet → CRI-O → Container 실행 구조로 동작한다.
</p>

<h3>🔹 kube-proxy</h3>
<ul>
  <li>각 Node에 DaemonSet 형태로 실행</li>
  <li>iptables/IPVS 규칙 생성</li>
  <li>Service → Pod 트래픽 라우팅 수행</li>
</ul>

<hr>

<h2>3️⃣ 네트워크 컴포넌트</h2>

<h3>🔹 Calico (CNI)</h3>
<ul>
  <li>Pod CIDR: 10.244.0.0/16</li>
  <li>각 Pod에 고유 IP 할당</li>
  <li>Node 간 라우팅 테이블 구성</li>
  <li>Pod-to-Pod 통신 지원</li>
</ul>

<h3>🔹 CoreDNS</h3>
<ul>
  <li>Service 이름 기반 DNS 해석</li>
  <li>ClusterIP: 10.96.0.10</li>
  <li>Pod 내부 통신 지원</li>
</ul>

<hr>

<h2>4️⃣ Control Plane ↔ Worker 상호작용 구조</h2>

<p><strong>Pod 생성 흐름</strong></p>

<p>
1. 사용자가 Deployment 생성<br>
2. kube-apiserver 요청 수신<br>
3. etcd에 상태 저장<br>
4. scheduler가 배치 Node 결정<br>
5. kubelet이 Pod 생성 요청 수신<br>
6. CRI-O를 통해 컨테이너 실행<br>
7. Calico가 Pod IP 할당<br>
8. Service Endpoint에 자동 등록<br>
</p>

<p><strong>트래픽 흐름</strong></p>

<p>
Client → ClusterIP (10.96.x.x) → kube-proxy →  
Pod IP (10.244.x.x) → 컨테이너
</p>

<hr>

<h2>5️⃣ 내부 아키텍처 전체 요약</h2>

<p>
Control Plane은 상태 관리 및 스케줄링을 담당하고,  
Worker Node는 실제 컨테이너 실행을 담당한다.  
Calico는 Pod 네트워크를 구성하고,  
kube-proxy는 Service 트래픽을 전달하며,  
CoreDNS는 이름 기반 통신을 지원한다.
</p>

<p>
현재 클러스터는 모든 내부 컴포넌트가 정상 실행 중이며
Control Plane과 Worker 간 통신이 안정적으로 구성된 상태이다.
</p>