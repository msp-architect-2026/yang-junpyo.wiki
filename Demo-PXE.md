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

PXE Network Boot 환경에서 DHCP 서버와 TFTP 서버는 클라이언트의 초기 부팅 요청을 처리하며, OS 설치를 위한 네트워크 부팅 환경을 제공한다.

<br><br>

<b>DHCP 서버 역할</b>
<br>

- PXE Client에 IP 주소 자동 할당
- PXE Boot Server 주소 및 Boot 파일(`pxelinux.0`) 경로 전달

<img width="1060" alt="DHCP 서비스 동작 확인" src="https://github.com/user-attachments/assets/4a2d8bdc-39a8-42cc-bdbd-e686d894d095" />

<br><br>

<b>TFTP 서버 역할</b>
<br>

- PXE Boot Loader(`pxelinux.0`), 모듈(`ldlinux.c32`) 전달
- Linux Kernel(`vmlinuz`) 및 Initial RAM Disk(`initrd.img`) 전달
- PXE Boot 설정 파일(`pxelinux.cfg`) 제공

<img width="1033" alt="TFTP 서비스 동작 확인" src="https://github.com/user-attachments/assets/11a63520-200b-4346-99e5-d648c1215201" />

</details>