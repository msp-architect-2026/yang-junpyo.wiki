<html>
<body>
<!--StartFragment--><h1 data-section-id="12a7j2c" data-start="174" data-end="210">📘 Automation-Playbook-Structure</h1>
<h2 data-section-id="1oazoo8" data-start="211" data-end="248">Ansible Playbook 구조 및 Role 분리 전략</h2>
<h3 data-section-id="4zsdhv" data-start="250" data-end="265">1️⃣ 설계 목적</h3>
<p data-start="267" data-end="346">본 Playbook 구조는 Kubernetes 멀티 노드 클러스터를<br data-start="304" data-end="307">
재현 가능하고 확장 가능한 자동화 구조로 구성하기 위해 설계되었다.</p>
<p data-start="348" data-end="364">설계 목표는 다음과 같다.</p>
<ul data-start="366" data-end="475">
<li data-section-id="l9m81e" data-start="366" data-end="391">
<p data-start="368" data-end="391">Kubernetes 클러스터 자동 구성</p>
</li>
<li data-section-id="aq3pg3" data-start="392" data-end="418">
<p data-start="394" data-end="418">Control / Worker 역할 분리</p>
</li>
<li data-section-id="1sc2lp1" data-start="419" data-end="433">
<p data-start="421" data-end="433">재실행 안전성 확보</p>
</li>
<li data-section-id="4eh4oo" data-start="434" data-end="449">
<p data-start="436" data-end="449">기능 단위 책임 분리</p>
</li>
<li data-section-id="frla84" data-start="450" data-end="475">
<p data-start="452" data-end="475">Reset 이후 재구성 가능 구조 확보</p>
</li>
</ul>
<hr data-start="477" data-end="480">
<h3 data-section-id="1p1ckf5" data-start="482" data-end="497">2️⃣ 설계 철학</h3>
<p data-start="499" data-end="562">🔹 1. Single Responsibility per Role<br data-start="535" data-end="538">
각 Role은 하나의 책임만을 수행한다.</p>
<p data-start="564" data-end="643">🔹 2. Orchestration Layer 분리<br data-start="592" data-end="595">
Playbook은 실행 순서를 정의하고,<br data-start="617" data-end="620">
Role은 실제 구성 작업을 수행한다.</p>
<p data-start="645" data-end="708">🔹 3. Control / Worker 논리 분리<br data-start="673" data-end="676">
Inventory 그룹 기반으로 자동 역할을 매핑한다.</p>
<p data-start="710" data-end="795">🔹 4. 재실행 및 Reset 고려 설계<br data-start="733" data-end="736">
클러스터는 언제든지 초기화 후 재구성 가능해야 하며,<br data-start="765" data-end="768">
자동화는 idempotent 구조로 설계한다.</p>
<hr data-start="797" data-end="800">
<h3 data-section-id="17ngnrn" data-start="802" data-end="843">3️⃣ 최종 Playbook 계층 구조 (Kubernetes 기준)</h3>
<pre class="overflow-visible! px-0!" data-start="845" data-end="1213"><div class="w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border corner-superellipse/1.1 border-token-border-light bg-token-bg-elevated-secondary rounded-3xl"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="pointer-events-none absolute inset-x-px top-0 bottom-96"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-bg-elevated-secondary"></div></div></div><div class="corner-superellipse/1.1 rounded-3xl bg-token-bg-elevated-secondary"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>ansible-k8s/</span><br><span>├── ansible.cfg</span><br><span>├── inventory/</span><br><span>│   ├── inventory.ini</span><br><span>│   ├── group_vars/</span><br><span>│   └── host_vars/</span><br><span>├── playbooks/</span><br><span>│   ├── site.yml</span><br><span>│   ├── prepare.yml</span><br><span>│   ├── control-plane.yml</span><br><span>│   └── worker.yml</span><br><span>└── roles/</span><br><span>    ├── common</span><br><span>    ├── container-runtime</span><br><span>    ├── kubernetes-install</span><br><span>    ├── control-plane-init</span><br><span>    ├── worker-join</span><br><span>    ├── cni-calico</span><br><span>    └── reset</span></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1215" data-end="1218">
<h3 data-section-id="tda22m" data-start="1220" data-end="1249">4️⃣ Playbook 오케스트레이션 전략</h3>
<p data-start="1251" data-end="1283">🔹 site.yml (Single Entry Point)</p>
<ul data-start="1285" data-end="1388">
<li data-section-id="1m0p822" data-start="1285" data-end="1317">
<p data-start="1287" data-end="1317">import_playbook: prepare.yml</p>
</li>
<li data-section-id="1mh9qk7" data-start="1318" data-end="1356">
<p data-start="1320" data-end="1356">import_playbook: control-plane.yml</p>
</li>
<li data-section-id="1vazqe5" data-start="1357" data-end="1388">
<p data-start="1359" data-end="1388">import_playbook: worker.yml</p>
</li>
</ul>
<p data-start="1390" data-end="1472">전체 Kubernetes 자동화를 단일 실행 지점으로 통합<br data-start="1422" data-end="1425">
단계별 실행 및 검증 가능<br data-start="1439" data-end="1442">
Control → Worker 순차 실행 구조 유지</p>
<hr data-start="1474" data-end="1477">
<h3 data-section-id="14q5wnp" data-start="1479" data-end="1504">5️⃣ Role 구성 및 책임 정의</h3>
<p data-start="1506" data-end="1546">Role은 기능 단위로 분리되며, 각 계층별 책임을 명확히 정의한다.</p>
<h4 data-start="1548" data-end="1573">🔹 Node Base Layer</h4>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Role | 주요 책임
-- | --
common | OS 표준화, sysctl 설정, 커널 모듈 로드, swap 비활성화
container-runtime | CRI-O 설치 및 kubelet 연동 설정
kubernetes-install | kubeadm / kubelet 설치 및 Minor 버전 고정

</div></div>
<hr data-start="2163" data-end="2166">
<h3 data-section-id="1rlpa79" data-start="2168" data-end="2183">6️⃣ 실행 흐름</h3>
<p data-start="2185" data-end="2322">Provision → Node Standardization → Runtime Install → Control Plane Init → Worker Join → CNI Apply → Cluster Validation → Reset 가능 상태 유지</p><!--EndFragment-->
</body>
</html>