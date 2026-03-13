# 트러블슈팅 기록

---

## 1️⃣ 개요

이 페이지는 프로젝트 진행 중 실제로 발생한 트러블슈팅 사례를 기록한다.  
단순 설정 실수가 아닌 구조를 이해해야 해결 가능한 이슈들을 중심으로 정리했다.

---

## 2️⃣ PXE 트러블슈팅

<details>
<summary><strong>PXE 메뉴는 출력되지만 OS 설치가 진행되지 않는 문제</strong></summary>

**증상**  
PXE 네트워크 부팅 성공, PXE 메뉴 정상 출력, 커널 및 initrd 로딩 정상  
그러나 OS 자동 설치가 시작되지 않고 수동 설치 화면으로 전환됨

**원인 분석**  
PXE 부팅 자체는 성공했지만 OS 설치 자동화를 이어주는 연결 고리가 끊어진 상태였다.  
`pxelinux.cfg/default`에 정의된 `inst.repo` / `inst.ks` 경로가  
FTP 서버의 실제 디렉토리 구조와 일치하지 않았다.

**해결**
```
APPEND initrd=initrd.img \
inst.repo=ftp://192.168.0.101/pub \
inst.ks=ftp://192.168.0.101/pub/rockypxe.ks
```

> PXE는 정상 동작하지만 설치가 안 된다는 것은 단계별 연계 구조를 이해해야 파악 가능한 이슈다.  
> 서비스 단독 문제가 아닌 연동 구조 문제였다.

</details>

<br>

<details>
<summary><strong>DHCP는 정상이나 PXE 부팅이 되지 않는 문제</strong></summary>

**증상**  
DHCP 서버 정상 기동, 설정 파일 정상  
그러나 PXE 클라이언트가 IP를 받지 못하거나 PXE 메뉴 진입 실패

**원인 분석**  
PXE 초기 단계는 L2 브로드캐스트 기반 DHCP 통신에 의존한다.  
PXE 서버와 클라이언트가 서로 다른 VMware Host-only 어댑터에 연결되어  
동일 서브넷처럼 보이지만 실제로는 브로드캐스트가 전달되지 않는 구조였다.

**해결**  
PXE 서버와 클라이언트를 동일한 Host-only 네트워크(VMnet)로 통일  
PXE 전용 네트워크로 분리하여 외부 DHCP 및 네트워크 간섭 제거

> 설정이 아닌 가상 네트워크 구조 자체의 문제였다.  
> 서비스 관점이 아닌 네트워크 구조 관점에서 접근해야 해결 가능한 이슈였다.

</details>

<br>

<details>
<summary><strong>TFTP는 실패해도 에러가 거의 출력되지 않는다</strong></summary>

**증상**  
PXE 부팅이 특정 단계에서 멈춤  
명확한 에러 메시지 없음, 표면적으로는 아무 일도 안 일어나는 상태

**원인 분석**  
TFTP는 실패 시 명확한 에러 메시지를 출력하지 않는다.  
서비스 상태만 보면 정상처럼 보이지만  
파일 경로 오류 / 파일 누락 / 권한 문제가 있었다.

**해결**
```bash
journalctl -u tftp
journalctl -u tftp.socket
```

로그를 직접 확인하고 파일 존재 여부 및 경로를 재검증했다.

> 에러가 없다고 정상은 아니다.  
> 조용히 실패하는 서비스 특성을 인지하고 로그 기반으로 접근해야 한다.

</details>

---

## 3️⃣ Kubernetes 트러블슈팅

<details>
<summary><strong>컨테이너 런타임 불일치로 kubelet 기동 실패</strong></summary>

**증상**  
kubelet 기동 실패 및 노드 NotReady 상태 지속

**원인 분석**  
containerd와 CRI-O가 혼재된 상태에서  
kubelet이 서로 다른 runtime endpoint를 참조하며 충돌 발생

**해결**  
단일 런타임(CRI-O)으로 통일  
kubelet 설정 파일의 `container-runtime-endpoint` 재정의  
불필요한 런타임 패키지 제거

> 컨테이너 런타임은 반드시 단일화해야 한다.  
> 자동화 환경에서는 런타임 선택도 설계 요소다.

</details>

<br>

<details>
<summary><strong>Pod CIDR 충돌로 Calico 초기화 실패</strong></summary>

**증상**  
Calico Pod Init 상태 지속, 네트워크 초기화 실패

**원인 분석**  
Pod CIDR 대역이 기존 물리 네트워크와 충돌  
라우팅 테이블에서 동일 대역 확인

**해결**  
kubeadm init 시 `--pod-network-cidr=10.244.0.0/16`으로 재설정  
물리 네트워크(192.168.x.x)와 충돌하지 않는 대역으로 분리

> 네트워크 대역 설계는 사전 문서화가 필수다.  
> Pod CIDR과 물리 네트워크는 반드시 분리해야 한다.

</details>

<br>

<details>
<summary><strong>Kubernetes Minor 버전 불일치로 Worker Join 실패</strong></summary>

**증상**  
Worker Join 실패

