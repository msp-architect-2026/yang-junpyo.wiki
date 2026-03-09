<p align="center">
<img width="1200" alt="Architecture" src="https://github.com/user-attachments/assets/50c09f7f-9906-4579-994e-3d2e26f37262" />
</p>

<h1>🏗️ Platform Integration Architecture</h1>

<p>
본 페이지는 <strong>PXE 자동 부팅부터 Kubernetes 클러스터 운영까지</strong> — 인프라 프로비저닝, CI/CD, GitOps, 모니터링, 스토리지, 자동 복구를 포함한 온프레미스 플랫폼 통합 아키텍처를 설명한다.
</p>
<p>
단순한 클러스터 구성도가 아닌, <strong>전원 ON부터 애플리케이션 배포·관측·복구까지 전 과정이 자동화된 운영 플랫폼 구조</strong>를 표현한다.
</p>

<hr>

<h2>1️⃣ 인프라 구성 개요</h2>

<table>
<thead>
<tr><th>구분</th><th>호스트명</th><th>IP</th><th>역할</th></tr>
</thead>
<tbody>
<tr><td>⚙️ PXE + Ansible</td><td>pxe-ansible</td><td>192.168.0.101</td><td>OS 자동 설치, 플랫폼 전체 프로비저닝</td></tr>
<tr><td>☸️ Control Plane</td><td>k8s-control-1</td><td>192.168.0.120</td><td>Kubernetes 클러스터 마스터 (Dual NIC)</td></tr>
<tr><td>💻 Worker Node 1</td><td>k8s-worker-1</td><td>192.168.0.118</td><td>워크로드 실행 노드</td></tr>
<tr><td>💻 Worker Node 2</td><td>k8s-worker-2</td><td>192.168.0.181</td><td>워크로드 실행 노드</td></tr>
<tr><td>💻 Worker Node 3</td><td>k8s-worker-3</td><td>192.168.0.166</td><td>워크로드 실행 노드</td></tr>
<tr><td>💻 Worker Node 4</td><td>k8s-worker-4</td><td>192.168.0.156</td><td>워크로드 실행 노드</td></tr>
<tr><td>🦊 GitLab VM</td><td>gitlab-server</td><td>192.168.0.112</td><td>GitLab CE HTTPS, Container Registry, CI/CD</td></tr>
<tr><td>💾 NFS Storage</td><td>k8s-storage-1</td><td>192.168.0.155</td><td>NFS 서버, PersistentVolume 제공 (K8s 외부 VM)</td></tr>
</tbody>
</table>

<hr>

<h2>2️⃣ 플랫폼 구성 요소</h2>

<ul>
<li><strong>PXE + Ansible</strong><br>
DHCP/TFTP/Kickstart 기반 OS 무인 설치 → Ansible 플레이북(01~16)으로 전체 플랫폼 자동 프로비저닝. SSH Agentless 방식으로 K8s 클러스터·GitLab·NFS 전 노드 구성.
</li>
<li><strong>Kubernetes Cluster</strong><br>
kubeadm 기반 Control Plane 1대 + Worker 4대. CRI-O v1.30 + Calico CNI(BGP/IP-in-IP). Pod CIDR 10.244.0.0/16, Service CIDR 10.96.0.0/12.
</li>
<li><strong>GitLab CE (HTTPS)</strong><br>
Docker Compose 기반 GitLab CE. Self-signed CA 인증서로 HTTPS 구성. Container Registry(:5050) 포함. CI/CD 파이프라인 → Runner(K8s Executor)로 빌드·배포.
</li>
<li><strong>ArgoCD (GitOps)</strong><br>
namespace: argocd. GitLab 레포(infra-test/values.yaml) 변경 감지 → Helm 자동 Sync. Healthy + Synced 상태 유지.
</li>
<li><strong>Monitoring Stack</strong><br>
kube-prometheus-stack Helm 배포. Prometheus + Grafana + Alertmanager. Node Exporter(DaemonSet) + kube-state-metrics. Slack #qwe 채널 알림 연동.
</li>
<li><strong>NFS Dynamic Storage</strong><br>
K8s 클러스터 외부 독립 VM. nfs-subdir-external-provisioner Helm 배포. StorageClass(nfs-client) 기반 PVC 자동 프로비저닝 → ReadWriteMany.
</li>
<li><strong>Auto Stability &amp; Recovery</strong><br>
CNI CrashLoop·Service CIDR 장애·Worker 노드 이탈 등 실제 장애 시나리오를 Ansible 플레이북으로 자동 복구. VMware 스냅샷 기반 복구 전략 병행.
</li>
</ul>

<hr>

<h2>3️⃣ 플랫폼 통합 흐름</h2>

