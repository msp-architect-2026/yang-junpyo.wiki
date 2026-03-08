# 🎬 모니터링 및 Slack 알림

<details>
<summary>📹 Prometheus / Grafana / Alertmanager UI 접속 확인</summary>
<br>

`11_monitoring.yml` 플레이북으로 kube-prometheus-stack이 Helm으로 자동 배포되며 Prometheus, Grafana, Alertmanager가 한번에 구성됩니다.
클러스터 전체 메트릭 수집부터 시각화, 알림 전송까지 모니터링 전 스택이 자동화됩니다.

<br>

| 운영 기능 | 내용 |
|---|---|
| 메트릭 수집 | Prometheus가 전체 노드 및 Pod 메트릭 자동 수집 |
| 시각화 | Grafana 대시보드로 클러스터 상태 실시간 모니터링 |
| 알림 관리 | Alertmanager가 Alert 룰 기반으로 Slack 알림 자동 전송 |
| Node Exporter | 전체 워커 노드 CPU / 메모리 / 디스크 메트릭 자동 수집 |
| kube-state-metrics | Pod / Deployment / Node 등 Kubernetes 리소스 상태 메트릭 수집 |

<br>

| 서비스 | 접속 주소 | 확인 내용 |
|---|---|---|
| Prometheus | `http://192.168.0.120:30860` | 메트릭 수집 현황 및 Alert 룰 3개 적용 확인 |
| Grafana | `http://192.168.0.120:30300` | Kubernetes 클러스터 / 노드 / Pod / CoreDNS 대시보드 확인 |
| Alertmanager | `http://192.168.0.120:31257` | Alert 그룹 및 Slack 알림 라우팅 설정 확인 |

<br>

| Grafana 주요 대시보드 | 내용 |
|---|---|
| Kubernetes / Compute Resources / Cluster | 전체 클러스터 CPU / 메모리 사용률 |
| Kubernetes / Compute Resources / Node | 노드별 리소스 사용 현황 |
| Kubernetes / Compute Resources / Pod | Pod별 리소스 사용 현황 |
| Node Exporter / Nodes | 워커 노드 시스템 메트릭 |
| CoreDNS | 클러스터 DNS 요청 및 응답 상태 |

<br>

> Ansible 플레이북 하나로 모니터링 전 스택이 자동 배포되어 별도 구성 없이 즉시 클러스터 전체 상태 모니터링이 가능합니다.

<br>

[Prometheus Grafana Alertmanager UI 접속 확인.zip](https://github.com/user-attachments/files/25825187/Prometheus.Grafana.Alertmanager.UI.zip)

</details>

<details>
<summary>📹 Slack 알림 발생 및 해소 확인</summary>
<br>

`11_monitoring.yml`, `11-1_monitoring-alerts.yml` 플레이북으로 Prometheus Alert 룰이 자동 구성되며 장애 발생 시 Slack `#qwe` 채널로 즉시 알림이 전송됩니다.
영상은 NodeHighMemoryUsage 시나리오로 촬영되었으며 나머지 알림도 동일한 방식으로 동작합니다.

<br>

| Alert 룰 | 발생 조건 | 심각도 |
|---|---|---|
| NodeHighCPUUsage | CPU 사용률 80% 초과 1분 지속 | warning |
| NodeHighMemoryUsage | 메모리 사용률 85% 초과 1분 지속 | warning |
| PodCrashLooping | Pod 재시작 임계값 초과 1분 지속 | critical |

<br>

| 상황 | 동작 |
|---|---|
| 장애 발생 | Prometheus가 조건 감지 → Alertmanager로 전달 → Slack `#qwe` 채널 🔴 [장애 발생] 알림 전송 |
| 장애 해소 | 조건 해소 감지 → Alertmanager `resolve_timeout 1m` 후 → Slack `#qwe` 채널 ✅ [장애 해소] 알림 전송 |

<br>

| Alertmanager 설정 | 값 |
|---|---|
| group_wait | 1m |
| group_interval | 1m |
| repeat_interval | 1m |
| resolve_timeout | 1m |

<br>

> 장애 발생부터 해소까지 자동으로 감지하여 Slack으로 실시간 알림이 전송되며 별도 모니터링 인원 없이 운영 상태를 즉시 파악할 수 있습니다.

<br>

[slack 알림.zip](https://github.com/user-attachments/files/25825057/slack.zip)

</details>