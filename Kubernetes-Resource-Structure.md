<h1>🗂️ 5. Kubernetes Resource Architecture</h1>
<h2>클러스터 내부 리소스 상호작용 구조</h2>

<p>
본 페이지는 Kubernetes 클러스터 내부 리소스(Node, Pod, Service, Deployment)의
상호작용 구조와 네트워크 및 스토리지 동작 원리를 설명한다.
</p>

<hr>

<h2>1️⃣ Node / Pod / Service / Deployment 관계</h2>

<h3>🔹 Node</h3>
<ul>
  <li>Pod가 스케줄링되는 실행 단위 서버</li>
  <li>kubelet과 kube-proxy가 동작</li>
</ul>

<h3>🔹 Deployment</h3>
<ul>
  <li>원하는 Pod 개수를 선언적으로 정의</li>
  <li>ReplicaSet을 생성하여 Pod 수 유지</li>
  <li>롤링 업데이트 및 자가 복구 수행</li>
</ul>

<h3>🔹 Pod</h3>
<ul>
  <li>컨테이너 실행 최소 단위</li>
  <li>CNI를 통해 Pod CIDR(10.244.x.x) IP 할당</li>
  <li>Node 위에 생성됨</li>
</ul>
<img width="551" height="523" alt="image" src="https://github.com/user-attachments/assets/94869c92-7bc2-4329-ae21-d7eab41880bc" />


<h3>🔹 Service</h3>
<ul>
  <li>Pod 집합을 하나의 네트워크 엔드포인트로 추상화</li>
  <li>고정 ClusterIP 제공 (10.96.x.x)</li>
  <li>Selector를 통해 Pod와 연결</li>
</ul>

<p><strong>관계 흐름</strong></p>
<p>
Deployment → ReplicaSet → Pod 생성 →  
Pod는 특정 Node에 스케줄링 →  
Service는 Label Selector로 Pod 그룹을 참조 →  
Endpoint 객체가 실제 Pod IP를 매핑
<img width="551" height="212" alt="image" src="https://github.com/user-attachments/assets/d46ba154-1b64-4727-a11c-169d2fb77f37" />

</p>

<hr>

<h2>2️⃣ kube-proxy 및 Service 동작 원리</h2>

<p>
Service는 고정된 ClusterIP를 제공하지만 실제 트래픽은 Pod로 전달된다.
이 과정에서 kube-proxy가 핵심 역할을 수행한다.
</p>

<ul>
  <li>각 Node에 DaemonSet 형태로 실행</li>
  <li>iptables/IPVS 규칙 생성</li>
  <li>ClusterIP → Pod IP 로 트래픽 라우팅</li>
</ul>

<p><strong>트래픽 흐름</strong></p>
<p>
Client → ClusterIP(10.96.x.x) → kube-proxy →  
Endpoint → Pod IP(10.244.x.x)
<img width="521" height="239" alt="image" src="https://github.com/user-attachments/assets/1ecb1d35-1d2a-4b9e-8295-803c7ac09361" />

</p>

<hr>

<h2>3️⃣ Calico CNI 동작 구조</h2>

<h3>🔹 Pod IP 할당</h3>
<ul>
  <li>Pod CIDR: 10.244.0.0/16</li>
  <li>각 Pod에 고유 IP 부여</li>
</ul>

<h3>🔹 Node 간 통신</h3>
<ul>
  <li>Node IP: 192.168.0.x</li>
  <li>Calico가 라우팅 정보 구성</li>
  <li>Pod-to-Pod 통신 가능</li>
</ul>

<p>
Calico는 각 노드에 calico-node를 실행하며
BGP 또는 라우팅 테이블을 구성하여 Pod 네트워크를 연결한다.
</p>

<hr>

<h2>4️⃣ StorageClass / PV / PVC 동작 흐름</h2>

<p><strong>스토리지 관계 구조</strong></p>

<p>
StorageClass → PersistentVolume(PV) →  
PersistentVolumeClaim(PVC) → Pod 마운트
</p>

<ul>
  <li>StorageClass는 동적 프로비저닝 정책 정의</li>
  <li>PVC는 필요한 용량/속성 요청</li>
  <li>PV가 조건에 맞게 바인딩</li>
  <li>Pod에 Volume 형태로 마운트</li>
</ul>

<p>
이를 통해 Stateful 서비스 운영이 가능하다.
</p>

<hr>

<h2>5️⃣ HPA 및 확장 구조 개요</h2>

<p>
HPA(Horizontal Pod Autoscaler)는 리소스 사용량을 기반으로
Pod 개수를 자동 조정한다.
</p>

<ul>
  <li>metrics-server를 통해 CPU/메모리 지표 수집</li>
  <li>목표 사용률(Target Utilization)과 비교</li>
  <li>Replica 수 자동 증가/감소</li>
  <li>Service가 자동으로 트래픽 분산</li>
</ul>

<p><strong>확장 흐름</strong></p>
<p>
Metric 수집 → HPA 판단 → Replica 증가 →  
새 Pod 생성 → Service Endpoint 자동 추가
</p>

<hr>

<h2>✅ 전체 상호작용 요약</h2>

<p>
Deployment가 Pod를 생성하고,  
Service는 Label Selector로 Pod를 그룹화하며,  
kube-proxy가 트래픽을 라우팅하고,  
Calico가 Pod 네트워크를 연결한다.  
스토리지는 PVC를 통해 Pod에 마운트되며,  
HPA는 부하에 따라 Pod 수를 자동 조절한다.
</p>