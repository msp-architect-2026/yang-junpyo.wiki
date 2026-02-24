📘 Automation-Control-Worker-Strategy
Control / Worker 자동 구성 전략
1️⃣ 설계 개요

본 자동화 구조는 Kubernetes 클러스터를
Control Plane과 Worker 역할로 명확히 분리하여 자동 구성하는 전략을 기반으로 설계되었다.

물리적 서버가 아닌 논리적 역할 단위(Control / Worker) 를 기준으로
클러스터 구성 흐름을 자동화한다.

2️⃣ 역할 기반 실행 전략

자동 구성은 다음 원칙을 따른다.

Control Plane과 Worker는 별도의 Playbook으로 분리 실행

Control Plane이 선행 구성된 후 Worker가 Join 수행

Inventory 그룹 기반으로 자동 역할 매핑

재실행 시 중복 Join 또는 충돌 방지

Control → Worker 순차 실행이 기본 전략이다.

3️⃣ Control Plane 자동 구성 전략

Control Plane은 클러스터의 초기화를 담당한다.

🔹 주요 자동화 단계

kubeadm init 수행

API Server Advertise Address 설정

Pod Network CIDR 명시

admin.conf 구성

Join Token 생성

Control Plane은 Worker가 클러스터에 참여할 수 있는
기준 상태(Base Cluster State) 를 생성한다.

4️⃣ Worker 자동 Join 전략

Worker는 Control Plane 구성 완료 이후 자동 Join된다.

🔹 Join 자동화 흐름

현재 노드 Ready 상태 확인

이미 Ready 상태이면 Join 생략

Ready 상태가 아니면 kubeadm reset 수행

CNI 설정 정리

kubelet 재시작

Control Plane에서 동적 Join 명령 생성

kubeadm join 수행

Ready 상태가 될 때까지 대기

🔹 핵심 설계 특징

delegate_to를 활용하여 Control Plane에서 Join 명령 생성

run_once로 단일 토큰 생성 보장

Ready 상태 기반 조건 분기 처리

재실행 시 중복 Join 방지

Join 실패 시 자동 재정렬(reset → 재시도) 구조

5️⃣ 확장 전략

Worker 노드 확장은 Inventory에 노드를 추가하는 방식으로 수행된다.

새로운 Worker 추가

Playbook 재실행

자동 Join 처리

별도의 수동 Join 작업 없이 확장 가능하도록 설계되었다.

6️⃣ 재실행 및 안정성 전략

Control / Worker 구성은 다음을 고려하여 설계되었다.

이미 구성된 노드는 재구성하지 않음

Join 충돌 시 자동 reset 처리

CNI 설정 정리 후 재시도

Ready 상태 검증 기반 완료 처리

이를 통해 자동화 실행은 반복 수행 가능하며,
클러스터 상태와 동기화되는 구조를 유지한다.

7️⃣ 설계 구조의 특징

Control과 Worker 역할의 명확한 분리

순차 실행 기반 안정적 클러스터 구성

동적 Join 명령 생성 전략 적용

재실행 안전성 확보

Worker 확장 시 구조 변경 불필요