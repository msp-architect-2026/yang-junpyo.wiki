<details>
<summary>🚀 Nginx Ingress Controller 자동 설치 확인</summary>
<br>

Kubernetes 클러스터 외부에서 내부 서비스에 접근하려면 단순 NodePort 방식은
서비스마다 포트를 별도로 노출해야 하는 한계가 있다.
Nginx Ingress Controller를 도입하면 단일 진입점(80/443)으로 도메인 기반 라우팅이 가능하고,
Ansible이 이를 클러스터에 자동으로 설치 및 구성한다.

<br><br>

<b>Nginx Ingress Controller Running 확인</b>
<br>

- `ingress-nginx-controller` — Nginx Ingress Controller 자동 설치 및 Running 확인
  > `NodePort 80:30416/TCP, 443:31945/TCP` — HTTP / HTTPS 단일 진입점 자동 구성

<img width="700" alt="Nginx Ingress Controller Running 확인" src="https://github.com/user-attachments/assets/77756c54-7a25-40b1-b43b-dceff40cf413" />

</details>

<details>
<summary>🔌 NodePort 노출 확인 (80:30416 / 443:31945)</summary>
<br>

Ingress Controller는 클러스터 외부 트래픽을 수신하는 게이트웨이 역할을 한다.
Ansible이 NodePort 방식으로 자동 노출하여 외부에서 80 / 443 포트로 진입한 트래픽이
Ingress 규칙에 따라 내부 서비스로 자동 라우팅된다.

<br><br>

<b>Ingress NodePort 서비스 확인</b>
<br>

- `ingress-nginx-controller` — NodePort 타입으로 자동 노출
  > `80:30416/TCP` — 외부 HTTP 트래픽 수신 포트 자동 설정
  > `443:31945/TCP` — 외부 HTTPS 트래픽 수신 포트 자동 설정
  > `ingress-nginx-controller-admission` — Ingress 리소스 유효성 검증 자동 구성

<img width="700" alt="Ingress NodePort 서비스 확인" src="https://github.com/user-attachments/assets/dd5bafd5-f84a-44a5-8241-7e5dff3fb99d" />

</details>

<details>
<summary>📋 Ingress Resource 생성 및 설정 확인</summary>
<br>

Ingress Resource는 도메인과 내부 서비스를 연결하는 라우팅 규칙을 정의한다.
Ansible이 Ingress Resource를 자동으로 생성하여 `sample-app.local` 도메인으로 들어오는
트래픽을 `sample-app` 서비스로 자동 라우팅하도록 구성한다.

<br><br>

<b>Ingress Resource 생성 확인</b>
<br>

- `sample-app-ingress` — Ingress Resource 자동 생성
  > `CLASS: nginx` / `HOSTS: sample-app.local` / `ADDRESS: 192.168.2.140` — 라우팅 규칙 자동 적용

<img width="700" alt="Ingress Resource 생성 확인" src="https://github.com/user-attachments/assets/6c96f583-a15f-404a-9268-c3de41eeff82" />

<br><br>

<b>Ingress Resource 상세 설정 확인</b>
<br>

- `sample-app.local /` → `sample-app:80` — 도메인 기반 서비스 자동 라우팅
  > `10.244.140.27:80, 10.244.69.225:80` — 2개 Pod로 트래픽 자동 분산 (로드밸런싱)
  > `rewrite-target: /` — URL 경로 재작성 자동 구성

<img width="700" alt="Ingress Resource 상세 설정 확인" src="https://github.com/user-attachments/assets/c4aea2d3-b748-4e00-b6d6-d0cf93f32fd7" />

</details>

<details>
<summary>🌐 도메인 기반 서비스 접근 테스트</summary>
<br>

IP + 포트 방식의 접근은 서비스가 늘어날수록 관리가 어렵다.
도메인 기반 접근을 도입하면 하나의 Ingress Controller로 여러 서비스를
도메인으로 구분하여 라우팅할 수 있다.
Ansible이 `/etc/hosts` 에 도메인을 자동 등록하여 즉시 접근 가능하도록 구성한다.

<br><br>

<b>/etc/hosts 도메인 등록 확인</b>
<br>

- `192.168.2.134 sample-app.local` — Ingress 진입점 도메인 자동 등록

<img width="700" alt="/etc/hosts 도메인 등록 확인" src="https://github.com/user-attachments/assets/52cbadd4-f7bf-4911-8677-0ceaceeca824" />

<br><br>

<b>도메인 기반 서비스 접근 확인</b>
<br>

- `curl -H "Host: sample-app.local" http://192.168.0.120:30416` — 도메인 기반 접근 성공
  > `MSP Infrastructure Platform CI/CD TEST` — Ingress → Service → Pod 라우팅 정상 확인
  > `Deployed via GitLab CI/CD on Kubernetes` — GitLab CI/CD 기반 배포 결과물 정상 서빙 확인

<img width="700" alt="도메인 기반 서비스 접근 확인" src="https://github.com/user-attachments/assets/8ad3d320-eac6-44cf-bdb2-78fb8b745f8f" />

</details>

<details>
<summary>✅ curl 기반 서비스 응답 확인</summary>
<br>

Ingress Controller → Service → Pod 전체 라우팅 경로가 정상 동작하는지
curl 상세 응답으로 최종 검증한다.
HTTP 200 응답과 함께 애플리케이션 콘텐츠가 정상적으로 반환되면
외부 트래픽이 클러스터 내부까지 정상적으로 전달되고 있음을 의미한다.

<br><br>

<b>curl -v 전체 응답 확인</b>
<br>

- `HTTP/1.1 200 OK` — Ingress → Service → Pod 전체 라우팅 경로 정상 동작 확인
  > `MSP Infrastructure Platform CI/CD TEST` — 애플리케이션 응답 정상 확인
  > `Connection #0 to host 192.168.0.120 left intact` — TCP 연결 정상 유지 확인

<img width="700" alt="curl 기반 서비스 응답 확인" src="https://github.com/user-attachments/assets/779d0dc2-beec-4276-8e63-a51be43040ea" />

</details>