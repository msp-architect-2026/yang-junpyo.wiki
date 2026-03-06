<details>
<summary>📦 Prometheus 자동 설치 및 서비스 확인</summary>
<br>

Ansible이 Helm을 통해 Prometheus 모니터링 스택을 자동으로 설치한다.
Prometheus / Alertmanager / Node Exporter / Grafana가 단일 Helm 차트로 자동 구성된다.

<br><br>

<b>Prometheus 관련 Pod 상태 확인</b>
<br>

- `kubectl get pods -n monitoring | grep prometheus` → 전체 Pod `Running` 확인
  > `prometheus-monitoring-kube-prometheus-prometheus-0` — Prometheus 서버 정상 기동
  > `monitoring-kube-prometheus-operator` — Prometheus Operator 정상 기동
  > `monitoring-prometheus-node-exporter` — 전체 노드 메트릭 수집 에이전트 정상 기동

<img width="700" alt="Prometheus Pod 상태 확인" src="https://github.com/user-attachments/assets/5e81b4a0-398c-42e5-85f1-2ab785a2a56b" />

<br><br>

<b>Prometheus 서비스 확인</b>
<br>

- `kubectl get svc -n monitoring | grep prometheus` → 서비스 확인
  > `monitoring-kube-prometheus-prometheus` — Prometheus 서버 `9090` 포트 서비스
  > `monitoring-prometheus-node-exporter` — Node Exporter `9100` 포트 서비스

<img width="700" alt="Prometheus 서비스 확인" src="https://github.com/user-attachments/assets/ec48b8ac-e6fd-4e91-a949-608299412eba" />

<br><br>

<b>모니터링 전체 서비스 확인</b>
<br>

- `kubectl get svc -n monitoring` → 전체 모니터링 스택 서비스 확인
  > `monitoring-grafana` — `NodePort 30300` 외부 접근 가능
  > Prometheus / Alertmanager / Node Exporter 전체 서비스 자동 구성 완료

<img width="608" height="124" alt="image" src="https://github.com/user-attachments/assets/5432f85c-5518-4bc9-8fdb-eff06442af26" />

</details>

<details>
<summary>🎯 Prometheus Target 수집 상태 확인</summary>
<br>

Prometheus가 클러스터 전체 컴포넌트 및 GitLab 서버 메트릭을 자동으로 수집한다.
전체 Target이 `UP` 상태로 정상 수집 중임을 확인한다.

<br><br>

<b>수집 중인 Target 목록</b>
<br>

- `gitlab-server` — GitLab 서버 메트릭 수집 (`1/1 UP`)
- `monitoring-grafana` — Grafana 메트릭 수집 (`1/1 UP`)
- `alertmanager` — Alertmanager 메트릭 수집 (`1/1 UP`)
- `apiserver` — Kubernetes API 서버 메트릭 수집 (`1/1 UP`)
- `coredns` — CoreDNS 메트릭 수집 (`2/2 UP`)
- `kube-controller-manager` — 컨트롤러 매니저 메트릭 수집 (`1/1 UP`)
- `kube-etcd` — etcd 메트릭 수집 (`1/1 UP`)
- `kube-proxy` — 전체 노드 kube-proxy 메트릭 수집 (`5/5 UP`)
- `kube-scheduler` — 스케줄러 메트릭 수집 (`1/1 UP`)
- `kubelet` — 전체 노드 kubelet 메트릭 수집 (`5/5 UP`)
- `node-exporter` — 전체 노드 시스템 메트릭 수집 (`5/5 UP`)

<br>

<img width="700" alt="Prometheus Target 수집 상태 1" src="https://github.com/user-attachments/assets/14231056-b181-4a5c-add1-76b273f28d55" />

<br><br>

<img width="700" alt="Prometheus Target 수집 상태 2" src="https://github.com/user-attachments/assets/dd127c93-f54d-4ade-90e4-65fb37145cd5" />

<br><br>

<img width="700" alt="Prometheus Target 수집 상태 3" src="https://github.com/user-attachments/assets/70d87a7e-fb1e-4ab4-bd04-263882691c01" />

<br><br>

<img width="700" alt="Prometheus Target 수집 상태 4" src="https://github.com/user-attachments/assets/b74a4215-4701-4adf-8e66-667bcae3ea27" />

