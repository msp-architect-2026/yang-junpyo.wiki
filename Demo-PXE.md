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
- 2026-03-04 05:58:10 기준 정상 기동 중
- Status: `"Dispatching packets..."` — PXE Client 요청 처리 중

<img width="1060" alt="DHCP 서비스 상태 확인" src="https://github.com/user-attachments/assets/4a2d8bdc-39a8-42cc-bdbd-e686d894d095" />

<br><br>

<b>TFTP 서버 (tftp.socket) 상태 확인</b>
<br>

- `systemctl status tftp.socket` → `active (listening)` 확인
- 2026-03-04 05:58:09 기준 정상 기동 중
- UDP 69번 포트 수신 대기 중 (`[::]:69 Datagram`)

<img width="1033" alt="TFTP 서비스 상태 확인" src="https://github.com/user-attachments/assets/11a63520-200b-4346-99e5-d648c1215201" />

</details>