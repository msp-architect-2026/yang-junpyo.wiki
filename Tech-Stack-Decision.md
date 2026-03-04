<h1>기술 스택 선정 근거 (Tech Stack Decision)</h1>
<p>
본 프로젝트에서 사용된 핵심 기술 스택의 선정 이유를 대안 비교를 통해 설명한다.
</p>
<hr>

<h2>🖥 가상화 환경 - VMware 선정</h2>
<table border="1" cellpadding="8" cellspacing="0">
<tr>
<th>항목</th>
<th>VMware</th>
<th>VirtualBox</th>
<th>KVM</th>
</tr>
<tr>
<td>멀티 NIC 구성</td>
<td>✅ 유연한 네트워크 구성</td>
<td>⚠️ 제한적</td>
<td>✅ 가능하나 설정 복잡</td>
</tr>
<tr>
<td>PXE 부팅 지원</td>
<td>✅ 안정적 지원</td>
<td>⚠️ 불안정</td>
<td>✅ 지원</td>
</tr>
<tr>
<td>스냅샷 및 복구</td>
<td>✅ 직관적 UI 제공</td>
<td>✅ 지원</td>
<td>⚠️ CLI 기반</td>
</tr>
<tr>
<td>멀티 노드 운영 안정성</td>
<td>✅ 높음</td>
<td>⚠️ 낮음</td>
<td>✅ 높음</td>
</tr>
</table>
<p>
멀티 노드 클러스터 환경에서 PXE 부팅 및 네트워크 분리 구성이 안정적으로 지원되는
VMware를 선정하였다.
</p>
<hr>

<h2>🐧 운영체제 - Rocky Linux 9 선정</h2>
<table border="1" cellpadding="8" cellspacing="0">
<tr>
<th>항목</th>
<th>Rocky Linux 9</th>
<th>Ubuntu 22.04</th>
<th>CentOS 7</th>
</tr>
<tr>
<td>RHEL 계열 호환성</td>
<td>✅ 완전 호환</td>
<td>❌ 계열 상이</td>
<td>✅ 호환 (지원 종료)</td>
</tr>
<tr>
<td>Kickstart 무인 설치</td>
<td>✅ 완벽 지원</td>
<td>⚠️ Preseed 방식 상이</td>
<td>✅ 지원 (구버전)</td>
</tr>
<tr>
<td>Kubernetes / CRI-O 호환성</td>
<td>✅ 높음</td>
<td>✅ 높음</td>
<td>⚠️ 낮음</td>
</tr>
<tr>
<td>장기 지원(LTS)</td>
<td>✅ 2032년까지</td>
<td>✅ 2027년까지</td>
<td>❌ 2024년 지원 종료</td>
</tr>
</table>
<p>
CentOS 지원 종료 이후 엔터프라이즈 표준으로 자리잡은 Rocky Linux 9를 선정하였다.
Kickstart 기반 무인 설치와 Kubernetes 호환성이 본 프로젝트에 최적화된 선택이었다.
</p>
<hr>

<h2>🌐 OS 프로비저닝 - PXE 선정</h2>
<table border="1" cellpadding="8" cellspacing="0">
<tr>
<th>항목</th>
<th>PXE</th>
<th>USB 수동 설치</th>
<th>ISO 마운트</th>
</tr>
<tr>
<td>무인 자동 설치</td>
<td>✅ Kickstart 연동</td>
<td>❌ 수동 입력 필요</td>
<td>⚠️ 부분 자동화 가능</td>
</tr>
<tr>
<td>다수 노드 동시 설치</td>
<td>✅ 가능</td>
<td>❌ 1대씩 수동</td>
<td>❌ 1대씩 수동</td>
</tr>
<tr>
<td>반복 재현성</td>
<td>✅ 동일 결과 보장</td>
<td>❌ 사람마다 다름</td>
<td>⚠️ 제한적</td>
</tr>
<tr>
<td>Ansible 연계 자동화</td>
<td>✅ 설치 후 즉시 연계</td>
<td>❌ 수동 개입 필요</td>
<td>⚠️ 제한적</td>
</tr>
</table>
<p>
노드 재설치 및 클러스터 재구성이 반복되는 환경에서
서버 전원 인가만으로 OS 설치부터 클러스터 구성까지 완전 자동화가 가능한
PXE를 선정하였다.
</p>
<hr>

