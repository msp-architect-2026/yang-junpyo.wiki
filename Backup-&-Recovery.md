<h1>백업 및 복구 전략</h1>

<h2>Kubernetes 기반 인프라 백업 및 장애 복구 전략</h2>

<p>
본 페이지에서는 Kubernetes 기반 인프라 환경에서 적용된
데이터 백업 및 장애 복구 전략을 설명한다.
</p>

<p>
클러스터 운영 환경에서는 시스템 장애, 데이터 손실,
노드 장애 등의 상황에 대비하여 안정적인 복구 전략이 필요하다.
</p>

<p>
본 인프라에서는 Infrastructure as Code 기반 자동화 구조와
데이터 백업 전략을 결합하여
클러스터 전체를 재구성할 수 있는 복구 체계를 설계하였다.
</p>

<hr>

<h2>백업 대상 구성 요소</h2>

<p>
Kubernetes 인프라 환경에서 보호해야 할 주요 구성 요소는 다음과 같다.
</p>

<ul>
<li>Kubernetes Control Plane 데이터</li>
<li>etcd 클러스터 상태 데이터</li>
<li>애플리케이션 데이터(Persistent Volume)</li>
<li>Infrastructure as Code 구성</li>
<li>GitLab 저장소 데이터</li>
</ul>

<p>
각 구성 요소는 서로 다른 방식으로 백업 및 복구가 이루어진다.
</p>

<hr>

<h2>etcd 데이터 백업</h2>

<p>
etcd는 Kubernetes 클러스터의 상태 정보를 저장하는 핵심 데이터베이스이다.
</p>

<p>
클러스터 구성 정보, Pod 상태, Service 정보,
RBAC 정책 등 모든 Kubernetes 리소스가 etcd에 저장된다.
</p>

<ul>
<li>etcd snapshot 기반 백업</li>
<li>주기적 백업 스케줄 구성</li>
<li>백업 파일 외부 저장</li>
</ul>

<pre>
etcdctl snapshot save backup.db
</pre>

<p>
etcd 백업을 통해 Control Plane 장애 발생 시
클러스터 상태를 복구할 수 있다.
</p>

<hr>

<h2>Kubernetes 리소스 백업</h2>

<p>
Kubernetes 리소스 정의 파일은 YAML 형태로 관리된다.
</p>

<p>
Deployment, Service, ConfigMap, Secret 등의 리소스는
GitLab Repository를 통해 관리된다.
</p>

<ul>
<li>Git 기반 버전 관리</li>
<li>IaC(Infrastructure as Code) 구조</li>
<li>GitLab Repository 백업</li>
</ul>

<p>
이를 통해 클러스터 리소스를 코드 기반으로 복구할 수 있다.
</p>

<pre>
kubectl apply -f deployment.yaml
</pre>

<hr>

<h2>스토리지 데이터 백업</h2>

<p>
애플리케이션 데이터는 Persistent Volume(PV)을 통해 저장된다.
</p>

<p>
본 인프라에서는 NFS 기반 스토리지 서버를 사용하여
클러스터 데이터의 영속성을 확보하였다.
</p>

<ul>
<li>NFS 공유 디렉토리 백업</li>
<li>주기적 데이터 복사</li>
<li>외부 스토리지 백업</li>
</ul>

<pre>
/nfs/
 ├── pvc-data
 ├── application-data
 └── backup
</pre>

<p>
스토리지 데이터는 파일 시스템 수준에서 백업되며
데이터 손실 발생 시 복구가 가능하다.
</p>

<hr>

<h2>Infrastructure as Code 기반 복구 전략</h2>

<p>
본 인프라는 Infrastructure as Code 구조를 기반으로 구성되어 있다.
</p>

<ul>
<li>PXE 기반 OS 자동 설치</li>
<li>Ansible 기반 인프라 자동 구성</li>
<li>Kubernetes 클러스터 자동 구축</li>
</ul>

<pre>
PXE 자동 설치
      ↓
Ansible 인프라 구성
      ↓
Kubernetes 클러스터 재구성
</pre>

<p>
이를 통해 인프라 환경을 언제든지 동일한 상태로 재구성할 수 있다.
</p>

<hr>

<h2>클러스터 장애 복구 시나리오</h2>

<p>
클러스터 장애 발생 시 다음과 같은 순서로 복구를 수행한다.
</p>

<pre>
1. 노드 OS 재설치 (PXE)
2. Ansible 기반 노드 구성
3. Kubernetes 클러스터 재구성
4. etcd 데이터 복구
5. Kubernetes 리소스 재배포
6. 애플리케이션 데이터 복구
</pre>

<p>
이 과정을 통해 클러스터 환경을 빠르게 복구할 수 있다.
</p>

<hr>

<h2>운영 안정성 확보 전략</h2>

<ul>
<li>etcd snapshot 기반 클러스터 상태 보호</li>
<li>GitLab 기반 인프라 코드 관리</li>
<li>NFS 기반 데이터 영속성 확보</li>
<li>PXE + Ansible 기반 자동 재구성</li>
</ul>

<p>
이를 통해 시스템 장애 발생 시에도
클러스터를 안정적으로 복구할 수 있도록 설계하였다.
</p>

<hr>

<h2>백업 및 복구 전략 요약</h2>

<pre>
GitLab Repository
        ↓
Infrastructure as Code
        ↓
PXE OS 자동 설치
        ↓
Ansible 인프라 구성
        ↓
Kubernetes 클러스터 복구
        ↓
etcd 데이터 복구
        ↓
애플리케이션 데이터 복구
</pre>

<p>
본 백업 및 복구 전략을 통해
Kubernetes 기반 인프라 환경에서 발생할 수 있는
장애 상황에 안정적으로 대응할 수 있도록 구성하였다.
</p>