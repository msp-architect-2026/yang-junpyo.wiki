<img src="https://github.com/user-attachments/assets/763ace7e-cc0b-4ebd-ad3e-dda50faac94d"
     alt="architecture_v9"
     style="width:100%;">

<h1>PXE + Ansible + Kubernetes Infrastructure Automation</h1>

<h2>프로젝트 개요</h2>

<p>
본 프로젝트는 VMware ESXi 기반 환경에서 <strong>OS 프로비저닝부터 Kubernetes 클러스터 구성까지 전 과정을 자동화</strong>한 인프라 플랫폼이다.
</p>

<p>
PXE 네트워크 부팅을 통해 Rocky Linux 9.3을 무인 설치하고,
Ansible 자동화를 통해 Kubernetes 클러스터 환경을 구성하며,
GitLab CI/CD 파이프라인을 통해 애플리케이션을 자동 배포하는 구조로 설계하였다.
</p>

<hr>

<h2>기술 스택</h2>

<table>
<tr>
<th>구분</th>
<th>기술</th>
</tr>

<tr>
<td>가상화</td>
<td>VMware ESXi</td>
</tr>

<tr>
<td>운영체제</td>
<td>Rocky Linux 9.3</td>
</tr>

<tr>
<td>컨테이너 런타임</td>
<td>CRI-O 1.30</td>
</tr>

<tr>
<td>컨테이너 오케스트레이션</td>
<td>Kubernetes v1.30.14</td>
</tr>

<tr>
<td>네트워크 플러그인</td>
<td>Calico CNI</td>
</tr>

<tr>
<td>형상 관리</td>
<td>Ansible (Agentless SSH)</td>
</tr>

<tr>
<td>CI/CD</td>
<td>GitLab Self-hosted</td>
</tr>

<tr>
<td>모니터링</td>
<td>Prometheus + Grafana + Alertmanager</td>
</tr>

<tr>
<td>스토리지</td>
<td>NFS 기반 PersistentVolume</td>
</tr>

<tr>
<td>프로비저닝</td>
<td>PXE (DHCP / TFTP / FTP) + Kickstart</td>
</tr>
</table>

<p>
각 워커 노드는 <strong>kubelet + CRI-O</strong> 조합으로 컨테이너를 실행하며
kube-proxy(iptables 기반 서비스 라우팅)와 CoreDNS(10.96.0.10)가 함께 동작한다.
</p>

<hr>

<details>
<summary><strong>Service Network (10.96.0.0/12)</strong></summary>

<ul>
<li>Calico CNI 기반 클러스터 네트워크 구성</li>
<li>ClusterIP 서비스 기반 내부 서비스 디스커버리</li>
<li>Kubernetes Service 로드밸런싱 제공</li>
</ul>

</details>

<hr>

<details>
<summary><strong>Pod Network (10.244.0.0/16)</strong></summary>

<ul>
<li>Calico CNI 기반 BGP 라우팅 네트워크</li>
<li>Pod 간 직접 통신 지원</li>
<li>Pod IP 자동 할당 (10.244.x.x)</li>
</ul>

</details>

<hr>

<details>
<summary><strong>Storage (NFS 기반 스토리지)</strong></summary>

<ul>
<li>StorageClass 기반 동적 볼륨 프로비저닝</li>
<li>PersistentVolume / PersistentVolumeClaim 자동 바인딩</li>
<li>ReadWriteMany 볼륨 지원</li>
<li>NFS Server (192.168.0.155) 외부 스토리지 연동</li>
</ul>

</details>

<hr>

<details>
<summary><strong>Cluster Networking</strong></summary>

<ul>
<li>Calico CNI 기반 오버레이 네트워크</li>
<li>BGP 기반 Pod 라우팅</li>
<li>Network Policy 기반 Pod 간 트래픽 제어</li>
</ul>

</details>

<hr>

<details>
<summary><strong>Security & Hardening</strong></summary>

<ul>
<li>CIS Kubernetes 보안 설정 적용</li>
<li>Network Policy 기반 Pod 트래픽 제어</li>
<li>kubeadm 기반 보안 구성 적용</li>
</ul>

</details>

<hr>

<h2>CI/CD 플로우</h2>

<pre>
Developer
  │
  ▼ Git Push
GitLab Server
  │
  ▼ Pipeline Trigger
GitLab Runner (Kubernetes Executor)
  │
  ▼ Docker Build & Push
Private Container Registry
  │
  ▼ Kubernetes Deploy
kube-apiserver (TLS :6443)
  │
  ▼ Application Deployment
Worker Nodes
</pre>

<hr>

<h2>프로비저닝 플로우</h2>

<pre>
Admin
  │
  ▼ Power On
PXE Server (DHCP / TFTP / FTP)
  │
  ▼ PXE Boot
Kickstart (Rocky Linux 9.3 자동 설치)
  │
  ▼ OS Provisioning 완료
Ansible Automation Engine
  │
  ▼ Inventory & Playbook 실행
Kubernetes Cluster 자동 구성 완료
</pre>

<hr>

<h2>주요 자동화 기능</h2>

<ol>
<li><strong>OS 프로비저닝 자동화</strong><br>
PXE + Kickstart 기반 노드 자동 OS 설치</li>

<li><strong>Kubernetes 클러스터 자동 구성</strong><br>
Ansible Role 기반 CRI-O, Kubernetes, Calico 자동 설치</li>

<li><strong>CI/CD 자동 배포</strong><br>
GitLab Pipeline → Private Registry → Kubernetes 자동 배포</li>

<li><strong>모니터링 자동 구성</strong><br>
Helm Chart 기반 Prometheus Stack 자동 배포</li>

<li><strong>장애 감지 및 복구</strong><br>
CNI CrashLoop, DNS 문제 탐지 및 복구</li>

<li><strong>알림 시스템</strong><br>
Alertmanager → Slack Webhook 연동</li>
</ol>