<h2>⚙️ 자동화 도구 - Ansible 선정</h2>
<table border="1" cellpadding="8" cellspacing="0">
<tr>
<th>항목</th>
<th>Ansible</th>
<th>Shell Script</th>
<th>Terraform</th>
<th>Puppet</th>
<th>Chef</th>
</tr>
<tr>
<td>에이전트 설치 여부</td>
<td>✅ 불필요 (SSH 기반)</td>
<td>✅ 불필요</td>
<td>✅ 불필요</td>
<td>❌ 에이전트 필요</td>
<td>❌ 에이전트 필요</td>
</tr>
<tr>
<td>멱등성 보장</td>
<td>✅ 기본 제공</td>
<td>❌ 직접 구현 필요</td>
<td>✅ 기본 제공</td>
<td>✅ 기본 제공</td>
<td>✅ 기본 제공</td>
</tr>
<tr>
<td>Role 기반 모듈화</td>
<td>✅ 구조적 분리 가능</td>
<td>❌ 어려움</td>
<td>⚠️ 모듈 단위</td>
<td>✅ 가능</td>
<td>✅ 가능</td>
</tr>
<tr>
<td>Kubernetes 구성 자동화</td>
<td>✅ 최적화</td>
<td>⚠️ 가능하나 복잡</td>
<td>⚠️ 인프라 프로비저닝 중심</td>
<td>⚠️ 가능하나 복잡</td>
<td>⚠️ 가능하나 복잡</td>
</tr>
<tr>
<td>노드 확장 자동화</td>
<td>✅ Inventory 추가만으로 가능</td>
<td>❌ 스크립트 수정 필요</td>
<td>⚠️ 제한적</td>
<td>⚠️ 제한적</td>
<td>⚠️ 제한적</td>
</tr>
<tr>
<td>학습 난이도</td>
<td>✅ 낮음 (YAML 기반)</td>
<td>✅ 낮음</td>
<td>⚠️ 중간</td>
<td>❌ 높음 (Ruby DSL)</td>
<td>❌ 높음 (Ruby DSL)</td>
</tr>
</table>
<p>
에이전트 없이 SSH 기반으로 동작하며, Role 기반 모듈화 구조로
Kubernetes 클러스터 자동화 및 노드 확장에 최적화된 Ansible을 선정하였다.
Shell Script 대비 멱등성이 보장되어 반복 실행 시 안정성을 확보할 수 있었다.
</p>
<hr>

<h2>📦 무인 OS 설치 방식 - Kickstart 선정</h2>
<table border="1" cellpadding="8" cellspacing="0">
<tr>
<th>항목</th>
<th>Kickstart</th>
<th>Cloud-init</th>
<th>Preseed</th>
</tr>
<tr>
<td>지원 OS</td>
<td>✅ RHEL 계열 완벽 지원</td>
<td>⚠️ 클라우드 환경 중심</td>
<td>⚠️ Debian 계열 중심</td>
</tr>
<tr>
<td>PXE 연동</td>
<td>✅ 네이티브 지원</td>
<td>❌ PXE 연동 복잡</td>
<td>⚠️ 가능하나 설정 복잡</td>
</tr>
<tr>
<td>무인 설치 지원</td>
<td>✅ 완전 무인 설치</td>
<td>⚠️ 부팅 후 초기화 중심</td>
<td>✅ 가능</td>
</tr>
<tr>
<td>온프레미스 환경 적합성</td>
<td>✅ 높음</td>
<td>❌ 클라우드 최적화</td>
<td>⚠️ 중간</td>
</tr>
</table>
<p>
Rocky Linux 9 기반 온프레미스 환경에서 PXE와 네이티브로 연동되며
완전 무인 설치를 지원하는 Kickstart를 선정하였다.
</p>
<hr>

