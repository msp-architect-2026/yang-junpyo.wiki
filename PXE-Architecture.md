# PXE 기반 자동 프로비저닝

---

## 1️⃣ 개요

PXE(Preboot Execution Environment)는 네트워크를 통해 OS를 자동으로 설치하는 기술이다.  
VM 전원을 켜는 순간 DHCP → TFTP → Kickstart 순서로 자동 실행되며  
ISO 마운트나 설치 화면 조작 없이 Rocky Linux 9.3이 완전 자동으로 설치된다.

이 프로젝트에서 PXE 서버(192.168.0.101)는 DHCP / TFTP / FTP / Kickstart를 단일 노드에서 통합 제공한다.  
노드가 몇 대든 전원만 켜면 동일한 환경이 자동으로 구성된다.

> PXE는 이 플랫폼 자동화의 시작점이다.  
> Ansible이 실행되기 전, 노드가 존재해야 한다. 그 노드를 만드는 것이 PXE다.

---

## 2️⃣ 아키텍처

<p align="center"><img width="700" src="https://github.com/user-attachments/assets/52106ea1-1379-4e1c-bede-a03743ec8246" /></p>

---

## 3️⃣ 구성 요소

| 구성 요소 | 역할 | 상세 |
|-----------|------|------|
| DHCP Server | PXE 클라이언트에 IP + 부팅 정보 전달 | next-server / pxelinux.0 전달 |
| TFTP Server | 부팅에 필요한 커널 및 initrd 전송 | pxelinux.0 / vmlinuz / initrd.img |
| Kickstart | OS 설치 과정 완전 자동화 | 파티션 / 네트워크 / 패키지 / 계정 설정 |
| FTP Repository | Rocky Linux 패키지 저장소 제공 | BaseOS / AppStream / Kickstart 파일 |

---

## 4️⃣ 동작 흐름
```
VM 전원 ON
   │  DHCP Broadcast
   ▼
DHCP Server (192.168.0.101)
   │  IP 할당 (192.168.0.105~220)
   │  next-server / pxelinux.0 전달
   ▼
TFTP Server (192.168.0.101)
   │  pxelinux.0 / vmlinuz / initrd.img 전송
   ▼
Kickstart 파일 로드
   │  ftp://192.168.0.101/pub/rockypxe.ks
   ▼
Rocky Linux Repository
   │  BaseOS / AppStream 패키지 설치
   ▼
OS 자동 설치 완료 → 재부팅
   │
   ▼
SSH 접속 가능 ✅ → Ansible 단계로 진입
```

---

아래는 각 구성 요소의 상세 설정이다.

<details>
<summary><strong>DHCP 서버 구성</strong></summary>

DHCP 서버는 PXE 부팅의 첫 번째 관문이다.  
VM이 전원을 켜는 순간 네트워크로 DHCP 브로드캐스트를 보내고,  
DHCP 서버가 응답하지 않으면 PXE 부팅 자체가 시작되지 않는다.

일반 DHCP와 다른 점은 `next-server`와 `filename` 옵션이다.  
이 두 옵션이 있어야 클라이언트가 **"어느 서버에서 어떤 파일로 부팅할지"** 를 알 수 있다.

**주요 설정**

| 항목 | 값 | 의미 |
|------|----|------|
| PXE 네트워크 | 192.168.0.0/24 | PXE 부팅 대상 네트워크 |
| IP 할당 범위 | 192.168.0.105 ~ 220 | PXE 클라이언트 IP 범위 |
| next-server | 192.168.0.101 | TFTP 서버 위치 |
| filename | pxelinux.0 | 클라이언트가 받아올 Bootloader |
| DNS | 8.8.8.8 | 외부 DNS |
| routers | 미설정 | PXE망은 게이트웨이 불필요 |
```bash
# /etc/dhcp/dhcpd.conf
default-lease-time 600;
max-lease-time 7200;
authoritative;

subnet 192.168.0.0 netmask 255.255.255.0 {
    range 192.168.0.105 192.168.0.220;
    option subnet-mask 255.255.255.0;
    option domain-name-servers 8.8.8.8;
    next-server 192.168.0.101;
    filename "pxelinux.0";
}
```

> `option routers`를 의도적으로 제거했다.  
> PXE 내부망에서 게이트웨이를 지정하면 외부 트래픽이 PXE 서버로 향해 통신 오류가 발생한다.

**운영 관점**  
DHCP 서버가 다운되면 신규 노드 PXE 부팅이 불가능하다.  
pxe-ansible 서버(192.168.0.101)에 DHCP / TFTP / FTP가 통합 구성되어 있어  
단일 서버만 정상이면 전체 노드 자동 설치가 가능한 구조다.

</details>
<br>
<details>
<summary><strong>TFTP 서버 구성</strong></summary>

TFTP 서버는 PXE 부팅에 필요한 커널과 초기 RAM 디스크를 클라이언트에 전송한다.  
DHCP에서 `next-server`로 TFTP 서버 주소를 받은 클라이언트는  
TFTP에 접속해 `pxelinux.0`을 받아 실행하고, 이후 커널과 initrd를 로드한다.

`pxelinux.cfg/default` 파일이 핵심이다.  
이 파일에 커널 옵션과 Kickstart 파일 경로가 정의되어 있어  
클라이언트가 어떤 OS를 어떤 설정으로 설치할지 결정된다.

**디렉토리 구조**
```
/var/lib/tftpboot
 ├── pxelinux.0        ← Bootloader
 ├── vmlinuz           ← 커널 이미지
 ├── initrd.img        ← 초기 RAM 디스크
 └── pxelinux.cfg
       └── default     ← 부팅 메뉴 및 커널 옵션 정의
```

