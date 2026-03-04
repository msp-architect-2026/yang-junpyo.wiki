<h1>💾 9. Storage Architecture</h1>
<h2>NFS 기반 스토리지 자동 구성 및 Kubernetes 연동</h2>

<p>
본 장에서는 Kubernetes 클러스터에서 사용할 외부 스토리지(NFS) 자동 구성 및 연동 아키텍처를 설명한다.
</p>

<p>
단순 수동 NFS 연결이 아닌, Ansible 기반 완전 자동화 및 Kubernetes 연동까지 포함한
운영형 스토리지 계층을 목표로 설계하였다.
</p>

<hr>

<h2>1️⃣ 전체 스토리지 아키텍처 구조</h2>

<pre>
NFS Storage Server
        │
        ▼
Ansible 기반 자동 구성
        │
        ▼
Kubernetes Worker Node NFS Client 연결
        │
        ▼
StorageClass 생성
        │
        ▼
PersistentVolumeClaim 생성
        │
        ▼
PersistentVolume 동적 생성
        │
        ▼
Pod Volume Mount
</pre>

<p>
외부 NFS 서버를 Kubernetes 클러스터와 연동하여
Pod에서 사용할 수 있는 영속 스토리지(Persistent Storage)를 제공한다.
</p>

<hr>

<h2>2️⃣ NFS 서버 자동 구축 (Ansible 기반)</h2>

<ul>
<li>inventory 내 <strong>storageServers</strong> 그룹 정의</li>
<li><strong>nfs-utils</strong> 패키지 자동 설치</li>
<li><strong>/nfs</strong> 공유 디렉토리 자동 생성</li>
<li><strong>/etc/exports</strong> 자동 구성</li>
<li><strong>nfs-server</strong> 서비스 enable 및 start</li>
<li><strong>exportfs</strong> 자동 적용</li>
<li>필요 시 방화벽 및 SELinux 정책 자동 반영</li>
</ul>

<p>
Ansible Playbook 실행만으로 NFS 스토리지 서버가 자동 구성되도록 설계하였다.
</p>

<hr>

<h2>3️⃣ Kubernetes NFS Client 구성</h2>

<ul>
<li>Worker Node에 <strong>nfs-utils</strong> 패키지 자동 설치</li>
<li>NFS Client 기반 스토리지 마운트 환경 구성</li>
<li>Kubernetes Pod에서 외부 NFS 스토리지 접근 가능</li>
</ul>

<p>
이를 통해 Kubernetes Worker Node가 NFS 서버에 접근할 수 있는 환경을 준비한다.
</p>

<hr>

<h2>4️⃣ Dynamic Provisioning 구조</h2>

<p>
Kubernetes에서는 StorageClass 기반 Dynamic Provisioning을 사용하여
PVC 생성 시 자동으로 PersistentVolume이 생성되도록 구성한다.
</p>

<ul>
<li><strong>nfs-subdir-external-provisioner</strong> 사용</li>
<li>PVC 요청 시 NFS 서버에 하위 디렉토리 자동 생성</li>
<li>PersistentVolume 자동 생성</li>
<li>Pod에서 동적 스토리지 사용 가능</li>
</ul>

<p>
이를 통해 수동 PV 생성 없이 자동 스토리지 할당이 가능하도록 구성하였다.
</p>

<hr>

<h2>5️⃣ Kubernetes Storage 리소스 구성</h2>

<ul>
<li>StorageClass 리소스 생성</li>
<li>PersistentVolumeClaim(PVC) 생성</li>
<li>PVC 요청에 따라 PersistentVolume(PV) 자동 생성</li>
<li>Pod에서 Volume Mount</li>
</ul>

<p>
StorageClass는 Kubernetes 클러스터에서 사용할 스토리지 정책을 정의하며,
PVC 요청 시 동적 프로비저닝을 통해 PV가 자동 생성된다.
</p>

<hr>

<h2>6️⃣ 볼륨 마운트 검증 전략</h2>

<ul>
<li>테스트 Pod 자동 배포</li>
<li>PVC 기반 Volume Mount 확인</li>
<li>파일 생성 테스트</li>
<li>데이터 쓰기 및 읽기 검증</li>
</ul>

<p>
스토리지 연동이 단순 리소스 생성에 그치지 않고,
실제 데이터 저장 및 읽기 동작까지 검증하였다.
</p>

<hr>

<h2>7️⃣ 데이터 영속성(Persistence) 검증</h2>

<ul>
<li>Pod 재시작 시 데이터 유지 확인</li>
<li>Pod 삭제 후 재생성 시 데이터 유지 확인</li>
<li>클러스터 재구성 이후 PVC 재생성 시 스토리지 재연결 확인</li>
</ul>

<p>
이를 통해 Kubernetes 환경에서 데이터 영속성이 유지되는 구조임을 검증하였다.
</p>

<hr>

<h2>8️⃣ 자동화 및 재현성 보장</h2>

<ul>
<li>Ansible 기반 전체 스토리지 계층 자동 구축</li>
<li>Idempotent 보장 (재실행 시 안정성 유지)</li>
<li>클러스터 재구성 이후 동일 환경 재현 가능</li>
</ul>

<p>
스토리지 계층 또한 PXE → Ansible → Kubernetes 자동화 흐름에 포함되어
완전 자동화된 인프라 생명주기를 구성한다.
</p>

<hr>

<h2>🔄 전체 스토리지 동작 흐름 요약</h2>

<pre>
Ansible Playbook 실행
        │
        ▼
NFS 서버 자동 구성
        │
        ▼
Worker Node NFS Client 준비
        │
        ▼
StorageClass 생성
        │
        ▼
PVC 생성
        │
        ▼
PV 동적 생성
        │
        ▼
Pod Volume Mount
        │
        ▼
데이터 저장 및 유지
</pre>

<hr>

<h2>🔐 운영 관점 설계 특징</h2>

<ul>
<li>NFS 스토리지 서버 분리 구성</li>
<li>Kubernetes Dynamic Provisioning 기반 스토리지 관리</li>
<li>Ansible 기반 자동화 구성</li>
<li>데이터 영속성 검증 완료</li>
<li>운영 환경 적용 가능한 스토리지 구조</li>
</ul>

<p>
본 스토리지 아키텍처는 단순 실습 환경이 아니라
운영형 Kubernetes 플랫폼의 스토리지 계층으로 설계되었다.
</p>