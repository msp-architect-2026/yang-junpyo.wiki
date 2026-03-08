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
<br>

Grafana에서 Node Exporter Full 대시보드를 통해 전체 노드의 시스템 메트릭을 시각화한다.
CPU / 메모리 / 디스크 / 네트워크 메트릭이 실시간으로 수집되어 대시보드에 표시된다.

<br><br>

<b>Node Exporter Full 대시보드 확인</b>
<br>

- `CPU Usage` — 노드 CPU 사용률 실시간 시각화
- `Load Average` — 1m / 5m / 15m 부하 평균 모니터링
- `Memory Usage` — 메모리 사용률 `60.9%` 실시간 시각화
- `Disk I/O` — 디스크 읽기/쓰기 속도 모니터링
- `Disk Space Usage` — 디스크 사용량 및 여유 공간 확인
- `Network` — 네트워크 수신/송신 트래픽 실시간 모니터링
  > Prometheus 데이터 소스 기반 전체 노드 메트릭 시각화 완료

<img width="700" alt="Node Exporter Full 대시보드 시각화 확인" src="https://github.com/user-attachments/assets/89e7e619-5671-40e5-a9be-183a9c2eb12d" />

</details>

<details>
<summary>🔔 Alert 정책 확인 (CPU / Memory / CrashLoop / NodeNotReady)</summary>
<br>

Ansible이 Prometheus Alert 정책을 자동으로 구성한다.
CPU / Memory / CrashLoop / NodeNotReady 장애 상황 발생 시 Alertmanager를 통해 자동으로 알림이 발송된다.

<br><br>

<b>커스텀 Alert 정책 확인</b>
<br>

- `NodeHighCPUUsage` — CPU 사용률 `80%` 초과 2분 지속 시 `warning` 알림
  > `(100 - avg(rate(node_cpu_seconds_total{mode="idle"}[2m])) * 100) > 80`
- `NodeHighMemoryUsage` — 메모리 사용률 `85%` 초과 2분 지속 시 `warning` 알림
  > `(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100 > 85`
- `PodCrashLooping` — Pod 재시작 횟수 임계값 초과 5분 지속 시 `critical` 알림
  > `rate(kube_pod_container_status_restarts_total[5m]) * 300 > 1`

<img width="700" alt="커스텀 Alert 정책 확인" src="https://github.com/user-attachments/assets/2ab94f74-a685-4121-b9e5-c6389c66800b" />

<br><br>

<b>NodeNotReady Alert 정책 확인</b>
<br>

- `KubeNodeNotReady` — 노드 `15분` 이상 NotReady 상태 지속 시 알림
  > Prometheus Operator 기본 내장 Alert 정책 자동 적용

<img width="700" alt="NodeNotReady Alert 정책 확인" src="https://github.com/user-attachments/assets/c252bd91-32a0-482c-b1b3-489fec8ad50a" />

</details>

<details>
<summary>💬 Alertmanager Slack 연동 확인</summary>
<br>

Ansible이 Alertmanager Slack 연동 설정을 자동으로 구성한다.
장애 발생 및 해소 시 Slack 채널로 자동 알림이 발송된다.

<br><br>

<b>Alertmanager Slack 연동 설정 확인</b>
<br>

- `receivers: slack-notifications` → Slack Webhook URL 자동 설정
  > `channel: '#qwe'` — Slack 알림 채널 자동 설정
  > `send_resolved: true` — 장애 해소 시 자동 알림 발송
- 알림 메시지 포맷 자동 설정
  > `🔴 [장애 발생]` — 장애 발생 시 심각도 / 내용 / 상세 메시지 자동 발송
  > `✅ [장애 해소]` — 장애 해소 시 자동 알림 발송
- `route` 설정 자동 구성
  > `group_wait: 30s` — 알림 그룹 대기 시간
  > `repeat_interval: 1h` — 알림 반복 주기
  > `Watchdog` — 내부 헬스체크 알림 자동 필터링

<img width="700" alt="Alertmanager Slack 연동 설정 확인" src="https://github.com/user-attachments/assets/c024cfdd-31e8-4f70-a13a-8b190f2dcb09" />

</details>

<details>
<summary>🔴 장애 시뮬레이션 및 Slack 알림 발생/해소 확인</summary>
<br>

장애 발생 시 Alertmanager가 자동으로 감지하여 Slack 채널로 알림을 발송하고,
장애 해소 시 자동으로 해소 알림이 발송된다.

<br><br>

<b>🔴 장애 발생 Slack 알림 확인</b>
<br>

- `NodeNotReady` — 노드 NotReady 상태 감지 → `critical` 알림 발송
  > `k8s-worker-1 has been NotReady for more than 1 minute`
- `PodCrashLooping` — Pod CrashLoop 감지 → `critical` 알림 발송
  > `Pod test-pod in namespace default is crash looping`
- `etcdMembersDown` / `etcdInsufficientMembers` — etcd 클러스터 장애 감지 → `critical` 알림 발송
- `TargetDown` — 모니터링 타겟 다운 감지 → `warning` 알림 발송

<img width="700" alt="장애 발생 Slack 알림 확인" src="https://github.com/user-attachments/assets/54adc350-8499-454a-a775-503a92a69ccc" />

<br><br>

<b>✅ 장애 해소 Slack 알림 확인</b>
<br>

- 장애 해소 시 `send_resolved: true` 설정으로 자동 해소 알림 발송
  > `etcdMembersDown` / `PodCrashLooping` / `etcdInsufficientMembers` / `NodeNotReady` / `TargetDown` 전체 해소 알림 자동 발송
  > 수동 개입 없이 장애 감지 → 알림 → 해소 전체 흐름 자동화 완료

<img width="700" alt="장애 해소 Slack 알림 확인" src="https://github.com/user-attachments/assets/08c837cd-25d2-438e-92b8-ca4996665dad" />

</details>