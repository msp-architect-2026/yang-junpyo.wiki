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
</details>

<details>
<summary>🖥️ Node Exporter 전체 노드 메트릭 수집 확인</summary>
</details>

<details>
<summary>🐳 GitLab 서버 Node Exporter 연동 확인</summary>
</details>

<details>
<summary>📊 Grafana 대시보드 자동 설치 및 접속 확인</summary>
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