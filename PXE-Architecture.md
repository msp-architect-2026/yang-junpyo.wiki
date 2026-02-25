🖥️ PXE 기반 OS 자동 프로비저닝 아키텍처

본 아키텍처는 Kubernetes 클러스터 구축의 출발점이 되는
Provisioning Layer (OS 자동 설치 계층) 를 담당한다.

단순 OS 설치 자동화가 아니라,
이후 Ansible 자동화 및 Kubernetes 클러스터 형성을 위한
표준화된 노드 환경을 반복 생성하기 위한 기반 설계이다.

본 구조는 인프라 생명주기 중
Provisioning → Automation → Cluster Formation
의 첫 단계로 정의된다.

1️⃣ 설계 목적

수동 OS 설치 과정 제거

동일 환경의 노드 반복 생성

설치 단계 표준화

자동화 기반 재현성 확보

Ansible 자동 구성 단계와 자연스러운 연계

PXE 자동 설치는 전체 자동화 구조의 재현성(Repeatability) 을 보장하는 핵심 요소이다.

2️⃣ 네트워크 및 서버 구성
🔹 PXE-ANSIBLE 서버

IP: 192.168.0.101

PXE 서버와 Ansible 자동화 서버를 통합 구성하였다.

🔹 Kubernetes 노드 대역

192.168.0.0/24

🔹 Pod CIDR

10.244.0.0/16
(물리망과 충돌 방지 목적)

3️⃣ 구성 요소 및 역할
📦 DHCP Server

노드에 IP 주소 할당

Boot 파일 위치 정보 제공

📦 TFTP Server

pxelinux.0 제공

vmlinuz, initrd.img 전달

📦 FTP Server

Rocky Linux ISO 이미지 제공

📦 Kickstart 파일

무인 자동 설치 스크립트

네트워크 설정 자동 구성

기본 패키지 자동 설치

SSH 및 기본 환경 구성

4️⃣ PXE Boot 동작 흐름

노드 전원 인가 및 PXE Boot 수행

DHCP 서버에서 IP 및 Boot 정보 수신

TFTP 서버에서 Boot Loader 및 커널 로드

Kickstart 파일 경로 전달

FTP 서버에서 OS 이미지 다운로드

무인 자동 설치 수행

설치 완료 후 재부팅

Ansible 자동화 단계로 전환

5️⃣ Boot Chain 설계 구조

PXE 부팅은 단일 서비스가 아닌 체인 구조로 동작한다.

노드
→ DHCP
→ TFTP
→ Kickstart
→ FTP ISO
→ OS 설치 완료

각 단계가 정상 동작해야 다음 단계로 진행된다.

이 구조는 이후 장애 분석 시 문제 지점을 계층별로 분리하여 판단할 수 있도록 설계되었다.

6️⃣ 실패 및 예외 상황 고려

PXE 계층에서 발생 가능한 문제는 다음과 같다.

DHCP 응답 실패

Boot 파일 경로 오류

Kickstart 파일 접근 실패

ISO 다운로드 실패

네트워크 구성 오류

Provisioning 단계의 문제는
Cluster 계층과 분리하여 독립적으로 분석하도록 설계하였다.

7️⃣ Ansible 자동화와의 연계 전략

PXE 계층의 역할은 OS 설치 완료까지이며,
클러스터 구성은 수행하지 않는다.

설치 완료 후 노드는 다음 조건을 만족한다:

네트워크 구성 완료

SSH 접근 가능

기본 패키지 설치 완료

이 상태를 기준으로
Ansible Configuration Layer가 실행된다.

즉, PXE는 자동화의 시작점이며
Ansible은 구성 자동화의 실행 계층이다.

8️⃣ 설계 특징 및 의의

수동 설치 제거로 구축 시간 단축

동일한 OS 환경 반복 생성 가능

Kubernetes 구성 전 표준 환경 확보

재설치 및 초기화 대응 가능

운영형 자동화 플랫폼의 기반 계층 확보

Provisioning 단계가 표준화되지 않으면
이후 Automation 및 Cluster 계층의 재현성과 안정성은 보장될 수 없다.

따라서 본 아키텍처는
Infrastructure Automation Platform의 기반 계층으로 정의된다.