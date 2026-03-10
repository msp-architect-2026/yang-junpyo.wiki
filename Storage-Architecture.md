# 모니터링 및 관측

---

## 1️⃣ 개요

이 프로젝트의 모니터링은 kube-prometheus-stack 기반으로 구성된다.  
Prometheus / Grafana / Alertmanager / Node Exporter가 단일 Helm 차트로 배포되며  
클러스터 상태를 실시간으로 관측하고 장애 발생 시 Slack으로 즉시 알림을 전송한다.

| 서비스 | 접속 주소 | 용도 |
|--------|-----------|------|
| Prometheus | http://192.168.0.120:30860 | 메트릭 수집 및 쿼리 |
| Grafana | http://192.168.0.120:30300 | 대시보드 시각화 |
| Alertmanager | http://192.168.0.120:31257 | 알림 규칙 관리 및 발송 |

> 장애 발생 시 사람이 직접 확인하기 전에 Slack으로 실시간 알림이 전송된다.  
> 모니터링이 없으면 Pod가 죽어도, 노드가 NotReady가 돼도 아무도 모른다.

---

## 2️⃣ 아키텍처

<p align="center"><img width="700" src="https://github.com/user-attachments/assets/be7f90d0-457d-46bc-9411-8f2132f4e1fb" /></p>

---

## 3️⃣ 구성 요소

| 구성 요소 | 역할 | 배포 방식 |
|-----------|------|-----------|
| Prometheus | 메트릭 수집 / 저장 / 쿼리 | kube-prometheus-stack Helm |
| Grafana | 대시보드 시각화 | kube-prometheus-stack Helm |
| Alertmanager | 알림 규칙 평가 / Slack 발송 | kube-prometheus-stack Helm |
| Node Exporter | 노드 리소스 메트릭 수집 | DaemonSet |
| kube-state-metrics | K8s 오브젝트 상태 메트릭 수집 | Deployment |
| PrometheusRule | 커스텀 알림 규칙 정의 | kubectl apply |

---

## 4️⃣ 동작 흐름
```
[11_monitoring.yml]
   │
   ├─ monitoring-stack
   │   ├─ Helm 설치
   │   ├─ monitoring 네임스페이스 생성
   │   ├─ values.yaml.j2 → /tmp/monitoring-values.yaml (Jinja2 렌더링)
   │   │   slack_webhook_url 자동 주입
   │   ├─ kube-prometheus-stack Helm 배포
   │   └─ 모니터링 Pod 8개 이상 Running 검증
   │
   └─ monitoring-alerts
       ├─ PrometheusRule 매니페스트 생성
       └─ kubectl apply

[11-1_monitoring-alerts.yml]
   └─ monitoring-alerts (알림 규칙 단독 재적용)

메트릭 수집 흐름
Node Exporter (DaemonSet) → Prometheus → Grafana 대시보드
                                       → Alertmanager → Slack #qwe
```

---

아래는 각 구성 요소의 상세 설정이다.

<details>
<summary><strong>kube-prometheus-stack 배포</strong></summary>

kube-prometheus-stack은 Prometheus / Grafana / Alertmanager / Node Exporter를  
단일 Helm 차트로 배포하는 모니터링 통합 패키지다.
```yaml
- name: Deploy kube-prometheus-stack
  shell: |
    helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
      --namespace monitoring \
      --values /tmp/monitoring-values.yaml \
      --wait \
      --timeout 10m
```

- `--wait` — 모든 Pod이 Ready 상태가 될 때까지 대기
- `--timeout 10m` — 10분 내 배포 완료 강제
- `helm upgrade --install` — 이미 배포된 경우 업그레이드, 멱등성 보장

**배포 후 자동 검증**
```yaml
- name: Verify monitoring pods
  shell: kubectl get pods -n monitoring --field-selector=status.phase=Running | grep -v NAME | wc -l
  register: pod_count

- name: Assert monitoring pods are running
  assert:
    that: pod_count.stdout | int >= 8
    msg: "모니터링 Pod가 정상 실행되지 않았습니다."
```

**운영 관점**  
배포 후 Running 상태 Pod이 8개 미만이면 즉시 Playbook이 실패 처리된다.  
모니터링이 정상 구성되지 않은 상태로 다음 단계로 넘어가는 것을 방지한다.

