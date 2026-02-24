📘 Automation-Control-Worker-Strategy
Control / Worker 자동 구성 전략
1️⃣ 설계 개요

본 자동화 구조는 Kubernetes 클러스터를
Control Plane과 Worker 역할로 명확히 분리하여 자동 구성하는 전략을 기반으로 설계되었다.

구성 흐름은 항상 Control → Worker 순차 실행을 기준으로 한다.

2️⃣ 전체 구성 흐름

클러스터 자동화는 다음 순서를 따른다.

Control Plane 초기화

클러스터 기준 상태 생성

Join 명령 생성

Worker 노드 자동 Join

Ready 상태 검증

Control Plane이 기준 상태를 먼저 생성하고,
Worker는 해당 기준 상태에 참여하는 구조로 설계된다.

3️⃣ Control Plane 자동 구성 전략

Control Plane은 클러스터의 기준 상태(Base Cluster State)를 생성한다.

주요 구성 단계

컨테이너 런타임 설치

Kubernetes 패키지 설치

kubeadm init 수행

API Server advertise address 설정

Pod Network CIDR 설정

Join Token 생성

CNI 적용

설계 특징

Join Token은 Control Plane에서만 생성

Worker는 독립적으로 토큰을 생성하지 않음

CNI는 Control 초기화 이후 적용

재실행 시 이미 초기화된 상태는 유지

4️⃣ Worker 자동 Join 전략

Worker는 Control Plane 구성 완료 이후 자동으로 Join된다.

자동 Join 흐름

Control Plane에서 현재 Node 상태 확인

Ready 상태이면 Join 생략

Ready 상태가 아니면 reset 수행

CNI 설정 정리

kubelet 재시작

Control Plane에서 Join 명령 생성

Join 수행

Ready 상태가 될 때까지 대기

설계 특징

Ready 상태 기반 조건 분기

중복 Join 방지

Join 실패 시 reset 후 재시도

Control Plane에서 Join 명령을 생성하여 일관성 유지

5️⃣ 확장 전략

Worker 확장은 Inventory에 노드를 추가하는 방식으로 수행된다.

신규 Worker 추가

Worker Playbook 재실행

자동 Join 처리

수동 Join 명령 입력 없이 확장 가능하도록 설계되었다.

6️⃣ 재실행 및 안정성 전략

자동 구성은 반복 실행을 전제로 설계되었다.

이미 Ready 상태인 노드는 변경하지 않음

Join 충돌 시 reset 수행

CNI 설정 정리 후 재시도

Ready 상태 검증 기반 완료 처리

이를 통해 자동화는 항상 클러스터 상태와 동기화된다.