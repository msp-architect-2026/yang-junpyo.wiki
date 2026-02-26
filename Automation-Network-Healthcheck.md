<h1>📘 Automation-Network-Healthcheck</h1>
<h2>Service CIDR 및 CNI 헬스체크 자동화 구조</h2>

<hr>

<h2>1️⃣ 설계 개요</h2>

<p>
본 자동화 구조는 Kubernetes 클러스터의 네트워크 안정성을 보장하기 위해
Service CIDR, Pod CIDR, CNI 상태를 자동 검증하는 헬스체크 구조를 포함한다.
</p>

<p>
클러스터 네트워크는 다음 3가지 영역의 정합성을 유지해야 한다.
</p>

<ul>
  <li>Service CIDR</li>
  <li>Pod CIDR</li>
  <li>CNI 동작 상태</li>
</ul>

<hr>

<h2>2️⃣ Service CIDR 검증 전략</h2>

<p>
kube-apiserver에 설정된 service-cluster-ip-range 값을 기준으로
Service 네트워크 대역의 정합성을 확인한다.
</p>

<pre>
--service-cluster-ip-range=10.96.0.0/12
</pre>

<p>자동화 검증 항목:</p>

<ul>
  <li>kubernetes 기본 서비스 ClusterIP 확인 (10.96.0.1)</li>
  <li>CoreDNS 서비스 ClusterIP 확인 (10.96.0.10)</li>
  <li>Service CIDR과 Pod CIDR 간 충돌 여부 확인</li>
</ul>

<hr>

<h2>3️⃣ Pod CIDR 정합성 검증</h2>

<p>
각 Node에 할당된 podCIDR이 일관된 네트워크 대역 내에 존재하는지 확인한다.
</p>

<pre>
kubectl get nodes -o jsonpath='{.items[*].spec.podCIDR}'
</pre>

<p>검증 항목:</p>

<ul>
  <li>Pod CIDR 대역이 10.244.0.0/16 범위 내 존재</li>
  <li>Node 간 CIDR 중복 없음</li>
  <li>Service CIDR과 충돌 없음</li>
</ul>

<hr>

<h2>4️⃣ CNI 헬스체크 구조</h2>

<p>
Calico CNI가 정상 동작하는지 다음 기준으로 검증한다.
</p>

<pre>
kubectl get pods -n kube-system | grep calico
</pre>

<p>검증 항목:</p>

<ul>
  <li>calico-node DaemonSet 전 노드 Running 상태</li>
  <li>calico-kube-controllers Running 상태</li>
  <li>CrashLoopBackOff 또는 Pending 상태 없음</li>
</ul>

<hr>

<h2>5️⃣ Service 동작 검증</h2>

<p>
기본 Service 동작 여부를 확인한다.
</p>

<pre>
kubectl get svc -A
</pre>

<p>검증 항목:</p>

<ul>
  <li>kubernetes 기본 서비스 정상 생성</li>
  <li>CoreDNS 서비스 정상 생성</li>
  <li>ClusterIP 대역이 Service CIDR 범위 내 존재</li>
</ul>

<hr>

<h2>6️⃣ 자동화 설계 방향</h2>

<p>
헬스체크는 Playbook 실행 이후 Validation 단계에서 수행되며,
다음 조건을 만족해야 완료로 간주한다.
</p>

<ul>
  <li>모든 Node Ready 상태</li>
  <li>모든 CNI Pod Running 상태</li>
  <li>Service CIDR 및 Pod CIDR 정합성 유지</li>
</ul>

<p>
이 구조를 통해 클러스터 네트워크의 기본 안정성을 자동 검증하고,
재실행 및 Reset 이후에도 동일한 네트워크 정합성을 보장한다.
<img width="553" height="378" alt="image" src="https://github.com/user-attachments/assets/2a217c3e-af90-4cc8-a57b-943a2fc5c22c" />

</p>