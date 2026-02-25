
<img width="800" height="418" alt="image" src="https://github.com/user-attachments/assets/e132b68b-bd55-4a5c-a600-f1628fc584b0" />

<h1>Ansible 기반 구성 자동화 아키텍처</h1>

<h2>1. 설계 개요</h2>
<p>
본 구조는 Role 기반 계층형 아키텍처로 설계되었다.
Ansible Control Node 내부에서 Inventory → Playbooks → Roles 순으로
계층화하여 기능을 모듈 단위로 분리하였다.
</p>

<h2>2. 계층 구조</h2>

<h3>① Inventory Layer</h3>
<ul>
  <li>controlServers / computeServers / storageServers 그룹 분리</li>
  <li>노드 역할 기반 대상 지정</li>
</ul>

<h3>② Playbook Orchestration Layer</h3>
<ul>
  <li>prepare.yml – 공통 초기 환경 구성</li>
  <li>control-plane.yml – Control Plane 초기화</li>
  <li>worker-prepare.yml – Worker 사전 구성</li>
  <li>worker-join.yml – Worker Join 수행</li>
</ul>

<h3>③ Role Execution Layer</h3>
<ul>
  <li>common – 기본 시스템 설정</li>
  <li>container-runtime – Container Runtime 설치 및 정리</li>
  <li>kubernetes-install – kubeadm / kubelet 설치</li>
  <li>control-plane-init – kubeadm init 수행</li>
  <li>worker-join – join 토큰 기반 연결</li>
  <li>cni-calico – 네트워크 CNI 구성</li>
</ul>

<h2>3. 자동화 범위</h2>
<ul>
  <li>Container Runtime 표준화</li>
  <li>Kubernetes 구성 요소 설치</li>
  <li>Cluster 초기화 및 Join 자동화</li>
  <li>CNI 네트워크 적용</li>
  <li>Storage 노드 구성 분리 적용</li>
</ul>

<h2>4. 설계 특징</h2>
<ul>
  <li>기능 단위 Role 분리 구조</li>
  <li>재사용 가능 모듈 기반 설계</li>
  <li>노드 확장 시 Playbook 재실행으로 자동 반영</li>
  <li>PXE 이후 단계 자동화 전담 계층</li>
</ul>