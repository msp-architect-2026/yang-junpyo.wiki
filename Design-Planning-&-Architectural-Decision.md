<h1>🧠 설계 기획 및 아키텍처 의사결정</h1>

<p>
본 문서는 PXE 기반 OS 자동 설치부터 Kubernetes 클러스터 운영 환경까지
전체 인프라 자동화 플랫폼을 설계하는 과정에서 이루어진
주요 아키텍처 설계 의사결정을 정리한 문서이다.
</p>

<p>
단순 구축 과정이 아니라
<strong>어떤 기준으로 기술을 선택했고 왜 이러한 구조를 설계했는지</strong>
설계 관점에서의 판단 기준을 기록한다.
</p>

<hr>

<details>
<summary><strong>1️⃣ 설계 목표</strong></summary>

<p>
본 프로젝트의 목표는 Kubernetes 클러스터 구축 과정을 자동화하고
운영 환경까지 확장 가능한 인프라 플랫폼을 구축하는 것이다.
</p>

<ul>
<li>OS 설치 과정 자동화</li>
<li>Kubernetes 클러스터 구성 자동화</li>
<li>동일한 인프라 환경 재현성 확보</li>
<li>운영 상태를 관측할 수 있는 모니터링 환경 구축</li>
<li>형상 관리 기반 인프라 운영 체계 구축</li>
</ul>

<p>
이를 통해 수작업 기반 인프라 구축 과정에서 발생하는
환경 불일치 문제와 반복 작업을 최소화하는 것을 목표로 한다.
</p>

</details>

<hr>

<details>
<summary><strong>2️⃣ 아키텍처 설계 원칙</strong></summary>

<ul>
<li><strong>Automation First</strong><br>
가능한 모든 인프라 구성 단계를 자동화 기반으로 설계</li>

<li><strong>Reproducibility</strong><br>
동일한 환경을 반복적으로 재현할 수 있도록 구성</li>

<li><strong>Infrastructure as Code</strong><br>
Ansible 기반 코드형 인프라 관리</li>

<li><strong>Layered Architecture</strong><br>
Provisioning / Automation / Cluster / Monitoring 계층 구조 분리</li>

</ul>

<p>
이러한 설계 원칙을 기반으로 인프라 구축부터 운영 관리까지
일관된 자동화 구조를 유지하도록 설계하였다.
</p>

</details>

<hr>

<details>
<summary><strong>3️⃣ 기술 스택 선택 기준</strong></summary>

<p>
기술 스택은 다음 기준을 기반으로 선정하였다.
</p>

<ul>
<li>Kubernetes 환경과의 호환성</li>
<li>오픈소스 기반 운영 가능성</li>
<li>자동화 구현 가능 여부</li>
<li>운영 환경에서의 안정성</li>
</ul>

<p>
또한 실습 환경에서도 실제 운영 환경과 유사한 구조를 구성할 수 있도록
검증된 기술 스택을 중심으로 선정하였다.
</p>

</details>

<hr>

<details>
<summary><strong>4️⃣ 대안 기술 비교</strong></summary>

<h3>OS 프로비저닝 방식 비교</h3>

<table>
<tr>
<th>기술</th>
<th>특징</th>
</tr>

<tr>
<td>PXE</td>
<td>네트워크 기반 OS 자동 설치</td>
</tr>

<tr>
<td>Vagrant</td>
<td>개발 환경 중심 가상 머신 관리</td>
</tr>

<tr>
<td>Cloud-init</td>
<td>클라우드 환경 초기 설정 자동화</td>
</tr>

</table>

<p>
본 프로젝트는 베어메탈 환경에서도 활용 가능한
PXE 기반 OS 자동 설치 방식을 선택하였다.
</p>

<h3>Configuration Automation 비교</h3>

<table>
<tr>
<th>기술</th>
<th>특징</th>
</tr>

<tr>
<td>Ansible</td>
<td>Agentless SSH 기반 자동화</td>
</tr>

<tr>
<td>Puppet</td>
<td>Agent 기반 구성 관리</td>
</tr>

<tr>
<td>Chef</td>
<td>Ruby 기반 설정 관리</td>
</tr>

</table>

<p>
SSH 기반 Agentless 방식으로 간단하게 자동화를 구현할 수 있는
Ansible을 선택하였다.
</p>

<h3>CNI 네트워크 비교</h3>

<table>
<tr>
<th>기술</th>
<th>특징</th>
</tr>

<tr>
<td>Calico</td>
<td>BGP 기반 네트워크 / Network Policy 지원</td>
</tr>

<tr>
<td>Flannel</td>
<td>단순 Overlay 네트워크</td>
</tr>

<tr>
<td>Cilium</td>
<td>eBPF 기반 고성능 네트워크</td>
</tr>

</table>

<p>
Network Policy 기반 트래픽 제어가 가능하고
운영 환경에서 널리 사용되는 Calico CNI를 선택하였다.
</p>

</details>

<hr>

<details>
<summary><strong>5️⃣ 설계 제약 조건</strong></summary>

<ul>
<li>가상화 환경 기반 인프라 구축</li>
<li>단일 Control Plane 구조</li>
<li>외부 LoadBalancer 미사용</li>
<li>NFS 스토리지 단일 서버 구조</li>
</ul>

<p>
이러한 환경 제약을 고려하여
최소한의 인프라 환경에서도 Kubernetes 자동화 플랫폼을
구성할 수 있도록 설계하였다.
</p>

</details>

<hr>

<details>
<summary><strong>6️⃣ 설계 의사결정 요약</strong></summary>

<ul>
<li>PXE 기반 OS 자동 프로비저닝 구조 채택</li>
<li>Ansible 기반 인프라 구성 자동화</li>
<li>Kubernetes 멀티 노드 클러스터 구성</li>
<li>Calico CNI 기반 네트워크</li>
<li>NFS 기반 스토리지 구성</li>
<li>Prometheus 기반 모니터링 환경 구축</li>
</ul>

<p>
위와 같은 기술 스택과 설계 구조를 통해
재현 가능한 자동화 인프라 플랫폼을 구축하였다.
</p>

</details>