</details>

<br>

<details>
<summary><strong>Prometheus 구성</strong></summary>

Prometheus는 클러스터 전체 메트릭을 수집하고 저장한다.  
Node Exporter / kube-state-metrics / etcd / kube-apiserver 등  
클러스터 내 모든 컴포넌트의 메트릭을 자동으로 수집한다.
```yaml
# values.yaml.j2
prometheus:
  service:
    type: NodePort
    nodePort: 30860
  prometheusSpec:
    retention: 7d
    resources:
      requests:
        memory: 256Mi
        cpu: 100m
```

| 항목 | 값 | 의미 |
|------|-----|------|
| NodePort | 30860 | 외부 접속 포트 |
| retention | 7d | 메트릭 7일 보존 |
| memory request | 256Mi | 최소 메모리 보장 |
| cpu request | 100m | 최소 CPU 보장 |

**운영 관점**  
retention 7d로 설정해 7일치 메트릭을 보존한다.  
장애 발생 후 소급해서 원인을 분석할 때 활용할 수 있다.

</details>

<br>

<details>
<summary><strong>Grafana 구성</strong></summary>

Grafana는 Prometheus 메트릭을 시각화하는 대시보드 도구다.  
kube-prometheus-stack 배포 시 Prometheus가 기본 데이터소스로 자동 연결된다.
```yaml
# values.yaml.j2
grafana:
  adminPassword: "{{ grafana_admin_password | default('admin') }}"
  service:
    type: NodePort
    nodePort: 30300
```

| 항목 | 값 |
|------|----|
| NodePort | 30300 |
| 초기 비밀번호 | admin (변경 권장) |

**Grafana 비밀번호 자동 출력**
```yaml
- name: Get Grafana admin password
  shell: kubectl get secret -n monitoring monitoring-grafana -o jsonpath='{.data.admin-password}' | base64 -d
  register: grafana_password

- name: Show Grafana admin password
  debug:
    msg: "Grafana 관리자 비밀번호: {{ grafana_password.stdout }}"
```

**운영 관점**  
Playbook 실행 완료 후 Grafana 비밀번호가 자동으로 출력된다.  
별도로 Secret을 조회할 필요 없이 바로 로그인 가능하다.

</details>

<br>

<details>
<summary><strong>Alertmanager + Slack 알림</strong></summary>

Alertmanager는 Prometheus 알림 규칙을 평가하고  
조건 충족 시 Slack #qwe 채널로 실시간 알림을 전송한다.

**Slack Webhook 자동 주입 (Jinja2)**

`group_vars/all.yml`의 `slack_webhook_url`이  
`values.yaml.j2` 템플릿에 자동으로 주입된다.
```yaml
# values.yaml.j2
alertmanager:
  service:
    type: NodePort
    nodePort: 31257
  config:
    global:
      resolve_timeout: 1m
    route:
      group_by: ['alertname']
      group_wait: 1m
      group_interval: 1m
      repeat_interval: 1m
      receiver: 'slack-notifications'
      routes:
      - matchers:
        - alertname = "Watchdog"
        receiver: "null"
    receivers:
    - name: 'slack-notifications'
      slack_configs:
      - api_url: '{{ slack_webhook_url }}'
        channel: '#qwe'
        send_resolved: true
```

**Slack 알림 형식**
```
🔴 [장애 발생] NodeHighCPUUsage
심각도: warning
내용: High CPU usage detected
상세: Node CPU usage is above 80% for more than 2 minutes.

✅ [장애 해소] NodeHighCPUUsage
```

**운영 관점**  
`send_resolved: true`로 설정해 장애 해소 시에도 알림이 전송된다.  
Watchdog 알림은 `null` receiver로 라우팅해 불필요한 알림을 차단했다.  
Slack Webhook URL이 변경될 경우 `group_vars/all.yml`만 수정하고  
Playbook을 재실행하면 자동 반영된다.

</details>

<br>

<details>
<summary><strong>PrometheusRule (커스텀 알림 규칙)</strong></summary>