**원인 분석**  
자동 설치 과정에서 kubeadm / kubelet 버전 고정이 누락되어  
Control Plane과 Worker 노드에 서로 다른 minor 버전이 설치됨

**해결**  
모든 노드에서 동일 버전으로 패키지 고정  
저장소 URL에 `v1.30` 명시로 항상 동일한 버전 설치 강제

> Kubernetes는 minor 버전 정합성이 매우 중요하다.  
> 자동화에는 반드시 버전 고정 전략이 필요하다.

</details>

<br>

<details>
<summary><strong>TLS 재조인 오류 — 이전 인증 정보 잔존</strong></summary>

**증상**  
Worker 재조인 시 인증 실패

**원인 분석**  
이전 노드 인증 정보와 인증서가 남아 있어  
새로운 Join 요청과 충돌 발생

**해결**  
kubeadm reset 수행  
노드 리소스 삭제 후 재조인

> 인증 관련 문제는 상태 잔존 여부를 먼저 의심해야 한다.  
> Reset 전략은 운영 문서에 반드시 포함되어야 한다.

</details>

<br>

<details>
<summary><strong>Service CIDR 접근 실패 — kube-proxy 규칙 미적용</strong></summary>

**증상**  
ClusterIP 접근 불가

**원인 분석**  
Service CIDR 라우팅이 정상 구성되지 않았거나  
kube-proxy 규칙 미적용 상태

**해결**  
kube-proxy 재배포  
Service CIDR 설정 재검증  
`09_healthcheck.yml`의 Service CIDR 자동 검증 role로 자동화

> Service 네트워크는 CNI와 별개로 점검해야 한다.

</details>

<br>

<details>
<summary><strong>Multi-NIC 환경에서 node-ip 오등록</strong></summary>

**증상**  
kubelet이 의도하지 않은 NIC의 IP로 노드 등록  
Worker 노드 INTERNAL-IP가 192.168.2.x로 잡혀 통신 불안정

**원인 분석**  
Worker 노드에 NIC가 2개(ens160 / ens192) 존재하는 환경에서  
kubelet이 기본 라우트 NIC인 ens192(192.168.2.x)를 자동으로 선택

**해결**
```yaml
- name: Set node IP for kubelet (multi NIC support)
  copy:
    dest: /etc/systemd/system/kubelet.service.d/20-node-ip.conf
    content: |
      [Service]
      Environment="KUBELET_EXTRA_ARGS=--node-ip={{ kubelet_node_ip }}"
```

> 멀티 NIC 환경에서는 kubelet의 자동 감지를 신뢰하면 안 된다.  
> `--node-ip`를 명시적으로 지정해야 한다.

</details>

<br>

<details>
<summary><strong>kubeadm 중복 실행으로 인한 Control Plane 꼬임</strong></summary>

**증상**
```
Port 6443 already in use
/etc/kubernetes/manifests 존재
/var/lib/etcd 데이터 잔존
```

**원인 분석**  
Control Plane 일부가 이미 생성된 상태에서 init을 재실행하여  
포트 점유 및 etcd 데이터 충돌 발생

**해결**  
kubeadm reset 수행  
etcd 및 manifests 정리 후 정상 상태에서 재-init

> `kubeadm init`은 멱등하지 않다.  
> 중복 실행 시 클러스터 상태가 쉽게 꼬인다.  
> `creates: /etc/kubernetes/admin.conf` 조건으로 중복 실행을 방지했다.

</details>

<br>

<details>
<summary><strong>CNI 완료 기준 오판 — apply ≠ Running</strong></summary>

**증상**  
`kubectl apply` 성공 이후에도 calico-kube-controllers가 ErrImagePull 상태

**원인 분석**  
외부 레지스트리 접근 불가 및 HTTPS 통신 불안정으로  
이미지 Pull 실패

**진단**
```bash
ip route
ping 8.8.8.8
curl -I https://registry-1.docker.io/v2/
crictl pull <image>
```

**해결**  
외부 통신 정상화 후 이미지 수동 pull  
calico 관련 Pod 모두 Running 확인

> `kubectl apply` 성공은 완료 기준이 아니다.  
> CNI는 모든 관련 Pod가 Running / Ready일 때 완료다.

</details>

<br>

<details>
<summary><strong>ArgoCD CRD 크기 초과 오류</strong></summary>

**증상**
```
The CustomResourceDefinition "applicationsets.argoproj.io" is invalid:
metadata.annotations: Too long: must have at most 262144 bytes
```

**원인 분석**  
`kubectl apply`는 변경 사항을 `last-applied-configuration` annotation에 저장하는데  
ArgoCD CRD 크기가 262144 bytes 제한을 초과하여 client-side apply 실패

**해결**
```bash
kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml \
  --server-side
```

> 대형 CRD(ArgoCD, Istio 등)는 반드시 `--server-side` 옵션을 사용해야 한다.

</details>

<br>

<details>
<summary><strong>GitLab HTTPS 전환 후 Runner TLS 인증서 오류</strong></summary>

