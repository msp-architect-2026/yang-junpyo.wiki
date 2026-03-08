<details>
<summary>🔴 Pod 강제 삭제 장애 시뮬레이션</summary>
<br>

Kubernetes ReplicaSet이 Pod 장애를 자동으로 감지하고 즉시 재생성하여
서비스 중단 없이 지정된 replica 수를 유지한다.

<br><br>

<b>Pod 강제 삭제 전 상태 확인</b>
<br>

- `sample-app` Pod 2개 Running 상태 확인
  > `sample-app-5cc7689fd4-f927c` / `sample-app-5cc7689fd4-sm6m6` — 정상 동작 중

<img width="700" alt="Pod 강제 삭제 전 상태 확인" src="https://github.com/user-attachments/assets/69763f01-b7dd-459e-8a3d-d0a82994dd2f" />

<br><br>

<b>Pod 강제 삭제 실행</b>
<br>

- `kubectl delete pod --force --grace-period=0` — Pod 강제 삭제로 장애 시뮬레이션
  > `pod "sample-app-5cc7689fd4-sm6m6" force deleted` — Pod 강제 삭제 완료

<img width="700" alt="Pod 강제 삭제 실행" src="https://github.com/user-attachments/assets/1bcb8adc-b07e-4922-83a2-1b1257e6e152" />

<br><br>

<b>Pod 자동 재생성 확인</b>
<br>

- ReplicaSet이 삭제된 Pod를 즉시 감지하여 새 Pod 자동 재생성
  > 새 Pod Running 상태로 replica 수 자동 복구 확인

<img width="700" alt="Pod 자동 재생성 확인" src="https://github.com/user-attachments/assets/97eea141-4dce-48a6-b2f8-2cb58129ca9d" />

</details>

<details>
<summary>🔄 ReplicaSet 기반 자동 Pod 재생성 확인</summary>
<br>

Kubernetes ReplicaSet이 항상 지정된 replica 수를 유지한다.
Pod가 강제 삭제되면 ReplicaSet Controller가 즉시 감지하여 새 Pod를 자동 재생성한다.

<br><br>

<b>ReplicaSet DESIRED / CURRENT / READY 상태 확인</b>
<br>

- `sample-app-5cc7689fd4` — DESIRED: 2 / CURRENT: 2 / READY: 2 자동 유지 확인
  > Pod 강제 삭제 후에도 replica 수 자동 복구 완료

<img width="700" alt="ReplicaSet 상태 확인" src="https://github.com/user-attachments/assets/43c13588-3a39-4af4-b863-bf501f379b7c" />

<br><br>

<b>ReplicaSet SuccessfulCreate 이벤트 확인</b>
<br>

- `replicaset-controller` — Pod 삭제 감지 후 즉시 새 Pod 자동 재생성
  > `SuccessfulCreate` — 새 Pod 자동 생성 이벤트 확인

<img width="700" alt="ReplicaSet SuccessfulCreate 이벤트 확인" src="https://github.com/user-attachments/assets/396f9572-bcba-44af-b874-9605a03e6c2e" />

</details>

<details>
<summary>✅ 복구 후 서비스 정상 응답 확인</summary>
<br>

Pod 강제 삭제 후 ReplicaSet이 새 Pod를 자동 재생성하고
서비스가 중단 없이 정상 응답하는지 최종 확인한다.

<br><br>

<b>curl 서비스 응답 확인</b>
<br>

- `curl -H "Host: sample-app.local" http://192.168.0.120:30416` — 서비스 정상 응답 확인
  > `MSP Infrastructure Platform CI/CD TEST` — Pod 복구 후 서비스 정상 서빙 확인

<img width="700" alt="curl 서비스 응답 확인" src="https://github.com/user-attachments/assets/05d61b92-a829-41bf-a9b7-c88334d2d97c" />

<br><br>

<b>복구된 Pod Running 상태 확인</b>
<br>

- `sample-app-5cc7689fd4-xsstt` / `sample-app-5cc7689fd4-z646z` — 새 Pod Running 확인
  > Pod 강제 삭제 후 ReplicaSet이 자동 재생성한 Pod가 정상 동작 중

<img width="700" alt="복구된 Pod Running 상태 확인" src="https://github.com/user-attachments/assets/4e5a4892-e684-4522-9ec0-bb26b935fa5c" />

</details>

<details>
<summary>📊 Prometheus 재시작 횟수 메트릭 확인</summary>
<br>

Prometheus가 Pod 재시작 횟수를 자동으로 수집하여
Self-Healing 동작 여부를 메트릭으로 검증할 수 있다.

<br><br>

<b>kube_pod_container_status_restarts_total 메트릭 확인</b>
<br>

- `kube_pod_container_status_restarts_total{namespace="gitlab-runner"}` — Pod 재시작 횟수 조회
  > `sample-app-5cc7689fd4-xsstt` / `sample-app-5cc7689fd4-z646z` — 재시작 횟수 0 확인
  > Pod 강제 삭제 후 재생성된 Pod가 재시작 없이 정상 동작 중임을 메트릭으로 확인

<img width="700" alt="Prometheus 재시작 횟수 메트릭 확인" src="https://github.com/user-attachments/assets/fc431730-f762-4806-af80-9a483b97e6a4" />

</details>