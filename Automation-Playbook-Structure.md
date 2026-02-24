<html>
<body>
<!--StartFragment--><h1 data-section-id="12a7j2c" data-start="79" data-end="115">📘 Automation-Playbook-Structure</h1>
<h2 data-section-id="h9wdyg" data-start="116" data-end="151">Ansible Playbook 구조 및 Role 분리 전략</h2>
<hr data-start="153" data-end="156">
<h2 data-section-id="1m7xeds" data-start="158" data-end="170">1️⃣ 설계 목적</h2>
<p data-start="172" data-end="249">본 Playbook 구조는 Kubernetes 멀티 노드 클러스터를<br data-start="209" data-end="212">
재현 가능하고 확장 가능한 자동화 구조로 구성하기 위해 설계되었다.</p>
<p data-start="251" data-end="265">설계 목표는 다음과 같다.</p>
<ul data-start="267" data-end="376">
<li data-section-id="l9m81e" data-start="267" data-end="292">
<p data-start="269" data-end="292">Kubernetes 클러스터 자동 구성</p>
</li>
<li data-section-id="aq3pg3" data-start="293" data-end="319">
<p data-start="295" data-end="319">Control / Worker 역할 분리</p>
</li>
<li data-section-id="1sc2lp1" data-start="320" data-end="334">
<p data-start="322" data-end="334">재실행 안전성 확보</p>
</li>
<li data-section-id="4eh4oo" data-start="335" data-end="350">
<p data-start="337" data-end="350">기능 단위 책임 분리</p>
</li>
<li data-section-id="frla84" data-start="351" data-end="376">
<p data-start="353" data-end="376">Reset 이후 재구성 가능 구조 확보</p>
</li>
</ul>
<hr data-start="378" data-end="381">
<h2 data-section-id="fpgbj6" data-start="383" data-end="395">2️⃣ 설계 철학</h2>
<h3 data-section-id="14x7inb" data-start="397" data-end="436">🔹 Single Responsibility per Role</h3>
<p data-start="437" data-end="459">각 Role은 하나의 책임만을 수행한다.</p>
<h3 data-section-id="yqv2cy" data-start="461" data-end="492">🔹 Orchestration Layer 분리</h3>
<p data-start="493" data-end="539">Playbook은 실행 순서를 정의하고,<br data-start="515" data-end="518">
Role은 실제 구성 작업을 수행한다.</p>
<h3 data-section-id="1dfy9yc" data-start="541" data-end="572">🔹 Control / Worker 논리 분리</h3>
<p data-start="573" data-end="603">Inventory 그룹 기반으로 자동 역할을 매핑한다.</p>
<h3 data-section-id="vlyf1" data-start="605" data-end="631">🔹 재실행 및 Reset 고려 설계</h3>
<p data-start="632" data-end="689">자동화는 idempotent 구조로 설계하며,<br data-start="657" data-end="660">
클러스터는 언제든지 초기화 후 재구성 가능해야 한다.</p>
<hr data-start="691" data-end="694">
<h2 data-section-id="1mzw6z4" data-start="696" data-end="736">3️⃣ 최종 Playbook 계층 구조 (Kubernetes 기준)</h2>
<pre class="overflow-visible! px-0!" data-start="738" data-end="1106"><div class="w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border corner-superellipse/1.1 border-token-border-light bg-token-bg-elevated-secondary rounded-3xl"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="pointer-events-none absolute inset-x-px top-0 bottom-96"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-bg-elevated-secondary"></div></div></div><div class="corner-superellipse/1.1 rounded-3xl bg-token-bg-elevated-secondary"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>ansible-k8s/</span><br><span>├── ansible.cfg</span><br><span>├── inventory/</span><br><span>│   ├── inventory.ini</span><br><span>│   ├── group_vars/</span><br><span>│   └── host_vars/</span><br><span>├── playbooks/</span><br><span>│   ├── site.yml</span><br><span>│   ├── prepare.yml</span><br><span>│   ├── control-plane.yml</span><br><span>│   └── worker.yml</span><br><span>└── roles/</span><br><span>    ├── common</span><br><span>    ├── container-runtime</span><br><span>    ├── kubernetes-install</span><br><span>    ├── control-plane-init</span><br><span>    ├── worker-join</span><br><span>    ├── cni-calico</span><br><span>    └── reset</span></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1108" data-end="1111">
<h2 data-section-id="19da0jh" data-start="1113" data-end="1139">4️⃣ Playbook 오케스트레이션 전략</h2>
<h3 data-section-id="6f3wak" data-start="1141" data-end="1177">🔹 site.yml (Single Entry Point)</h3>
<pre class="overflow-visible! px-0!" data-start="1179" data-end="1284"><div class="w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border corner-superellipse/1.1 border-token-border-light bg-token-bg-elevated-secondary rounded-3xl"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="pointer-events-none absolute inset-x-px top-0 bottom-96"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-bg-elevated-secondary"></div></div></div><div class="corner-superellipse/1.1 rounded-3xl bg-token-bg-elevated-secondary"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>- import_playbook: prepare.yml</span><br><span>- import_playbook: control-plane.yml</span><br><span>- import_playbook: worker.yml</span></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<ul data-start="1286" data-end="1374">
<li data-section-id="1e18mdq" data-start="1286" data-end="1322">
<p data-start="1288" data-end="1322">전체 Kubernetes 자동화를 단일 실행 지점으로 통합</p>
</li>
<li data-section-id="10sbjay" data-start="1323" data-end="1341">
<p data-start="1325" data-end="1341">단계별 실행 및 검증 가능</p>
</li>
<li data-section-id="14lnm32" data-start="1342" data-end="1374">
<p data-start="1344" data-end="1374">Control → Worker 순차 실행 구조 유지</p>
</li>
</ul>
<hr data-start="1376" data-end="1379">
<h2 data-section-id="11akt5i" data-start="1381" data-end="1403">5️⃣ Role 구성 및 책임 정의</h2>
<h3 data-section-id="10qoe5w" data-start="1405" data-end="1427">🔹 Node Base Layer</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Role | 주요 책임
-- | --
common | OS 표준화, sysctl 설정, 커널 모듈 로드, swap 비활성화
container-runtime | CRI-O 설치 및 kubelet 연동 설정
kubernetes-install | kubeadm / kubelet 설치 및 Minor 버전 고정

</div></div>
<hr data-start="2031" data-end="2034">
<h2 data-section-id="g7qaqu" data-start="2036" data-end="2048">6️⃣ 실행 흐름</h2>
<p data-start="2050" data-end="2201">Provision<br data-start="2059" data-end="2062">
→ Node Standardization<br data-start="2084" data-end="2087">
→ Runtime Install<br data-start="2104" data-end="2107">
→ Control Plane Init<br data-start="2127" data-end="2130">
→ Worker Join<br data-start="2143" data-end="2146">
→ CNI Apply<br data-start="2157" data-end="2160">
→ Cluster Validation<br data-start="2180" data-end="2183">
→ Reset 가능 상태 유지</p><!--EndFragment-->
</body>
</html>