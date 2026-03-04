<h1>🖥️ 시스템 전체 흐름 (System Flow)</h1>

<p>
본 프로젝트의 시스템 흐름은 단순 Kubernetes 설치 절차가 아니라
<strong>프로비저닝 → 자동화 → 클러스터 구성 → 네트워크 → 스토리지 → 모니터링 → 형상 관리 → 복구</strong>
까지 이어지는 인프라 생명주기 관점에서 설계하였다.
</p>

<p>
단순 구축 완료를 목표로 하는 것이 아니라,
<strong>재현 가능한 자동화 기반 인프라 환경과 운영 확장 및 복구 전략</strong>을 포함한
운영 지향 인프라 구조로 구성하였다.
</p>

<hr>

<h2>1️⃣ 전체 인프라 생명주기 흐름</h2>

<pre>
PXE Boot
→ Kickstart 기반 OS 자동 설치
→ Ansible 공통 시스템 설정
→ Kubernetes Control Plane 구성
→ Worker 노드 자동 Join
→ CNI 적용 (Calico)
→ NFS 스토리지 연동
→ Prometheus / Grafana 모니터링 구성
→ Git 기반 형상 관리
→ 재현성 검증 및 복구 전략 적용
</pre>

<p>
위 흐름을 통해 서버 설치부터 클러스터 운영 환경까지
자동화 기반 인프라 생명주기를 구성하였다.
</p>

<hr>

<details>
<summary><strong>2️⃣ 프로비저닝 계층 (PXE 기반 자동 설치)</strong></summary>

<h4>🎯 설계 목적</h4>
<ul>
<li>수동 OS 설치 과정 제거</li>
<li>동일한 서버 환경 재현</li>
<li>설치 과정 표준화</li>
</ul>

<h4>📦 구성 요소</h4>
<ul>
<li>DHCP 서버</li>
<li>TFTP 서버</li>
<li>Kickstart 자동 설치 파일</li>
<li>Rocky Linux 설치 이미지</li>
</ul>

<h4>🔁 동작 흐름</h4>
<ul>
<li>서버 PXE 부팅</li>
<li>DHCP 서버에서 부팅 정보 전달</li>
<li>TFTP 서버에서 커널 및 initrd 로드</li>
<li>Kickstart 기반 자동 설치 수행</li>
<li>네트워크 및 기본 패키지 자동 구성</li>
</ul>

<p><strong>결과 :</strong> 표준화된 Kubernetes 노드 환경 자동 생성 기반 확보</p>

</details>

<hr>

<details>
<summary><strong>3️⃣ 시스템 구성 자동화 계층 (Ansible)</strong></summary>

<h4>📌 공통 시스템 설정 자동화</h4>

<ul>
<li>Swap 비활성화</li>
<li>br_netfilter 모듈 활성화</li>
<li>sysctl 네트워크 설정 적용</li>
<li>SELinux 및 방화벽 정책 조정</li>
<li>CRI-O 컨테이너 런타임 설치 및 활성화</li>
<li>kubelet 설치 및 서비스 활성화</li>
</ul>

<p>
<strong>목표 :</strong> Kubernetes 실행을 위한 노드 환경을 코드 기반으로 자동 구성
</p>

</details>

<hr>

<details>
<summary><strong>4️⃣ 클러스터 구성 계층 (Cluster Formation)</strong></summary>

<h4>🔷 Control Plane 구성</h4>

<ul>
<li>Kubernetes 저장소 자동 등록</li>
<li>kubeadm init 자동 실행</li>
<li>admin.conf 자동 배포</li>
<li>Pod CIDR 설정</li>
</ul>

<h4>📌 설계 고려사항</h4>

<ul>
<li>Kubernetes Minor 버전 통일</li>
<li>물리 네트워크와 Pod CIDR 충돌 방지</li>
</ul>

<h4>🔷 Worker 노드 자동 Join</h4>

<ul>
<li>kubeadm token 동적 생성</li>
<li>노드 Join 여부 조건 검사</li>
<li>필요 시 reset 전략 적용</li>
<li>노드 Ready 상태까지 대기</li>
</ul>

