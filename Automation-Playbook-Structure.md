<h1>📘 Automation-Playbook-Structure</h1>
<h2>Ansible Playbook 구조 및 Role 분리 전략</h2>

<hr>

<h2>1️⃣ 설계 목적</h2>

<p>
본 Playbook 구조는 Kubernetes 멀티 노드 클러스터를
재현 가능하고 확장 가능한 자동화 구조로 구성하기 위해 설계되었다.
</p>

<p>설계 목표는 다음과 같다.</p>

<ul>
  <li>Kubernetes 클러스터 자동 구성</li>
  <li>Control / Worker 역할 분리</li>
  <li>재실행 안전성 확보</li>
  <li>기능 단위 책임 분리</li>
  <li>Reset 이후 재구성 가능 구조 확보</li>
</ul>

<hr>

<h2>2️⃣ 설계 철학</h2>

<h3>🔹 1. Single Responsibility per Role</h3>
<p>각 Role은 하나의 책임만을 수행한다.</p>

<h3>🔹 2. Orchestration Layer 분리</h3>
<p>
Playbook은 실행 순서를 정의하고,
Role은 실제 구성 작업을 수행한다.
</p>

<h3>🔹 3. Control / Worker 논리 분리</h3>
<p>Inventory 그룹 기반으로 자동 역할을 매핑한다.</p>

<h3>🔹 4. 재실행 및 Reset 고려 설계</h3>
<p>
클러스터는 언제든지 초기화 후 재구성 가능해야 하며,
자동화는 idempotent 구조로 설계한다.
</p>

<hr>

<h2>3️⃣ 최종 Playbook 계층 구조 (Kubernetes 기준)</h2>

<pre>
ansible-k8s/
├── ansible.cfg
├── inventory/
│   ├── inventory.ini
│   ├── group_vars/
│   └── host_vars/
├── playbooks/
│   ├── site.yml
│   ├── prepare.yml
│   ├── control-plane.yml
│   └── worker.yml
└── roles/
    ├── common
    ├── container-runtime
    ├── kubernetes-install
    ├── control-plane-init
    ├── worker-join
    ├── cni-calico
    └── reset
</pre>
<img width="319" height="448" alt="image" src="https://github.com/user-attachments/assets/75e7ab15-69fe-4b65-96d7-6f9af41337ef" />


<hr>

<h2>4️⃣ Playbook 오케스트레이션 전략</h2>

<h3>🔹 site.yml (Single Entry Point)</h3>

<pre>
import_playbook: prepare.yml
import_playbook: control-plane.yml
import_playbook: worker.yml
</pre>

<ul>
  <li>전체 Kubernetes 자동화를 단일 실행 지점으로 통합</li>
  <li>단계별 실행 및 검증 가능</li>
  <li>Control → Worker 순차 실행 구조 유지</li>
</ul>

<hr>

<h2>5️⃣ Role 구성 및 책임 정의</h2>

<p>
Role은 기능 단위로 분리되며, 각 계층별 책임을 명확히 정의한다.
</p>

<h3>🔹 Node Base Layer</h3>

<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Role</th>
    <th>주요 책임</th>
  </tr>
  <tr>
    <td>common</td>
    <td>OS 표준화, sysctl 설정, 커널 모듈 로드, swap 비활성화</td>
  </tr>
  <tr>
    <td>container-runtime</td>
    <td>CRI-O 설치 및 kubelet 연동 설정</td>
  </tr>
  <tr>
    <td>kubernetes-install</td>
    <td>kubeadm / kubelet 설치 및 Minor 버전 고정</td>
  </tr>
</table>

<br>

<h3>🔹 Cluster Control Layer</h3>

<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Role</th>
    <th>주요 책임</th>
  </tr>
  <tr>
    <td>control-plane-init</td>
    <td>kubeadm init 수행, API Server 초기화, Control Plane 구성</td>
  </tr>
  <tr>
    <td>cni-calico</td>
    <td>Calico CNI 설치 및 네트워크 구성</td>
  </tr>
</table>

<br>

<h3>🔹 Worker Expansion Layer</h3>

<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Role</th>
    <th>주요 책임</th>
  </tr>
  <tr>
    <td>worker-join</td>
    <td>Control Plane에서 생성된 Join 명령을 통해 Worker 노드 클러스터 등록</td>
  </tr>
  <tr>
    <td>reset</td>
    <td>kubeadm reset 수행 및 재구성을 위한 상태 초기화</td>
  </tr>
</table>

<hr>

<h2>6️⃣ 실행 흐름</h2>

<p>
Provision → Node Standardization → Runtime Install → Control Plane Init → Worker Join → CNI Apply → Cluster Validation → Reset 가능 상태 유지
</p>