<h1>☸️ Kubernetes Cluster</h1>

<p>
본 페이지는 현재 구축된 Kubernetes 클러스터의 기술 구조를 설명한다.
</p>

<p>
클러스터 내부 컴포넌트, Kubernetes 리소스 구조, 그리고 플랫폼 통합 구조는
각 아키텍처 문서에서 상세히 설명한다.
</p>

<hr>

<h2>Cluster Environment</h2>

<ul>
<li>Kubernetes Version : <b>v1.30.14</b></li>
<li>Container Runtime : <b>CRI-O 1.30.10</b></li>
<li>Pod CIDR : <b>10.244.0.0/16</b></li>
<li>Service CIDR : <b>10.96.0.0/12</b></li>
<li>Cluster Topology : <b>1 Control Plane + 3 Worker Nodes</b></li>
</ul>

<hr>

<h2>Cluster Architecture</h2>

<pre>
Kubernetes Cluster Architecture

      Control Plane
           │
           ▼
        Worker Nodes
           │
           ▼
         Pod Network
           │
           ▼
      Kubernetes Resources
</pre>

<hr>

<details>
<summary><b>Cluster Internal Architecture</b></summary>

<p>
Kubernetes 클러스터 내부 컴포넌트 구조와
Control Plane과 Worker Node 간 상호작용을 설명한다.
</p>

<ul>

<li>kube-apiserver</li>
<li>etcd</li>
<li>kube-scheduler</li>
<li>kube-controller-manager</li>
<li>kubelet</li>
<li>kube-proxy</li>
<li>Calico CNI</li>
<li>CoreDNS</li>

</ul>

<p>
Pod 생성 흐름, Service 트래픽 흐름, Control Plane과 Worker 간
통신 구조가 포함된다.
</p>

<p>
<a href="./Cluster-Internal-Architecture">
➡ Cluster Internal Architecture 페이지 보기
</a>
</p>

</details>

<hr>

<details>
<summary><b>Kubernetes Resource Structure</b></summary>

<p>
Kubernetes 클러스터 내부 리소스(Node, Pod, Service, Deployment)의
상호작용 구조를 설명한다.
</p>

<ul>

<li>Node</li>
<li>Deployment</li>
<li>ReplicaSet</li>
<li>Pod</li>
<li>Service</li>
<li>Endpoint</li>

</ul>

<p>
또한 다음 Kubernetes 기능을 포함한다.
</p>

<ul>

<li>kube-proxy 기반 Service 트래픽 라우팅</li>
<li>Calico 기반 Pod Network</li>
<li>StorageClass / PV / PVC 기반 스토리지 구조</li>
<li>Horizontal Pod Autoscaler 기반 자동 확장</li>

</ul>

<p>
<a href="./Kubernetes-Resource-Structure">
➡ Kubernetes Resource Structure 페이지 보기
</a>
</p>

</details>

<hr>

<details>
<summary><b>Platform Integration Architecture</b></summary>

<p>
Kubernetes 클러스터와 운영 플랫폼 간 통합 구조를 설명한다.
</p>

<ul>

<li>GitLab CI/CD</li>
<li>Container Registry</li>
<li>Prometheus Monitoring</li>
<li>Grafana Dashboard</li>
<li>Alertmanager</li>
<li>NFS Storage Integration</li>

</ul>

<p>
클러스터 배포 자동화, 모니터링, 스토리지 및 운영 복구 전략을 포함한
플랫폼 아키텍처가 설명된다.
</p>

<p>
<a href="./Platform-Integration-Architecture">
➡ Platform Integration Architecture 페이지 보기
</a>
</p>

</details>

<hr>

<h2>Kubernetes Cluster Summary</h2>

<p>
현재 클러스터는 Control Plane과 Worker Node로 구성된
Kubernetes 기반 컨테이너 오케스트레이션 환경이다.
</p>

<p>
클러스터 내부 컴포넌트, 리소스 동작 구조, 플랫폼 통합 아키텍처는
각 문서에서 상세히 설명된다.
</p>