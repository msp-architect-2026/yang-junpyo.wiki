# 🎬 모니터링 및 Slack 알림

<details>
<summary>📹 Prometheus / Grafana / Alertmanager UI 접속 확인</summary>
<br>

<!-- 영상 URL 삽입 -->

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