**증상**
```
tls: failed to verify certificate: x509: certificate relies on legacy Common Name field,
use SANs instead
```

**원인 분석**  
최신 Go TLS(1.15+)는 CN 기반 인증서를 신뢰하지 않으며 SAN이 반드시 포함되어야 한다.  
인증서 생성 시 `-addext "subjectAltName=..."` 옵션 없이 생성하여 SAN 누락

**해결**
```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/gitlab/ssl/gitlab.local.key \
  -out /etc/gitlab/ssl/gitlab.local.crt \
  -subj "/CN=192.168.0.112" \
  -addext "subjectAltName=IP:192.168.0.112"
```

> 자체 서명 인증서 생성 시 반드시 SAN을 포함해야 한다.  
> CN만으로는 현대 TLS 클라이언트(Go, Chrome 등)가 인증서를 신뢰하지 않는다.

</details>

<br>

<details>
<summary><strong>Helm upgrade 시 Endpoints 소유권 오류</strong></summary>

**증상**
```
Unable to continue with update: Endpoints "monitoring-kube-prometheus-kube-etcd"
exists and cannot be imported into the current release:
invalid ownership metadata; annotation validation error
```

**원인 분석**  
기존 Endpoints 리소스에 Helm 소유권 어노테이션이 없어  
Helm이 관리 불가 판단

**해결**
```bash
kubectl annotate endpoints monitoring-kube-prometheus-kube-etcd \
  -n kube-system \
  meta.helm.sh/release-name=monitoring \
  meta.helm.sh/release-namespace=monitoring \
  --overwrite
```

> Helm 외부에서 생성된 리소스는 Helm이 관리할 수 없다.  
> 소유권 어노테이션을 수동으로 추가하거나 리소스를 삭제 후 재생성해야 한다.

</details>

<br>

<details>
<summary><strong>Alertmanager null receiver 오류</strong></summary>

**증상**
```
sync failed: provision alertmanager configuration:
failed to initialize from secret: undefined receiver "null" used in route
```

**원인 분석**  
values.yaml에 `null` receiver 정의 없이  
Watchdog route에서 참조하여 오류 발생

**해결**
```yaml
receivers:
- name: 'null'
- name: 'slack-notifications'
  slack_configs:
  - ...
routes:
- matchers:
  - alertname = "Watchdog"
  receiver: "null"
```

> Alertmanager route에서 참조하는 모든 receiver는 반드시 정의되어야 한다.  
> Watchdog Alert는 null receiver로 라우팅하여 Slack 노이즈를 방지한다.

</details>

<br>

<details>
<summary><strong>Ansible Jinja2 템플릿과 Prometheus 변수 충돌</strong></summary>

**증상**
```
fatal: template error while templating string: unexpected char '$' at 1089
```

**원인 분석**  
Ansible의 `{{ }}` 문법이 Prometheus 알림 텍스트의 `{{ $labels.pod }}` 구문과 충돌

**해결**
```yaml
description: "Pod {% raw %}{{ $labels.pod }}{% endraw %} in namespace {% raw %}{{ $labels.namespace }}{% endraw %} is crash looping."
```

> Ansible 템플릿 내 `{{ }}`는 Jinja2가 먼저 처리한다.  
> Prometheus / Alertmanager 변수는 반드시 `{% raw %}` 태그로 보호해야 한다.

</details>

<br>

<details>
<summary><strong>Helm 배포 타임아웃</strong></summary>

**증상**
```
Error: UPGRADE FAILED: context deadline exceeded
```

**원인 분석**  
kube-prometheus-stack 초기 배포 시 이미지 Pull 포함  
기본 5분 타임아웃 초과

**해결**
```yaml
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --wait \
  --timeout 10m
```

> kube-prometheus-stack 초기 배포는 이미지 Pull로 5분 이상 소요될 수 있다.  
> 타임아웃 오류 시 실제 Pod 상태를 `kubectl get pods`로 직접 확인해야 한다.

</details>

---

## 4️⃣ 운영 원칙 (트러블슈팅에서 얻은 교훈)

| # | 원칙 |
|---|------|
| 1 | 네트워크부터 확인하고 Kubernetes를 의심하라 |
| 2 | 버전은 반드시 고정하라 |
| 3 | 런타임은 단일화하라 |
| 4 | `apply` 성공이 끝이 아니다 |
| 5 | Reset 전략을 항상 준비하라 |
| 6 | 대형 CRD는 반드시 `--server-side` 옵션을 사용하라 |
| 7 | 자체 서명 인증서는 반드시 SAN을 포함하라 |
| 8 | Helm 외부 리소스는 반드시 소유권 어노테이션을 확인하라 |
| 9 | Alertmanager route에서 참조하는 모든 receiver는 반드시 정의하라 |
| 10 | Ansible 템플릿에서 Prometheus 변수는 `{% raw %}` 태그로 보호하라 |


---
[◀ 이전 OS / 보안 정책](Security-Hardening) | 트러블슈팅 기록 | [다음 ▶ 장애 대응 절차서](Incident-Response)