<h2>🔧 컨테이너 런타임 - CRI-O 선정</h2>
<table border="1" cellpadding="8" cellspacing="0">
<tr>
<th>항목</th>
<th>CRI-O</th>
<th>Docker</th>
<th>containerd</th>
</tr>
<tr>
<td>Kubernetes CRI 표준 준수</td>
<td>✅ CRI 전용 설계</td>
<td>❌ dockershim 제거됨</td>
<td>✅ 준수</td>
</tr>
<tr>
<td>경량화</td>
<td>✅ Kubernetes 전용 최적화</td>
<td>❌ 불필요한 기능 포함</td>
<td>✅ 경량</td>
</tr>
<tr>
<td>Rocky Linux 호환성</td>
<td>✅ 높음</td>
<td>⚠️ 중간</td>
<td>✅ 높음</td>
</tr>
<tr>
<td>운영 복잡도</td>
<td>✅ 낮음</td>
<td>⚠️ 높음</td>
<td>✅ 낮음</td>
</tr>
</table>
<p>
Kubernetes 1.24 이후 dockershim이 제거됨에 따라
CRI 표준을 완벽히 준수하며 Kubernetes 전용으로 설계된 CRI-O를 선정하였다.
</p>
<hr>

<h2>🌐 CNI 플러그인 - Calico 선정</h2>
<table border="1" cellpadding="8" cellspacing="0">
<tr>
<th>항목</th>
<th>Calico</th>
<th>Flannel</th>
<th>Weave</th>
</tr>
<tr>
<td>네트워크 정책(Network Policy)</td>
<td>✅ 완벽 지원</td>
<td>❌ 미지원</td>
<td>⚠️ 제한적</td>
</tr>
<tr>
<td>멀티 노드 환경 안정성</td>
<td>✅ 높음</td>
<td>✅ 높음</td>
<td>⚠️ 중간</td>
</tr>
<tr>
<td>BGP 기반 라우팅</td>
<td>✅ 지원</td>
<td>❌ 미지원</td>
<td>❌ 미지원</td>
</tr>
<tr>
<td>온프레미스 환경 적합성</td>
<td>✅ 높음</td>
<td>⚠️ 중간</td>
<td>⚠️ 중간</td>
</tr>
</table>
<p>
네트워크 정책 지원 및 온프레미스 멀티 노드 환경에서의 안정성이 검증된
Calico를 선정하였다.
</p>
<hr>

<h2>💾 스토리지 - NFS 선정</h2>
<table border="1" cellpadding="8" cellspacing="0">
<tr>
<th>항목</th>
<th>NFS</th>
<th>Ceph</th>
<th>Longhorn</th>
</tr>
<tr>
<td>구성 복잡도</td>
<td>✅ 낮음</td>
<td>❌ 높음</td>
<td>⚠️ 중간</td>
</tr>
<tr>
<td>온프레미스 환경 적합성</td>
<td>✅ 높음</td>
<td>✅ 높음</td>
<td>✅ 높음</td>
</tr>
<tr>
<td>PersistentVolume 연동</td>
<td>✅ 지원</td>
<td>✅ 지원</td>
<td>✅ 지원</td>
</tr>
<tr>
<td>별도 노드 분리 운영</td>
<td>✅ 독립 노드 구성 가능</td>
<td>⚠️ 다수 노드 필요</td>
<td>⚠️ 클러스터 내부 구성</td>
</tr>
</table>
<p>
별도 스토리지 노드를 독립적으로 구성하여 클러스터와 분리 운영이 가능하고
구성 복잡도가 낮은 NFS를 선정하였다.
</p>
<hr>