</details>

<details>
<summary>🖥️ Node Exporter 전체 노드 메트릭 수집 확인</summary>
<br>

Node Exporter가 전체 노드에 자동으로 배포되어 CPU / 메모리 / 디스크 등 시스템 메트릭을 수집한다.
Prometheus가 전체 노드의 메트릭을 정상적으로 수집 중임을 확인한다.

<br><br>

<b>노드 CPU 메트릭 수집 확인</b>
<br>

- `node_cpu_seconds_total` 쿼리 실행 → `Result series: 96` 확인
  > 전체 노드 CPU 메트릭 정상 수집 중
  > `gitlab-server` 포함 전체 인스턴스 메트릭 수집 확인

<img width="700" alt="Node Exporter CPU 메트릭 수집 확인" src="https://github.com/user-attachments/assets/2168967e-66af-4e0b-8023-cee2dc08fc71" />

<br><br>

<b>전체 노드 Node Exporter 수집 상태 확인</b>
<br>

- `up{job="node-exporter"}` 쿼리 실행 → 전체 노드 `1` 확인
  > `Result series: 5` — 전체 5개 노드 Node Exporter 정상 동작
  > `192.168.2.131` / `192.168.2.130` / `192.168.2.134` / `192.168.0.120` / `192.168.2.140` 전체 노드 수집 중

<img width="700" alt="전체 노드 Node Exporter 수집 상태 확인" src="https://github.com/user-attachments/assets/6b11d51b-03a6-4562-8e3d-0d05b28c8dea" />

</details>

<details>
<summary>🐳 GitLab 서버 Node Exporter 연동 확인</summary>
<br>

Prometheus가 Kubernetes 클러스터 외부의 GitLab 서버 메트릭도 자동으로 수집한다.
GitLab 서버에 Node Exporter를 연동하여 서버 시스템 메트릭을 클러스터 모니터링에 통합한다.

<br><br>

<b>GitLab 서버 Node Exporter 수집 상태 확인</b>
<br>

- `up{job="gitlab-server"}` 쿼리 실행 → `1` 확인
  > `instance="gitlab-server"` — GitLab 서버 메트릭 정상 수집 중
  > `Result series: 1` — GitLab 서버 Node Exporter 연동 완료

<img width="700" alt="GitLab 서버 Node Exporter 수집 상태 확인" src="https://github.com/user-attachments/assets/31d4efc8-2835-4abd-8cd0-83296218f20c" />

</details>

<details>
<summary>📊 Grafana 대시보드 자동 설치 및 접속 확인</summary>
<br>

Ansible이 Helm을 통해 Grafana를 자동으로 설치하고 NodePort `30300`으로 외부 접근 가능하도록 자동 구성한다.

<br><br>

<b>Grafana 로그인 화면 접속 확인</b>
<br>

- `http://192.168.0.120:30300` → Grafana 로그인 화면 정상 접속 확인
  > NodePort `30300`으로 외부 접근 가능 → Grafana 서비스 정상 동작

<img width="700" alt="Grafana 로그인 화면 접속 확인" src="https://github.com/user-attachments/assets/45fa0a85-8ce2-47ca-918b-54f0cd702e85" />

<br><br>

<b>Grafana 대시보드 메인 화면 확인</b>
<br>

- Grafana 메인 화면 정상 접속 확인
  > `Add your first data source` / `Create your first dashboard` — Grafana 초기 설정 완료
  > Prometheus 데이터 소스 자동 연동 완료

<img width="700" alt="Grafana 대시보드 메인 화면 확인" src="https://github.com/user-attachments/assets/5bda8ee8-1fcd-416d-9c2e-803dcc933f87" />

</details>

<details>
<summary>📈 Node Exporter Full 대시보드 시각화 확인</summary>
</details>

<details>
<summary>🔔 Alert 정책 확인 (CPU / Memory / CrashLoop / NodeNotReady)</summary>
</details>

<details>
<summary>💬 Alertmanager Slack 연동 확인</summary>
</details>

<details>
<summary>🔴 장애 시뮬레이션 및 Slack 알림 발생/해소 확인</summary>
</details>