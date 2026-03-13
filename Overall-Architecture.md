다음은 전체 아키텍처 부분해야해 <h1>🌐 전체 아키텍처</h1>
<p>
본 프로젝트는 <strong>PXE 기반 OS 프로비저닝</strong> → <strong>Ansible 구성 자동화</strong> → 
<strong>Kubernetes 클러스터</strong> → <strong>운영 통합(플랫폼)</strong>으로 이어지는 구조로 설계되었다.
</p>
<hr>
<h2>📌 아키텍처 참조 페이지</h2>
<ul>
  <li>
    <strong>1) PXE Architecture</strong><br>
    PXE 기반 OS 자동 설치(DHCP → TFTP → Kickstart) 구조<br>
    <a href="./PXE-Architecture">➡ PXE Architecture 페이지로 이동</a>
  </li>
  <br>
  <li>
    <strong>2) Ansible Architecture</strong><br>
    Inventory → Playbook → Role 기반 Kubernetes 자동화 구조<br>
    <a href="./Ansible-Architecture">➡ Ansible Architecture 페이지로 이동</a>
  </li>
  <br>
  <li>
    <strong>3) Kubernetes Platform Architecture</strong><br>
    클러스터 내부(컴포넌트/리소스/네트워크) 구조<br>
    <a href="./Kubernetes-Platform-Architecture">➡ Kubernetes Platform Architecture 페이지로 이동</a>
  </li>
  <br>
  <li>
    <strong>4) Platform Integration Architecture</strong><br>
    CI/CD, 모니터링, 스토리지, 복구 전략까지 포함한 운영 통합 구조<br>
    <a href="./Platform Integration Architecture">➡ Platform Integration Architecture 페이지로 이동</a>
  </li>
</ul>
<hr>
<h2>✅ 정리 기준</h2>
<p>
<strong>PXE(설치)</strong> → <strong>Ansible(구성)</strong> → <strong>Kubernetes(클러스터)</strong> → <strong>Overall(운영)</strong>
</p> 이게 안에 내용이야

---
[◀ 이전 요구사항 및 제약](Requirements) | 전체 아키텍처 | [다음 ▶ 문제 정의](Problem-Definition)