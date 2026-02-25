<h1>💾 9. Storage Architecture</h1>
<h2>NFS 기반 스토리지 자동 구성 및 Kubernetes 연동</h2>

<p>
본 장에서는 Kubernetes 클러스터에서 사용할
외부 스토리지(NFS) 자동 구성 및 연동 아키텍처를 설명한다.
</p>

<p>
단순 수동 NFS 연결이 아닌,
Ansible 기반 완전 자동화 및 Kubernetes 연동까지 포함한
운영형 스토리지 계층을 목표로 설계하였다.
</p>

<hr>

<h2>1️⃣ 전체 스토리지 아키텍처 구조</h2>

<p>
Storage Server (NFS)<br>
→ /nfs 공유 디렉토리 export<br>
→ Kubernetes Worker Node NFS Client 연결<br>
→ StorageClass 생성<br>
→ PV / PVC 생성<br>
→ Pod 볼륨 마운트
</p>

<hr>

<h2>2️⃣ NFS 서버 자동 구축 (Ansible 기반)</h2>

<ul>
  <li>inventory 내 <strong>storageServers</strong> 그룹 정의</li>
  <li>nfs-utils 패키지 자동 설치</li>
  <li>/nfs 공유 디렉토리 자동 생성</li>
  <li>/etc/exports 자동 구성</li>
  <li>nfs-server 서비스 enable 및 start</li>
  <li>exportfs 자동 적용</li>
  <li>필요 시 방화벽 및 SELinux 정책 반영</li>
</ul>

<p>
Ansible 실행만으로 NFS 스토리지 서버가 자동 구성되도록 설계하였다.
</p>

<hr>

<h2>3️⃣ Kubernetes StorageClass 및 볼륨 자동 구성</h2>

<ul>
  <li>Worker 노드 NFS Client 자동 설치</li>
  <li>StorageClass 리소스 자동 생성</li>
  <li>PersistentVolume(PV) 자동 생성</li>
  <li>PersistentVolumeClaim(PVC) 자동 생성</li>
</ul>

<p>
스토리지 리소스 또한 IaC(Infrastructure as Code) 기반으로
자동 생성되도록 구성하였다.
</p>

<hr>

<h2>4️⃣ 볼륨 마운트 검증 전략</h2>

<ul>
  <li>테스트 Pod 자동 배포</li>
  <li>PVC 기반 볼륨 마운트 확인</li>
  <li>파일 생성 및 데이터 쓰기/읽기 테스트</li>
</ul>

<p>
스토리지 연동이 단순 생성에 그치지 않고,
실제 마운트 및 데이터 저장 동작까지 검증하였다.
</p>

<hr>

<h2>5️⃣ 데이터 유지 및 복구 검증</h2>

<ul>
  <li>Pod 재시작 시 데이터 유지 여부 확인</li>
  <li>Pod 삭제 후 재생성 시 데이터 유지 확인</li>
  <li>클러스터 Reset 이후 PV 재연결 검증</li>
</ul>

<p>
데이터 영속성(Persistence)을 확보하여
운영 환경에서 사용 가능한 구조임을 검증하였다.
</p>

<hr>

<h2>6️⃣ 자동화 및 재현성 보장</h2>

<ul>
  <li>Ansible 기반 전체 스토리지 계층 자동 구축</li>
  <li>Idempotent 보장 (재실행 안전)</li>
  <li>Reset 이후 동일 환경 재현 가능</li>
</ul>

<p>
스토리지 계층 또한 PXE → Ansible → Kubernetes 자동화 흐름에 포함되어
완전 자동화된 인프라 생명주기를 구성한다.
</p>

<hr>

<h2>🔄 전체 스토리지 동작 흐름 요약</h2>

<p>
Ansible 실행<br>
→ NFS 서버 자동 구성<br>
→ Worker 노드 NFS Client 준비<br>
→ StorageClass / PV / PVC 자동 생성<br>
→ Pod 볼륨 마운트<br>
→ 데이터 저장 및 유지 검증
</p>

<hr>

<h2>🔐 운영 관점 설계 특징</h2>

<ul>
  <li>스토리지 서버 분리 구성</li>
  <li>Kubernetes 리소스 자동화 연동</li>
  <li>데이터 영속성 검증 완료</li>
  <li>운영 환경 적용 가능 구조</li>
</ul>

<p>
본 스토리지 아키텍처는 단순 실습 구성이 아닌,
운영형 자동화 플랫폼의 스토리지 계층으로 설계되었다.
</p>