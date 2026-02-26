<h1>🌐 Automation-Network-Stability-Strategy</h1>
<h3>멀티 NIC 자동 감지 및 node-ip 자동 설정 전략</h3>

<hr>

<h2>1. 설계 배경</h2>

<p>
본 프로젝트는 VMware 기반 가상 환경에서 구성되었으며,
각 Kubernetes 노드는 멀티 NIC 구조를 가진다.
</p>

<ul>
  <li><strong>Cluster Network</strong> : 192.168.0.0/24</li>
  <li><strong>External Network</strong> : 192.168.2.0/24 (default route)</li>
</ul>

<p>
default route는 External NIC에 설정되어 있으며,
클러스터 내부 통신은 Cluster Network를 통해 수행된다.
</p>

<p>
멀티 NIC 환경에서 kubelet이 node-ip를 명시적으로 설정하지 않을 경우,
운영체제의 인터페이스 선택 정책에 따라 잘못된 IP가 Node의 InternalIP로 등록될 수 있다.
</p>

<p>
따라서 본 프로젝트에서는 멀티 NIC 환경에서의 네트워크 안정성을 확보하기 위해
node-ip 자동 설정 전략을 설계 단계에 포함한다.
</p>

<hr>

<h2>2. 문제 정의</h2>

<p>멀티 NIC 환경에서 node-ip를 명시하지 않을 경우 다음과 같은 문제가 발생할 수 있다.</p>

<ul>
  <li>Node InternalIP가 External Network IP로 등록</li>
  <li>Calico CNI 통신 불안정</li>
  <li>Pod 간 통신 장애</li>
  <li>kubeadm reset 이후 재구성 시 IP 불일치 발생</li>
</ul>

<p>
특히 인터페이스 이름(ens160, ens192 등)은 노드마다 다를 수 있으므로
인터페이스 이름 기반 고정 설정은 재현성을 보장하지 못한다.
</p>

<hr>

<h2>3. 설계 목표</h2>

<ul>
  <li>인터페이스 이름에 의존하지 않는 구조</li>
  <li>default route에 의존하지 않는 node-ip 결정 방식</li>
  <li>PXE 재설치 이후에도 동일 동작 보장</li>
  <li>kubeadm reset 이후 자동 복구 가능 구조</li>
  <li>클러스터 내부 통신망(192.168.0.0/24) 기준 일관성 유지</li>
</ul>

<hr>

<h2>4. 최종 설계 전략</h2>

<h3>4.1 Cluster Network CIDR 기반 IP 탐지</h3>

<p>
Cluster Network 대역을 명시적으로 정의하고,
해당 대역에 속하는 IP를 node-ip로 사용한다.
</p>

<pre>
cluster_network_cidr: 192.168.0.0/24
</pre>

<p>
Ansible Facts 중 ansible_all_ipv4_addresses를 활용하여
해당 CIDR에 속하는 IP를 탐지한다.
</p>

<hr>

<h3>4.2 kubelet node-ip 명시적 설정</h3>

<p>systemd drop-in 파일을 생성하여 kubelet 실행 시 node-ip를 명시한다.</p>

<pre>
/etc/systemd/system/kubelet.service.d/20-nodeip.conf
</pre>

<pre>
Environment="KUBELET_EXTRA_ARGS=--node-ip={{ cluster_ip_detected }}"
</pre>

<p>설정 반영 후:</p>

<pre>
systemctl daemon-reload
systemctl restart kubelet
</pre>

<hr>

<h3>4.3 Control Plane advertise-address 일관성 유지</h3>

<p>
kubeadm init 실행 시 Cluster Network IP를 명시적으로 지정한다.
</p>

<pre>
--apiserver-advertise-address={{ cluster_ip_detected }}
</pre>

<p>
이를 통해 API Server, Worker Join, InternalIP 간 정합성을 유지한다.
</p>

<hr>

<h2>5. 기대 효과</h2>

<ul>
  <li>멀티 NIC 환경에서의 네트워크 안정성 확보</li>
  <li>인터페이스 이름 변경에 영향받지 않는 구조</li>
  <li>재설치 및 재구성 시 동일 결과 보장</li>
  <li>클러스터 통신망 기준 InternalIP 일관성 유지</li>
</ul>

<hr>

<h2>6. 정리</h2>

<p>
본 전략은 멀티 NIC 환경에서 발생 가능한 node-ip 오인식 문제를
구조적으로 방지하기 위한 설계 전략이다.
</p>

<p>
인터페이스 이름이나 default route에 의존하지 않고,
Cluster Network CIDR 기반 탐지 방식을 적용함으로써
재현성과 안정성을 동시에 확보한다.
<img width="545" height="157" alt="image" src="https://github.com/user-attachments/assets/a25c1272-6bbf-424d-a043-5cf73c5fb869" />

</p>