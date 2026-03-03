<img src="https://github.com/user-attachments/assets/763ace7e-cc0b-4ebd-ad3e-dda50faac94d" 
     alt="architecture_v9" 
     style="width:120%; max-width:none;">

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>PXE + Ansible + Kubernetes Infrastructure Automation</h1>
<h2>프로젝트 개요</h2>
<p>VMware ESXi 기반의 베어메탈 환경에서 <strong>OS 프로비저닝부터 Kubernetes 클러스터 구성까지 전 과정을 자동화</strong>한 인프라 프로젝트입니다.<br>
PXE 부팅으로 Rocky Linux 9.3을 무인 설치하고, Ansible로 K8s 환경을 구성하며, GitLab CI/CD 파이프라인으로 애플리케이션을 자동 배포합니다.</p>
<hr>
<h2>기술 스택</h2>

구분 | 기술
-- | --
가상화 | VMware ESXi
OS | Rocky Linux 9.3
컨테이너 런타임 | CRI-O 1.30
오케스트레이션 | Kubernetes v1.30.14
네트워크 플러그인 | Calico CNI
형상 관리 | Ansible (Agentless SSH)
CI/CD | GitLab Self-hosted
모니터링 | Prometheus + Grafana + Alertmanager
스토리지 | NFS 기반 PersistentVolume
프로비저닝 | PXE (DHCP / TFTP / FTP) + Kickstart


<p>각 워커 노드는 <strong>kubelet + CRI-O</strong> 조합으로 컨테이너를 실행하며, kube-proxy(iptables 라우팅)와 CoreDNS(10.96.0.10)가 함께 동작합니다.</p>
<h4>Service Network (10.96.0.0/12)</h4>
<ul>
<li><strong>Calico CNI</strong> + <strong>ClusterIP Services</strong> 조합으로 서비스 디스커버리 및 로드밸런싱 제공</li>
</ul>
<h4>Pod Network (10.244.0.0/16)</h4>
<ul>
<li><strong>Calico CNI</strong> — Pod 간 BGP 라우팅 기반 통신</li>
<li><strong>Pod IP 할당</strong> — 10.244.x.x 대역 자동 할당</li>
</ul>
<h4>Storage (NFS 기반)</h4>
<ul>
<li><strong>StorageClass</strong> — 동적 프로비저닝 지원</li>
<li><strong>PersistentVolume / PVC</strong> — ReadWriteMany 볼륨 바인딩</li>
<li><strong>NFS Server</strong> (192.168.0.155) — 외부 NFS 서버와 마운트 연동</li>
</ul>
<h4>Networking</h4>
<ul>
<li><strong>Calico CNI</strong> — BGP 라우팅 기반 오버레이 네트워크</li>
<li><strong>Pod CIDR 격리</strong> — Calico 기반 Network Policy 적용</li>
</ul>
<h4>Security &amp; Hardening</h4>
<ul>
<li><strong>CIS-O Security Hardening</strong> — kubeadm 보안 설정 적용</li>
<li><strong>Network Policy</strong> — Calico 기반 Pod 간 트래픽 격리</li>
</ul>
<hr>
<h2>CI/CD 플로우</h2>
<pre><code>Developer
  │
  ▼ Git Push
GitLab Server
  │
  ▼ Trigger Pipeline
GitLab Runner (K8s Executor)
  │
  ▼ Docker Build &amp; Push
Container Registry (Private)
  │
  ▼ Deploy via TLS :6443
kube-apiserver → 워커 노드 배포
</code></pre>
<h2>프로비저닝 플로우</h2>
<pre><code>Admin
  │
  ▼ Power On
PXE Server (DHCP/TFTP/FTP)
  │
  ▼ PXE Boot
Kickstart (Rocky 9.3 무인 설치)
  │
  ▼ OS Installed
Ansible Engine (SSH Agentless)
  │
  ▼ Load Config (Inventory &amp; Playbooks)
Kubernetes 클러스터 자동 구성 완료 ✅
</code></pre>
<hr>
<h2>주요 자동화 포인트</h2>
<ol>
<li><strong>OS 프로비저닝 자동화</strong> — PXE + Kickstart로 노드 추가 시 OS 무인 설치</li>
<li><strong>클러스터 구성 자동화</strong> — Ansible Roles 기반 K8s, CRI-O, Calico 일괄 설치</li>
<li><strong>CI/CD 자동화</strong> — GitLab Pipeline → Private Registry → K8s 자동 배포</li>
<li><strong>모니터링 자동 배포</strong> — Helm Chart로 Prometheus 스택 자동 구성</li>
<li><strong>장애 자동 복구</strong> — CNI CrashLoop, DNS 이슈 자동 감지 및 복구</li>
<li><strong>알림 자동화</strong> — Alertmanager → Slack Webhook 연동</li>
</ol></body></html><!--EndFragment-->
</body>
</html>