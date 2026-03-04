
<img width="1750" height="783" alt="image" src="https://github.com/user-attachments/assets/4c2f1cf7-c062-4968-be02-d4a269019331" />

<h1>⚙️ Ansible 기반 인프라 자동화</h1>

<p>
본 프로젝트에서는 Kubernetes 클러스터 구축 과정에서 발생하는
반복적인 서버 구성 작업을 자동화하기 위해
Ansible 기반 Infrastructure as Code 구조를 설계하였다.
</p>

<p>
PXE를 통해 OS가 자동 설치된 이후,
Ansible Playbook을 통해 Kubernetes 노드 구성,
컨테이너 런타임 설치, Control Plane 구성,
Worker Join 및 네트워크 설정이 자동 수행된다.
</p>

<hr>

<details>
<summary><strong>1️⃣ Ansible 자동화 아키텍처</strong></summary>

<p>
Ansible Control Node는 SSH 기반 Agentless 방식으로
Kubernetes 클러스터 전체 노드를 관리한다.
</p>

<pre>
Ansible Control Node
        │
        │ SSH
        ▼
 ┌──────────────┐
 │ Control Node │
 └──────────────┘
        │
        ▼
 ┌──────────────┐
 │ Worker Nodes │
 └──────────────┘
        │
        ▼
 ┌──────────────┐
 │ Storage Node │
 └──────────────┘
</pre>

<ul>
<li>Agentless SSH 기반 관리</li>
<li>Playbook 기반 자동 구성</li>
<li>Role 기반 작업 분리</li>
<li>재실행 가능 구조(Idempotent)</li>
</ul>

</details>

<hr>

<details>
<summary><strong>2️⃣ 자동화 설계 원칙</strong></summary>

<ul>

<li><strong>Role 기반 자동화 구조</strong><br>
각 역할을 독립 Role로 분리하여 유지보수성을 확보하였다.</li>

<li><strong>Control / Worker 역할 분리</strong><br>
Inventory 그룹 기반으로 Control Plane과 Worker 노드를 구분하였다.</li>

<li><strong>Idempotent 구조</strong><br>
Playbook 재실행 시 기존 구성을 변경하지 않도록 설계하였다.</li>

<li><strong>재현 가능한 인프라 환경</strong><br>
PXE + Ansible 구조를 통해 동일 환경 재구성을 보장한다.</li>

</ul>

</details>

<hr>

<details>
<summary><strong>3️⃣ Playbook 실행 흐름</strong></summary>

<p>
Ansible 자동화는 Kubernetes 클러스터 구성 단계를 기준으로
순차적으로 실행된다.
</p>

<pre>
Node Provisioning (PXE)
        │
        ▼
Node Standardization
(common Role)
        │
        ▼
Container Runtime Install
(CRI-O)
        │
        ▼
Control Plane Init
(kubeadm init)
        │
        ▼
Worker Join
(kubeadm join)
        │
        ▼
CNI Network Apply
(Calico)
        │
        ▼
Cluster Validation
</pre>

<p>
이 실행 흐름을 통해 Kubernetes 클러스터가
완전 자동화된 방식으로 구성된다.
</p>

</details>

<hr>

<details>
<summary><strong>4️⃣ 자동화 범위</strong></summary>

<ul>

<li>공통 시스템 설정 (swap off, kernel module)</li>

<li>컨테이너 런타임 설치 (CRI-O)</li>

<li>Kubernetes 패키지 설치 (kubeadm, kubelet, kubectl)</li>

<li>Control Plane 초기화</li>

<li>Worker Node 자동 Join</li>

<li>Calico CNI 설치</li>

<li>클러스터 상태 검증</li>

<li>Reset 기반 클러스터 재구성</li>

</ul>

<p>
이 자동화 범위는 Kubernetes 클러스터 구축 과정 전체를 포함한다.
</p>

</details>

<hr>

<h2>📚 참고 문서 (세부 자동화 설계)</h2>

<p>
Ansible 자동화 구조의 세부 설계는 아래 문서를 참고한다.
</p>

<ul>

<li><a href="Automation-Inventory">Automation Inventory</a></li>

<li><a href="Automation-Playbook-Structure">Automation Playbook Structure</a></li>

<li><a href="Automation-Control-Worker-Strategy">Automation Control Worker Strategy</a></li>

<li><a href="Automation-Recovery-Strategy">Automation Recovery Strategy</a></li>

<li><a href="Automation-Version-Management">Automation Version Management</a></li>

</ul>