PrometheusRule CRD로 커스텀 알림 규칙을 정의하고 Prometheus에 자동 적용한다.
```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: custom-node-alerts
  namespace: monitoring
  labels:
    release: monitoring
spec:
  groups:
  - name: node-alerts
    rules:
    - alert: NodeHighCPUUsage
      expr: (100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[2m])) * 100)) > 80
      for: 1m
      labels:
        severity: warning
      annotations:
        summary: "High CPU usage detected"
        description: "Node CPU usage is above 80% for more than 2 minutes."

    - alert: NodeHighMemoryUsage
      expr: (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100 > 85
      for: 1m
      labels:
        severity: warning
      annotations:
        summary: "High Memory usage detected"
        description: "Node Memory usage is above 85% for more than 2 minutes."

    - alert: PodCrashLooping
      expr: rate(kube_pod_container_status_restarts_total[5m]) * 300 > 1
      for: 1m
      labels:
        severity: critical
      annotations:
        summary: "Pod is crash looping"
        description: "Pod {{ $labels.pod }} in namespace {{ $labels.namespace }} is crash looping."
```

**알림 규칙 요약**

| 알림 | 조건 | 지속 시간 | 심각도 |
|------|------|-----------|--------|
| NodeHighCPUUsage | CPU > 80% | 1분 | warning |
| NodeHighMemoryUsage | Memory > 85% | 1분 | warning |
| PodCrashLooping | restart rate 초과 | 1분 | critical |

**운영 관점**  
`labels.release: monitoring`이 설정되어야 Prometheus Operator가  
해당 PrometheusRule을 자동으로 감지하고 적용한다.  
알림 규칙만 변경할 경우 `11-1_monitoring-alerts.yml`을 단독 실행하면 된다.

</details>

<br>

<details>
<summary><strong>Node Exporter</strong></summary>

Node Exporter는 각 노드의 CPU / Memory / Disk / Network 메트릭을 수집한다.  
DaemonSet으로 배포되어 모든 노드에 자동으로 실행된다.
```yaml
# values.yaml.j2
nodeExporter:
  enabled: true
```

**수집 메트릭 예시**

| 메트릭 | 설명 |
|--------|------|
| node_cpu_seconds_total | CPU 사용 시간 |
| node_memory_MemAvailable_bytes | 사용 가능한 메모리 |
| node_filesystem_avail_bytes | 디스크 여유 공간 |
| node_network_receive_bytes_total | 네트워크 수신 바이트 |

**실제 클러스터 상태**
```
monitoring   monitoring-prometheus-node-exporter-4f7sd   1/1   Running
monitoring   monitoring-prometheus-node-exporter-gw6dn   1/1   Running
monitoring   monitoring-prometheus-node-exporter-tzjhx   1/1   Running
monitoring   monitoring-prometheus-node-exporter-vx5bf   1/1   Running
monitoring   monitoring-prometheus-node-exporter-wd294   1/1   Running
monitoring   monitoring-prometheus-node-exporter-xvkp6   1/1   Running
```

**운영 관점**  
신규 Worker 노드 투입 시 DaemonSet이 자동으로 해당 노드에 Node Exporter를 배포한다.  
별도 설정 없이 새 노드의 메트릭이 자동으로 수집된다.

</details>

---

## 5️⃣ 운영 활용

- 노드 리소스 이상 감지 시 Slack #qwe 실시간 알림 수신
- Grafana :30300 대시보드로 클러스터 전체 상태 실시간 확인
- Prometheus :30860에서 직접 PromQL 쿼리로 메트릭 분석
- 알림 규칙 변경 시 `11-1_monitoring-alerts.yml` 단독 실행으로 즉시 반영
- 신규 노드 투입 시 Node Exporter 자동 배포로 메트릭 자동 수집

---

## 6️⃣ 해결한 문제

| 문제 | 기존 방식 | 도입 후 |
|------|-----------|---------|
| 장애 인지 지연 | 직접 확인 전까지 모름 | Slack 실시간 알림 |
| 클러스터 상태 파악 | kubectl 직접 실행 | Grafana 대시보드 실시간 시각화 |
| 알림 규칙 관리 | 없음 | PrometheusRule CRD로 코드 관리 |
| 장애 해소 확인 | 수동 확인 | Slack 장애 해소 알림 자동 수신 |
| 신규 노드 모니터링 | 수동 설정 필요 | DaemonSet 자동 배포 |

---

> GitLab 형상 관리 → [GitLab-Configuration](GitLab-Configuration)