**pxelinux.cfg/default**
```
DEFAULT Rocky9_4gl_PXE
LABEL Rocky9_4gl_PXE
  kernel vmlinuz
  APPEND initrd=initrd.img inst.repo=ftp://192.168.0.101/pub inst.ks=ftp://192.168.0.101/pub/rockypxe.ks
```

- `inst.repo` — Rocky Linux 패키지 저장소 위치 지정
- `inst.ks` — Kickstart 파일 경로 지정 → 무인 설치 자동 실행

**운영 관점**  
`pxelinux.cfg/default` 파일 하나만 수정하면 전체 노드의 설치 방식을 일괄 변경할 수 있다.  
노드별로 다른 설정이 필요한 경우 MAC 주소 기반으로 개별 파일을 분리할 수도 있다.

</details>
<br>
<details>
<summary><strong>Kickstart 자동 설치</strong></summary>

Kickstart는 OS 설치 과정 전체를 자동화하는 설정 파일이다.  
TFTP의 `pxelinux.cfg/default`에서 `inst.ks` 옵션으로 호출되며  
설치 화면 조작 없이 파티션 / 네트워크 / 패키지 / 보안 설정까지 자동 적용된다.

이 프로젝트의 Kickstart는 단순 OS 설치를 넘어  
**설치 직후 Ansible이 바로 접속 가능한 상태**까지 자동으로 구성한다.

**설치 자동화 항목**

| 항목 | 설정 값 | 비고 |
|------|---------|------|
| 설치 소스 | ftp://192.168.0.101/pub | PXE 서버 FTP |
| 언어 / 키보드 | ko_KR.UTF-8 / kr | — |
| 네트워크 | DHCP / ens160 | PXE 내부망 |
| 시간대 | Asia/Seoul | — |
| 디스크 | autopart | 자동 파티션 |
| 패키지 | @^minimal-environment | 최소 환경 |

**%post — 설치 후 자동 실행 항목**

| 순서 | 작업 | 내용 |
|------|------|------|
| 1 | SSH 보안 정책 적용 | PermitRootLogin no / PasswordAuthentication no |
| 2 | 방화벽 비활성화 | firewalld disable (K8s API 통신 차단 방지) |
| 3 | SELinux Permissive | Kubernetes 구성 편의 |
| 4 | 운영 계정 생성 | yangpyo / wheel 그룹 |
| 5 | SSH 키 자동 등록 | ED25519 공개키 authorized_keys 등록 |
| 6 | SELinux 라벨 복구 | restorecon -Rv (SSH 키 로그인 필수) |
| 7 | SSH 서비스 재시작 | sshd restart |

**운영 관점**  
`%post` 블록 덕분에 OS 설치가 완료되는 순간  
Ansible이 SSH 키 기반으로 바로 접속 가능한 상태가 된다.  
별도의 수동 계정 설정이나 SSH 키 등록 없이  
PXE 설치 완료 → Ansible 실행으로 바로 이어지는 완전 자동화 흐름이 완성된다.

</details>
<br>
<details>
<summary><strong>Rocky Linux Repository</strong></summary>

FTP 서버로 Rocky Linux 9.3 패키지 저장소를 제공한다.  
Kickstart의 `url --url=ftp://192.168.0.101/pub` 옵션으로 참조되며  
외부 인터넷 없이 내부 FTP에서 패키지를 설치할 수 있다.

**디렉토리 구조**
```
/var/ftp/pub
 ├── BaseOS       ← 핵심 패키지 (커널, systemd 등)
 ├── AppStream    ← 추가 패키지 (개발 도구, 런타임 등)
 ├── EFI          ← EFI 부팅 관련 파일
 ├── images       ← 설치 이미지
 ├── isolinux     ← 부팅 관련 파일
 ├── media.repo   ← 저장소 메타데이터
 └── rockypxe.ks  ← Kickstart 파일
```

**운영 관점**  
외부 인터넷 연결 없이 내부 FTP만으로 OS 설치가 완결된다.  
온프레미스 폐쇄망 환경에서도 동일하게 동작하는 구조다.  
Rocky Linux 버전을 변경해야 할 경우 FTP 저장소만 교체하면  
전체 노드에 새 버전이 자동 적용된다.

</details>

---

## 5️⃣ 운영 활용

- 노드 장애 시 VM 전원 ON만으로 OS 재설치 → Ansible 재실행으로 클러스터 복구
- 테스트 환경 초기화 시 PXE 재부팅으로 동일 환경 즉시 재현
- 신규 노드 투입 시 inventory 추가 + VM 전원 ON으로 자동 구성 완료
- 폐쇄망 환경에서도 내부 FTP 저장소로 완전 자동 설치 가능

---

## 6️⃣ 해결한 문제

| 문제 | 기존 방식 | PXE 도입 후 |
|------|-----------|-------------|
| OS 설치 시간 | 노드당 30분~1시간 수동 설치 | 5~7분 자동 설치 |
| 환경 불일치 | 설치마다 결과가 달라짐 | Kickstart로 항상 동일한 결과 |
| Ansible 접속 준비 | SSH 키 수동 등록 필요 | %post에서 자동 등록 |
| 다수 노드 동시 설치 | 1대씩 순차 수동 설치 | 전체 노드 동시 PXE 부팅 가능 |
| 노드 복구 시간 | OS 재설치부터 수작업 반복 | VM 전원 ON → 자동 복구 |

---

> 📹 실제 동작 증빙 → [Verification](Verification)

---
[◀ 이전 운영 시나리오](Operation-Scenario) | PXE 기반 자동 프로비저닝 | [다음 ▶ Ansible 자동화](Automation-Architecture)