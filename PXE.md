<details>
<summary>🎬 PXE 부팅부터 OS 설치 완료 및 접속까지 전체 영상</summary>
<br>

VM 전원 인가 후 PXE Network Boot가 시작되며, Kickstart 스크립트에 의해 Rocky Linux 9.3 설치가 자동으로 진행된다.
설치 완료 후 자동 재부팅되어 로그인 화면까지 도달하는 전체 흐름을 기록한 데모 영상이다.

<br><br>

<b>자동화 흐름</b>
<br>

1. VM 전원 인가 → PXE Network Boot 시작
2. DHCP 서버 → PXE Client IP 할당 및 Boot 파일 경로 전달
3. TFTP 서버 → Boot Loader / Kernel / initrd 전달
4. Kickstart 스크립트 → Rocky Linux 9.3 무인 자동 설치
5. 설치 완료 → 시스템 자동 재부팅
6. Rocky Linux 정상 부팅 및 로그인 화면 확인

<br>

[test02 - VMware Workstation 2026-03-06 10-41-11.zip](https://github.com/user-attachments/files/25784098/test02.-.VMware.Workstation.2026-03-06.10-41-11.zip)

</details>

---

<details>
<summary>📡 DHCP / TFTP 서비스 동작 확인</summary>
<br>

PXE 부팅 환경 구성에 필요한 DHCP 서버와 TFTP 서버의 정상 동작 여부를 `systemctl status` 명령어로 확인하였다.

<br><br>

<b>DHCP 서버 (dhcpd) 상태 확인</b>
<br>

- `systemctl status dhcpd` → `active (running)` 확인
  > PXE Client에 IP 주소 및 Boot 파일 경로 전달 → 클라이언트가 네트워크 부팅 시작 가능
- 2026-03-04 05:58:10 기준 정상 기동 중
- Status: `"Dispatching packets..."` — PXE Client 요청 처리 중

<img width="1060" alt="DHCP 서비스 상태 확인" src="https://github.com/user-attachments/assets/4a2d8bdc-39a8-42cc-bdbd-e686d894d095" />

<br><br>

<b>TFTP 서버 (tftp.socket) 상태 확인</b>
<br>

- `systemctl status tftp.socket` → `active (listening)` 확인
  > Boot Loader / Kernel / initrd 파일 전달 → 클라이언트가 OS 설치 진행 가능
- 2026-03-04 05:58:09 기준 정상 기동 중
- UDP 69번 포트 수신 대기 중 (`[::]:69 Datagram`)

<img width="1033" alt="TFTP 서비스 상태 확인" src="https://github.com/user-attachments/assets/11a63520-200b-4346-99e5-d648c1215201" />

</details>

---

<details>
<summary>📄 Kickstart 자동 설치 스크립트 확인</summary>
<br>

Kickstart 스크립트(`rockypxe.ks`)는 PXE 부팅 시 FTP 서버(`ftp://192.168.0.101/pub`)에서 자동으로 호출되며,
Rocky Linux 9.3 설치부터 초기 운영 환경 구성까지 수동 입력 없이 자동으로 처리한다.

<br><br>

<b>Kickstart 스크립트 자동화 항목</b>
<br>

| 항목 | 설정 값 |
|------|---------|
| 설치 소스 | `ftp://192.168.0.101/pub` |
| 언어 / 키보드 | `ko_KR.UTF-8` / `kr` |
| 네트워크 | `ens160` DHCP 자동 할당 |
| 시간대 | `Asia/Seoul` |
| 디스크 파티셔닝 | `autopart` 자동 파티셔닝 |
| 패키지 | `minimal-environment` |
| 설치 완료 후 | 자동 재부팅 (`reboot`) |

<br>

<b>%post 스크립트 자동화 항목</b>
<br>

- **SSH 보안 정책 적용**
  > root SSH 차단, 비밀번호 인증 차단 → 공개키 인증만 허용하여 보안 강화

- **방화벽 비활성화**
  > `firewalld` 비활성화 → Kubernetes API 서버 간 통신 차단 방지

- **SELinux Permissive 설정**
  > SELinux 완화 모드 적용 → Kubernetes 초기 구성 시 정책 충돌 방지

- **운영 관리 계정 생성**
  > `yangpyo` 계정 생성 및 `wheel` 그룹 등록 → sudo 권한 자동 부여

- **SSH ED25519 키 자동 등록**
  > `pxe-ansible` 서버 공개키 자동 주입 → 설치 완료 즉시 패스워드 없이 SSH 접속 가능

- **SSH 서비스 재시작**
  > 위 보안 설정 즉시 반영

<br>

<b>설치 완료 후 자동 적용 결과 확인</b>
<br>

- **디스크 파티셔닝 자동 적용 확인** (`lsblk`)
  > `autopart` 설정에 의해 디스크가 자동 파티셔닝되어 적용된 결과 확인

<img width="1108" height="332" alt="스크린샷 2026-03-06 120150" src="https://github.com/user-attachments/assets/30be3c00-e34f-4188-a673-e22d927d9b1d" />

<br><br>

- **운영 계정 및 wheel 그룹 자동 생성 확인** (`id yangpyo`)
  > `yangpyo` 계정이 생성되고 `wheel` 그룹에 자동 등록된 결과 확인

<img width="600" alt="image" src="https://github.com/user-attachments/assets/c5de4b19-fcdf-4935-9557-eb2268ee9535" />

<br><br>

- **SELinux Permissive 자동 설정 확인** (`cat /etc/selinux/config`)
  > `SELINUX=permissive` 로 자동 설정된 결과 확인

<img width="600" alt="image" src="https://github.com/user-attachments/assets/618c34ea-81a5-428e-a94b-c2f429844d90" />

<br><br>

- **SSH 공개키 자동 등록 확인** (`cat /home/yangpyo/.ssh/authorized_keys`)
  > `pxe-ansible` 서버의 ED25519 공개키가 자동 주입된 결과 확인

<img width="600" alt="image" src="https://github.com/user-attachments/assets/08ddf806-b6ff-4848-8c73-63e944471785" />

<br><br>

- **방화벽 비활성화 확인** (`systemctl status firewalld`)
  > `firewalld` 가 비활성화된 결과 확인

<img width="600" alt="image" src="https://github.com/user-attachments/assets/d2405c23-e36f-4cbf-9a70-14c030314cc6" />

</details>