<pre>
┌─────────────────────────────────────────────────────────────────────┐
│                         PROVISIONING FLOW                           │
│                                                                     │
│  Power ON                                                           │
│     │  DHCP Broadcast                                               │
│     ▼                                                               │
│  PXE Server (192.168.0.101)                                         │
│     │  TFTP → pxelinux.cfg / Kickstart                             │
│     ▼                                                               │
│  Rocky Linux 9.3  Auto Install                                      │
│     │  OS Installed                                                 │
│     ▼                                                               │
│  Ansible Engine  (install-platform.yml)                             │
│     │  SSH Agentless → 6 nodes                                      │
│     ▼                                                               │
│  K8s Cluster + GitLab CE + NFS Storage  ✅ Platform Ready           │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                          CI/CD + GitOps FLOW                        │
│                                                                     │
│  Developer  (Git Push)                                              │
│     │                                                               │
│     ▼                                                               │
│  GitLab CE  (192.168.0.112 HTTPS)                                   │
│     │  gitlab-ci.yml trigger                                        │
│     ▼                                                               │
│  GitLab Runner  (K8s Executor, namespace: gitlab-runner)            │
│     │  Docker Build (kaniko)                                        │
│     ▼                                                               │
│  Container Registry  (:5050 HTTPS)                                  │
│     │  image push                                                   │
│     ▼                                                               │
│  GitLab Repo  (infra-test / values.yaml 업데이트)                    │
│     │  ArgoCD watches                                               │
│     ▼                                                               │
│  ArgoCD  (namespace: argocd)                                        │
│     │  Helm upgrade → Deployment rollout                            │
│     ▼                                                               │
│  Application Pods  (namespace: gitlab-runner)  ✅ NodePort :30080   │
└─────────────────────────────────────────────────────────────────────┘
</pre>

<hr>

<h2>4️⃣ Kubernetes 내부 구조</h2>

<h3>Control Plane  (k8s-control-1 · 192.168.0.120)</h3>
<ul>
<li><code>etcd</code> — 클러스터 상태 저장소 (v3 KV)</li>
<li><code>kube-apiserver</code> — REST API 엔드포인트 (:6443)</li>
<li><code>controller-manager</code> — 클러스터 상태 감시 및 조정</li>
<li><code>kube-scheduler</code> — Pod 배치 결정</li>
<li><code>kube-proxy</code> — iptables 기반 Service 라우팅</li>
<li><code>CoreDNS</code> — 클러스터 내부 DNS (10.96.0.10)</li>
</ul>

<h3>Worker Nodes  (× 4)</h3>
<ul>
<li><code>kubelet</code> — 노드 에이전트, Pod 라이프사이클 관리</li>
<li><code>CRI-O v1.30</code> — 컨테이너 런타임</li>
<li><code>kube-proxy</code> — 서비스 트래픽 분산</li>
<li><code>calico-node</code> — CNI DaemonSet, BGP + IP-in-IP 터널링</li>
</ul>

<h3>Namespaces</h3>
<table>
<thead>
<tr><th>Namespace</th><th>주요 워크로드</th><th>접근 정보</th></tr>
</thead>
<tbody>
<tr><td><code>argocd</code></td><td>ArgoCD Server</td><td>NodePort :30499</td></tr>
<tr><td><code>gitlab-runner</code></td><td>GitLab Runner, sample-app</td><td>NodePort :30080</td></tr>
<tr><td><code>ingress-nginx</code></td><td>Nginx Ingress Controller</td><td>NodePort :80 / :443</td></tr>
<tr><td><code>monitoring</code></td><td>Prometheus, Grafana, Alertmanager, node-exporter, kube-state-metrics</td><td>:30860 / :30300 / :31257</td></tr>
<tr><td><code>kube-system</code></td><td>CoreDNS, calico-kube-controllers, kube-proxy</td><td>—</td></tr>
</tbody>
</table>

<hr>

<h2>5️⃣ Monitoring &amp; Observability</h2>

<ul>
<li><strong>Prometheus</strong> — 클러스터 전체 메트릭 수집 (scrape interval: 30s)<br>
scrape targets: kube-state-metrics / node-exporter (DaemonSet) / GitLab VM :9100 / pxe-ansible :9100</li>
<li><strong>Grafana</strong> — Node Exporter Full · Kubernetes Cluster Overview 대시보드 (NodePort :30300)</li>
<li><strong>Alertmanager</strong> — Slack #qwe 웹훅 연동, 알림 규칙:
  <ul>
  <li><code>NodeHighCPUUsage</code> — CPU &gt; 80%, 1분 지속 → warning</li>
  <li><code>NodeHighMemoryUsage</code> — Memory &gt; 85%, 1분 지속 → warning</li>
  <li><code>PodCrashLooping</code> — 재시작 임계치 초과, 1분 지속 → critical</li>
  </ul>
</li>
<li>group_wait: 1m · group_interval: 1m · repeat_interval: 1m · resolve_timeout: 1m</li>
</ul>

<hr>

<h2>6️⃣ Storage Integration</h2>

<p>
NFS Storage VM(k8s-storage-1 · 192.168.0.155)은 K8s 클러스터 <strong>외부 독립 VM</strong>으로 운영된다.<br>
<code>nfs-subdir-external-provisioner</code> Helm 배포를 통해 StorageClass 기반 동적 프로비저닝을 제공한다.
</p>

