<h1>Network Security Policy</h1>

<h2>Kubernetes 기반 인프라 네트워크 보안 정책 및 통신 구조</h2>

<p>
본 페이지에서는 Kubernetes 기반 인프라 환경에서 적용된
네트워크 보안 정책과 통신 구조를 설명한다.
</p>

<p>
단순 네트워크 연결이 아닌,
관리 네트워크와 클러스터 내부 네트워크를 분리하고
컨테이너 통신 구조를 명확히 정의하여
운영 환경에서 안전하게 사용할 수 있도록 설계하였다.
</p>

<hr>

<h2>Network Architecture Overview</h2>

<p>
본 인프라 환경에서는 네트워크를 다음과 같이 분리하여 구성하였다.
</p>

<ul>
<li><strong>Management Network</strong> : PXE 및 Ansible 관리 구간</li>
<li><strong>Internal Cluster Network</strong> : Kubernetes 노드 간 통신</li>
<li><strong>External Network</strong> : 외부 사용자 접근 및 인터넷 통신</li>
</ul>

<p>
네트워크 영역을 분리하여
관리 트래픽과 클러스터 내부 트래픽이 혼합되지 않도록 설계하였다.
</p>

<hr>

<h2>Network Segmentation Structure</h2>

<pre>
External User
      ↓
External Network
      ↓
Kubernetes Node
      ↓
Pod Network (CNI)
      ↓
Pod to Pod Communication
</pre>

<p>
외부 트래픽은 Kubernetes Service를 통해 클러스터 내부로 전달되며,
Pod 간 통신은 CNI(Container Network Interface)를 통해 처리된다.
</p>

<hr>

<h2>Kubernetes Pod Network</h2>

<p>
Kubernetes 클러스터 내부에서는
Pod 간 통신을 위해 CNI 네트워크를 사용한다.
</p>

<ul>
<li>Pod마다 고유 IP 할당</li>
<li>Pod 간 직접 통신 가능</li>
<li>Node 간 Pod 통신 자동 라우팅</li>
</ul>

<p>
Pod Network는 Kubernetes 클러스터 내부 서비스 통신의
핵심 네트워크 계층이다.
</p>

<hr>

<h2>Service Network Communication</h2>

<p>
Kubernetes Service는 Pod에 대한
안정적인 접근 경로를 제공한다.
</p>

<ul>
<li>ClusterIP 기반 내부 서비스 접근</li>
<li>Pod 변경 시 자동 서비스 연결 유지</li>
<li>Service DNS 기반 접근</li>
</ul>

<pre>
Client
   ↓
Kubernetes Service
   ↓
Pod (Backend Container)
</pre>

<p>
이를 통해 Pod가 재생성되거나 IP가 변경되어도
서비스 접근 구조는 유지된다.
</p>

<hr>

<h2>Internal Cluster Communication</h2>

<p>
Kubernetes 노드 간 통신은
Internal Network를 통해 이루어진다.
</p>

<ul>
<li>Control Plane ↔ Worker Node 통신</li>
<li>API Server ↔ kubelet 통신</li>
<li>Pod 네트워크 라우팅</li>
</ul>

<p>
클러스터 내부 트래픽은 외부 네트워크와 분리되어
안정적인 통신 환경을 유지하도록 구성하였다.
</p>

<hr>

<h2>External Access Control</h2>

<p>
외부 사용자는 Kubernetes 서비스 또는
Ingress를 통해 클러스터에 접근할 수 있다.
</p>

<ul>
<li>NodePort 또는 Ingress 기반 접근</li>
<li>외부 트래픽은 Kubernetes Service를 통해 전달</li>
<li>Pod 직접 접근 차단</li>
</ul>

<pre>
External User
      ↓
Ingress / NodePort
      ↓
Kubernetes Service
      ↓
Application Pod
</pre>

<p>
이를 통해 외부 접근 경로를 제한하고
클러스터 내부 리소스를 보호한다.
</p>

<hr>

<h2>Network Isolation Strategy</h2>

<p>
본 인프라에서는 네트워크 격리를 통해
보안성을 강화하였다.
</p>

<ul>
<li>관리 네트워크 분리</li>
<li>클러스터 내부 통신 분리</li>
<li>외부 접근 경로 제한</li>
</ul>

<p>
관리 트래픽(PXE / Ansible)과
클러스터 트래픽을 분리하여
운영 안정성과 보안성을 확보하였다.
</p>

<hr>

<h2>Network Security Summary</h2>

<p>
본 네트워크 보안 구조는 다음과 같은 계층으로 구성된다.
</p>

<pre>
Management Network
   ↓
Infrastructure Provisioning (PXE / Ansible)
   ↓
Kubernetes Cluster Network
   ↓
Pod Network (CNI)
   ↓
Service Network
   ↓
External Access (Ingress / NodePort)
</pre>

<p>
이를 통해 Kubernetes 기반 인프라에서
관리 네트워크, 클러스터 네트워크, 외부 접근 경로를
명확하게 분리하여 보안성과 운영 안정성을 확보하였다.
</p>