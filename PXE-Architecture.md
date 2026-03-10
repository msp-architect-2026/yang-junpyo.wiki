# PXE 기반 OS 자동 프로비저닝

본 인프라는 PXE 네트워크 부팅을 활용하여 Rocky Linux 노드를 자동으로 설치하는 구조로 설계하였다.  
PXE 서버(192.168.0.101)를 중심으로 DHCP → TFTP → Kickstart → Repository 흐름을 통해 운영체제가 자동 설치된다.

---

<img src="https://github.com/user-attachments/assets/52106ea1-1379-4e1c-bede-a03743ec8246" width="700" />

---

## PXE 동작 흐름
```
Client Boot
   │
   ▼
DHCP Request
   │
   ▼
PXE Boot 정보 전달 (next-server / pxelinux.0)
   │
   ▼
TFTP Server (pxelinux.0 / vmlinuz / initrd.img)
   │
   ▼
Kickstart 파일 로드 (ftp://192.168.0.101/pub/rockypxe.ks)
   │
   ▼
Rocky Linux Repository (BaseOS / AppStream)
   │
   ▼
OS 자동 설치 완료 ✅
```

---

## PXE 서버 구성

| 구성 요소 | 역할 |
|-----------|------|
| DHCP Server | IP 주소 + PXE 부팅 정보 전달 |
| TFTP Server | 커널(vmlinuz) + initrd.img 전송 |
| FTP Repository | Rocky Linux 9.3 BaseOS / AppStream 제공 |
| Kickstart | 무인 OS 설치 자동화 설정 파일 |

---

<details>
<summary><strong>1️⃣ DHCP 서버 구성</strong></summary>

DHCP 서버는 PXE 클라이언트에게 IP 주소와 부팅 정보를 전달한다.

- PXE 네트워크: `192.168.0.0/24`
- PXE Server: `192.168.0.101`
- Bootloader: `pxelinux.0`
```
next-server 192.168.0.101;
filename "pxelinux.0";
```

</details>

<details>
<summary><strong>2️⃣ TFTP 서버 구성</strong></summary>

TFTP 서버는 PXE 부팅에 필요한 커널과 초기 RAM 디스크를 전달한다.
```
/var/lib/tftpboot
 ├── pxelinux.0
 ├── vmlinuz
 ├── initrd.img
 └── pxelinux.cfg
       └── default
```

`pxelinux.cfg/default` 파일을 통해 PXE 부팅 메뉴 및 설치 커널 옵션을 정의한다.

</details>

<details>
<summary><strong>3️⃣ Kickstart 자동 설치</strong></summary>

Kickstart는 OS 설치 과정을 자동화하는 설정 파일이다.

- 디스크 파티션 자동 설정
- 네트워크 자동 구성
- 패키지 자동 설치
- root 계정 설정
```
ftp://192.168.0.101/pub/rockypxe.ks
```

</details>

<details>
<summary><strong>4️⃣ Rocky Linux Repository</strong></summary>

OS 설치를 위해 Rocky Linux 패키지 저장소를 FTP 서버로 제공한다.
```
/var/ftp/pub
 ├── BaseOS
 └── AppStream
```

- Rocky Linux 9.3 BaseOS
- Rocky Linux 9.3 AppStream

</details>

<details>
<summary><strong>5️⃣ 설계 특징</strong></summary>

- Control / Worker / Storage 노드 동일 OS 템플릿 사용
- 노드 역할은 OS 설치 이후 Ansible에서 결정
- PXE 기반 재설치로 노드 복구 가능
- 동일 환경 재현 가능한 인프라 구축

</details>

---

> Ansible 자동화 → [Automation-Architecture](Automation-Architecture)