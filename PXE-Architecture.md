# PXE 기반 OS 자동 프로비저닝

<p align="center">
<img src="https://github.com/user-attachments/assets/52106ea1-1379-4e1c-bede-a03743ec8246" width="700" />
</p>

본 인프라는 PXE 네트워크 부팅을 활용하여 Rocky Linux 노드를 자동으로 설치하는 구조로 설계하였다.  
PXE 서버(192.168.0.101)를 중심으로 DHCP → TFTP → Kickstart → Repository 흐름을 통해 운영체제가 자동 설치된다.

---

## 1️⃣ PXE 서버 구성

| 구성 요소 | 역할 |
|-----------|------|
| DHCP Server | IP 주소 + PXE 부팅 정보 전달 |
| TFTP Server | 커널(vmlinuz) + initrd.img 전송 |
| FTP Repository | Rocky Linux 9.3 BaseOS / AppStream 제공 |
| Kickstart | 무인 OS 설치 자동화 설정 파일 |

---

## 2️⃣ PXE 동작 흐름
```
Client Boot → DHCP Request → PXE Boot 정보 전달 (next-server / pxelinux.0)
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

## 3️⃣ 컴포넌트 연결 구조
```
pxe-ansible (192.168.0.101)
   ├─ DHCP  → IP 할당 + next-server / pxelinux.0 전달
   ├─ TFTP  → pxelinux.0 / vmlinuz / initrd.img 전송
   ├─ FTP   → /var/ftp/pub/BaseOS / AppStream 제공
   └─ Kickstart → ftp://192.168.0.101/pub/rockypxe.ks
```

---

## 4️⃣ 상세 구성

<details>
<summary><strong>DHCP 서버 구성</strong></summary>

- PXE 네트워크: `192.168.0.0/24`
- PXE Server: `192.168.0.101`
- Bootloader: `pxelinux.0`
```
next-server 192.168.0.101;
filename "pxelinux.0";
```

</details>

<details>
<summary><strong>TFTP 서버 구성</strong></summary>
```
/var/lib/tftpboot
 ├── pxelinux.0
 ├── vmlinuz
 ├── initrd.img
 └── pxelinux.cfg
       └── default
```

</details>

<details>
<summary><strong>Kickstart 자동 설치</strong></summary>

- 디스크 파티션 자동 설정
- 네트워크 자동 구성
- 패키지 자동 설치
- root 계정 설정
```
ftp://192.168.0.101/pub/rockypxe.ks
```

</details>

<details>
<summary><strong>Rocky Linux Repository</strong></summary>
```
/var/ftp/pub
 ├── BaseOS
 └── AppStream
```

</details>

<details>
<summary><strong>설계 특징</strong></summary>

- Control / Worker / Storage 노드 동일 OS 템플릿 사용
- 노드 역할은 OS 설치 이후 Ansible에서 결정
- PXE 기반 재설치로 노드 복구 가능
- 동일 환경 재현 가능한 인프라 구축

</details>

---

> Ansible 자동화 → [Automation-Architecture](Automation-Architecture)