<pre>
PVC 생성 (storageClass: nfs-client)
   │
   ▼
nfs-subdir-provisioner 감지
   │  /nfs/{namespace}/{pvc-name} 디렉터리 자동 생성
   ▼
PersistentVolume 자동 생성 → PVC Bound
   │
   ▼
Pod Mount: 192.168.0.155:/nfs/{namespace}/{pvc}
   │  ReadWriteMany (Worker Node 1~4 공유)
   ▼
Dynamic Provisioning 완료 ✅
</pre>

<ul>
<li>Protocol: NFS v4</li>
<li>exports: <code>/nfs 192.168.0.0/24(rw,sync,no_subtree_check,no_root_squash)</code></li>
<li>Playbooks: 05 NFS server / 06 NFS client on workers / 07 nfs-subdir Helm deploy</li>
</ul>

<hr>

<h2>7️⃣ Auto Stability &amp; Recovery</h2>

<p>실제 구축 중 발생한 장애를 기반으로 Ansible 플레이북을 통한 자동 복구 전략을 구현하였다.</p>

<table>
<thead>
<tr><th>장애 유형</th><th>현상</th><th>자동 복구 방법</th></tr>
</thead>
<tbody>
<tr>
<td>🐦 CNI CrashLoop</td>
<td>calico-node Pod CrashLoopBackOff → 클러스터 네트워크 단절</td>
<td><code>09_healthcheck.yml</code> — 비정상 Pod 감지 → 삭제 → DaemonSet rollout 대기 → 자동 복구</td>
</tr>
<tr>
<td>📡 Service CIDR 장애</td>
<td>10.96.0.1:443/readyz 접근 불가 → Pod 간 서비스 통신 단절</td>
<td><code>04_worker_join.yml</code> health task — kube-proxy 자동 재시작 → 재검증</td>
</tr>
<tr>
<td>💻 Worker 노드 이탈</td>
<td>노드 장애 시뮬레이션 (drain → delete)</td>
<td><code>99_reset_recovery.yml</code> — NFS umount → kubeadm reset → 신규 토큰 발급 → 재조인 → Ready</td>
</tr>
<tr>
<td>💾 NFS Mount Busy</td>
<td><code>kubeadm reset</code> 시 <code>/var/lib/kubelet/pods/.../nfs-*: device or resource busy</code></td>
<td><code>99_reset_recovery.yml</code> — <code>umount -f</code> 선처리 후 reset 실행</td>
</tr>
<tr>
<td>🔀 Multi-NIC IP 오감지</td>
<td>Dual NIC 환경에서 Ansible이 잘못된 IP 사용</td>
<td><code>group_vars/all.yml</code> — <code>ansible_host</code> 명시적 지정</td>
</tr>
<tr>
<td>🔒 GitLab TLS 오류</td>
<td>Worker 노드에서 Registry image pull 시 TLS 검증 실패</td>
<td><code>14~15 playbook</code> — Self-signed CA 생성 → 전체 Worker 배포 → update-ca-trust</td>
</tr>
</tbody>
</table>

<hr>

<h2>8️⃣ OS / Security Hardening</h2>

<p>모든 노드에 <code>01_prepare.yml</code> 플레이북으로 일관된 보안 설정을 적용한다.</p>

<ul>
<li>SELinux: <code>Permissive</code> (setenforce 0 + selinux.conf 영구 적용)</li>
<li>Swap: <code>disabled</code> (swapoff -a + /etc/fstab 제거)</li>
<li>Firewalld: <code>disabled</code> (systemctl disable --now)</li>
<li>SSH: <code>PublicKey only</code> (PasswordAuthentication disabled)</li>
<li>Kernel modules: <code>overlay</code>, <code>br_netfilter</code> (영구 로드)</li>
<li>sysctl: <code>net.ipv4.ip_forward=1</code>, <code>net.bridge.bridge-nf-call-iptables=1</code></li>
<li>/etc/hosts: 전체 6노드 동기화</li>
<li>Network Policy: Calico 기반 적용</li>
</ul>

<hr>

<h2>9️⃣ 아키텍처 설계 의의</h2>

<p>
본 아키텍처는 <strong>전원 ON 단계부터 운영 자동화까지 전 과정을 코드로 정의</strong>한 온프레미스 플랫폼이다.
</p>

<ul>
<li>PXE → Kickstart → Ansible이라는 완전 자동화된 프로비저닝 체계로 <strong>반복 재현 가능한 인프라</strong> 구현</li>
<li>GitLab CI/CD + ArgoCD GitOps로 <strong>코드 커밋 → 운영 배포까지 무인 파이프라인</strong> 구성</li>
<li>실제 장애 시나리오(CNI CrashLoop, Service-CIDR, Worker 이탈)를 Ansible로 자동 복구하여 <strong>운영 자동화 관점까지 구현</strong></li>
<li>단순 구축을 넘어 <strong>장애 대응·복구·관측이 통합된 운영 플랫폼 구조</strong>를 표현</li>
</ul>