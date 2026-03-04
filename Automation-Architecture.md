<h1>⚙️ Ansible 기반 인프라 자동화</h1>

<p>
본 프로젝트에서는 Kubernetes 클러스터 구축 과정에서 발생하는
반복적인 서버 설정 작업을 자동화하기 위해
Ansible 기반 Infrastructure as Code 구조를 설계하였다.
</p>

<p>
PXE를 통해 OS가 자동 설치된 이후,
Ansible을 통해 Kubernetes 노드 구성, 네트워크 설정,
패키지 설치 및 클러스터 구성 작업이 자동으로 수행된다.
</p>

<hr>

<details>
<summary><strong>1️⃣ Ansible 자동화 아키텍처</strong></summary>

<p>
Ansible Control Node는 SSH 기반 Agentless 방식으로
모든 Kubernetes 노드(Control / Worker / Storage)를 관리한다.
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
<li>Agent 설치 불필요</li>
<li>SSH 기반 원격 실행</li>
<li>Playbook 기반 자동 구성</li>
</ul>

</details>

<hr>

<details>
<summary><strong>2️⃣ Inventory 구조</strong></summary>

<p>
Inventory 파일은 Kubernetes 클러스터 노드를
역할별 그룹으로 분리하여 관리한다.
</p>

<pre>
[k8s_control]

k8s-control-1 ansible_host=192.168.0.120 ansible_user=root

[k8s_workers]

k8s-worker-1 ansible_host=192.168.0.118 ansible_user=yangpyo
k8s-worker-2 ansible_host=192.168.0.181 ansible_user=yangpyo
k8s-worker-3 ansible_host=192.168.0.166 ansible_user=yangpyo
</pre>

<p>
이 구조를 통해 Control Plane과 Worker 노드를
명확하게 분리하여 자동화 작업을 수행한다.
</p>

</details>

<hr>

<details>
<summary><strong>3️⃣ Playbook 구조</strong></summary>

<p>
Playbook은 역할 기반(Role-based) 구조로 구성하였다.
</p>

<pre>
ansible-k8s
 ├ inventory
 ├ playbooks
 │   ├ kubeadm-init.yml
 │   ├ worker-join.yml
 │   └ kubeadm-reset.yml
 │
 └ roles
     ├ common
     ├ container-runtime
     ├ kubernetes
     └ network
</pre>

<p>
Role 기반 구조를 통해
인프라 구성 작업을 모듈화하였다.
</p>

<ul>
<li>common : 기본 시스템 설정</li>
<li>container-runtime : CRI-O 설치</li>
<li>kubernetes : kubeadm / kubelet 구성</li>
<li>network : CNI 구성</li>
</ul>

</details>

<hr>

<details>
<summary><strong>4️⃣ Worker 노드 자동 Join 전략</strong></summary>

<p>
Control Plane 초기화 이후
Worker 노드는 kubeadm join 명령을 통해
자동으로 클러스터에 참여한다.
</p>

<pre>
kubeadm token create --print-join-command
</pre>

<p>
Ansible Playbook은 Join 토큰을 동적으로 생성하여
Worker 노드에 자동 적용한다.
</p>

<ul>
<li>Join 여부 자동 확인</li>
<li>이미 Join된 노드는 Skip 처리</li>
<li>Join 실패 시 재시도</li>
</ul>

</details>

<hr>

<details>
<summary><strong>5️⃣ 네트워크 상태 검증 (Health Check)</strong></summary>

<p>
클러스터 구축 이후 네트워크 상태를 검증하기 위해
자동 Health Check 절차를 수행한다.
</p>

<ul>
<li>Node Ready 상태 확인</li>
<li>CoreDNS 정상 동작 확인</li>
<li>Pod 네트워크 연결 테스트</li>
</ul>

<pre>
kubectl get nodes
kubectl get pods -A
</pre>

<p>
이를 통해 클러스터 초기 구성 상태를 검증한다.
</p>

</details>

<hr>

<details>
<summary><strong>6️⃣ 네트워크 안정화 전략</strong></summary>

<p>
CNI 설치 과정에서 발생할 수 있는 네트워크 문제를
자동화 과정에서 대응하도록 설계하였다.
</p>

<ul>
<li>Pod CIDR 충돌 방지</li>
<li>Calico CNI 자동 배포</li>
<li>DNS Pod 정상 상태 검증</li>
</ul>

<p>
이 과정을 통해 클러스터 네트워크 초기화를 안정적으로 수행한다.
</p>

</details>

<hr>

<details>
<summary><strong>7️⃣ 클러스터 복구 전략</strong></summary>

<p>
클러스터 장애 발생 시 빠르게 복구할 수 있도록
Ansible 기반 재구성 전략을 설계하였다.
</p>

<ul>
<li>kubeadm reset 기반 노드 초기화</li>
<li>Worker 재 Join 자동화</li>
<li>CNI 재설치 지원</li>
</ul>

<pre>
kubeadm reset
</pre>

<p>
PXE 기반 OS 재설치와 Ansible 자동화를 통해
노드 복구가 가능하도록 설계하였다.
</p>

</details>

<hr>

<details>
<summary><strong>8️⃣ 버전 관리 전략</strong></summary>

<p>
인프라 구성 코드 및 Playbook은
GitLab을 통해 형상 관리한다.
</p>

<ul>
<li>Ansible Playbook 버전 관리</li>
<li>클러스터 구성 변경 이력 관리</li>
<li>브랜치 기반 인프라 변경 관리</li>
</ul>

<p>
이를 통해 Infrastructure as Code 기반
인프라 운영 환경을 유지한다.
</p>

</details>