<h2>📊 모니터링 - Prometheus + Grafana 선정</h2>
<table border="1" cellpadding="8" cellspacing="0">
<tr>
<th>항목</th>
<th>Prometheus + Grafana</th>
<th>ELK Stack</th>
<th>Datadog</th>
</tr>
<tr>
<td>Kubernetes 네이티브 연동</td>
<td>✅ 완벽 지원</td>
<td>⚠️ 추가 설정 필요</td>
<td>✅ 지원</td>
</tr>
<tr>
<td>온프레미스 환경 적합성</td>
<td>✅ 높음</td>
<td>✅ 높음</td>
<td>❌ SaaS 중심</td>
</tr>
<tr>
<td>비용</td>
<td>✅ 무료 오픈소스</td>
<td>✅ 무료 오픈소스</td>
<td>❌ 유료</td>
</tr>
<tr>
<td>메트릭 수집 및 시각화</td>
<td>✅ 최적화</td>
<td>⚠️ 로그 중심</td>
<td>✅ 지원</td>
</tr>
</table>
<p>
Kubernetes 네이티브 메트릭 수집에 최적화되어 있으며
온프레미스 환경에서 무료로 운영 가능한 Prometheus + Grafana 조합을 선정하였다.
</p>
<hr>

<h2>🔧 형상관리 / CI CD - GitLab 선정</h2>
<table border="1" cellpadding="8" cellspacing="0">
<tr>
<th>항목</th>
<th>GitLab</th>
<th>GitHub</th>
<th>Jenkins</th>
</tr>
<tr>
<td>온프레미스 자체 호스팅</td>
<td>✅ 지원</td>
<td>❌ 클라우드 중심</td>
<td>✅ 지원</td>
</tr>
<tr>
<td>CI/CD 내장</td>
<td>✅ 기본 내장</td>
<td>⚠️ GitHub Actions</td>
<td>✅ 전용 CI/CD</td>
</tr>
<tr>
<td>컨테이너 레지스트리 내장</td>
<td>✅ 기본 내장</td>
<td>⚠️ GitHub Packages</td>
<td>❌ 별도 구성 필요</td>
</tr>
<tr>
<td>Kubernetes 연동</td>
<td>✅ GitLab Runner 지원</td>
<td>⚠️ 추가 설정 필요</td>
<td>✅ 플러그인 지원</td>
</tr>
</table>
<p>
온프레미스 환경에서 형상관리, CI/CD, 컨테이너 레지스트리를 단일 플랫폼으로
운영할 수 있는 GitLab을 선정하였다.
</p>
<hr>

<h2>📊 기술 스택 선정 요약</h2>
<table border="1" cellpadding="8" cellspacing="0">
<tr>
<th>기술</th>
<th>선정 이유</th>
</tr>
<tr>
<td>VMware</td>
<td>멀티 NIC 및 PXE 부팅 지원, 멀티 노드 운영 안정성</td>
</tr>
<tr>
<td>Rocky Linux 9</td>
<td>엔터프라이즈 표준, Kickstart 무인 설치, Kubernetes 호환성</td>
</tr>
<tr>
<td>PXE</td>
<td>완전 무인 OS 프로비저닝, 다수 노드 동시 설치, 반복 재현성</td>
</tr>
<tr>
<td>Kickstart</td>
<td>RHEL 계열 완벽 지원, PXE 네이티브 연동, 온프레미스 최적화</td>
</tr>
<tr>
<td>Ansible</td>
<td>에이전트리스, 멱등성 보장, Role 기반 모듈화, 노드 확장 자동화</td>
</tr>
<tr>
<td>CRI-O</td>
<td>Kubernetes CRI 표준 준수, 경량화, Rocky Linux 호환성</td>
</tr>
<tr>
<td>Calico</td>
<td>네트워크 정책 지원, 온프레미스 멀티 노드 안정성</td>
</tr>
<tr>
<td>NFS</td>
<td>독립 스토리지 노드 구성, PersistentVolume 연동, 낮은 복잡도</td>
</tr>
<tr>
<td>Prometheus + Grafana</td>
<td>Kubernetes 네이티브 메트릭, 온프레미스 무료 운영</td>
</tr>
<tr>
<td>GitLab</td>
<td>온프레미스 자체 호스팅, CI/CD 및 컨테이너 레지스트리 통합</td>
</tr>
</table>