<p><strong>검증 결과 :</strong> 모든 노드 Ready 상태 확인</p>

</details>

<hr>

<details>
<summary><strong>5️⃣ 클러스터 네트워크 계층</strong></summary>

<h4>📌 Pod 네트워크 설계</h4>

<ul>
<li>Pod CIDR : 10.244.0.0/16</li>
<li>물리 네트워크(192.168.x.x)와 충돌 방지</li>
</ul>

<h4>📌 Calico CNI 적용</h4>

<ul>
<li>calico-node DaemonSet 배포</li>
<li>Pod 간 네트워크 통신 검증</li>
<li>CoreDNS 정상 동작 확인</li>
</ul>

<h4>🔎 실제 장애 경험</h4>

<ul>
<li>Container Runtime 불일치로 인한 CNI 초기화 실패</li>
<li>Kubernetes 버전 차이로 Node NotReady 발생</li>
<li>환경 재설정 후 정상화</li>
</ul>

<p>네트워크 계층 문제에 대한 복구 전략을 검증하였다.</p>

</details>

<hr>

<details>
<summary><strong>6️⃣ 스토리지 연동 계층</strong></summary>

<h4>📌 NFS 스토리지 서버 구성</h4>

<ul>
<li>nfs-utils 설치</li>
<li>/nfs 공유 디렉토리 export 설정</li>
<li>exportfs 적용</li>
</ul>

<h4>📌 Kubernetes 스토리지 연동</h4>

<ul>
<li>StorageClass 생성</li>
<li>PersistentVolume 생성</li>
<li>PersistentVolumeClaim 생성</li>
<li>Pod 볼륨 마운트 테스트</li>
</ul>

<p><strong>결과 :</strong> 영속 스토리지 정상 동작 검증 완료</p>

</details>

<hr>

<details>
<summary><strong>7️⃣ 모니터링 및 관측 계층</strong></summary>

<ul>
<li>Prometheus 모니터링 시스템 배포</li>
<li>Node Exporter 적용</li>
<li>Grafana 대시보드 구성</li>
<li>노드 리소스 및 Pod 상태 시각화</li>
</ul>

<p>
<strong>목표 :</strong> 운영 관점에서 클러스터 상태를 관측할 수 있는 환경 구축
</p>

<p>※ Alert 자동화 및 고급 운영 정책은 확장 단계에서 적용 예정</p>

</details>

<hr>

<details>
<summary><strong>8️⃣ 형상 관리 계층 (Git)</strong></summary>

<ul>
<li>인프라 코드 저장소 관리</li>
<li>브랜치 전략 수립</li>
<li>마일스톤 및 이슈 관리</li>
<li>변경 이력 추적</li>
</ul>

<p>
<strong>목표 :</strong> 코드 기반 인프라 형상 관리 체계 구축
</p>

</details>

<hr>

<details>
<summary><strong>9️⃣ 복구 및 재현 전략</strong></summary>

<ul>
<li>kubeadm reset 기반 노드 재조인 전략</li>
<li>TLS 인증 오류 대응 경험</li>
<li>CNI 재설치 전략 검증</li>
<li>Ansible 플레이북 재실행 검증</li>
</ul>

<p>
<strong>핵심 의미 :</strong> 재구성 및 재배포가 가능한 자동화 인프라 환경 확보
</p>

</details>

<hr>

<details>
<summary><strong>🔟 시스템 설계 의의</strong></summary>

<ul>
<li>자동화 기반 인프라 구성</li>
<li>형상 관리 기반 운영 체계 수립</li>
<li>네트워크 및 스토리지 통합 설계</li>
<li>모니터링 기반 운영 관측 구조 확보</li>
<li>실제 장애 대응 경험 반영</li>
</ul>

<p>

설계 → 자동화 → 검증 → 장애 대응 → 운영 확장

</p>

<p>
위와 같은 인프라 생명주기 흐름을 기반으로
재현 가능한 자동화 인프라 플랫폼을 구현하였다.
</p>

</details>