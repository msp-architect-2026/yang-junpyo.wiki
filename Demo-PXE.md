<details>
<summary>🎬 PXE 부팅부터 OS 설치 완료 및 접속까지 전체 영상</summary>

PXE 기반 자동 OS 프로비저닝이 실제로 동작하는 전체 과정을 확인하는 데모 영상이다.  
VM 전원을 켜는 것만으로 Rocky Linux 9.3 설치가 자동으로 진행되고 로그인 화면까지 도달하는 것을 확인할 수 있다.

<b>PXE 자동 설치 흐름</b>

VM Boot  
→ DHCP 서버에서 IP 자동 할당  
→ TFTP 서버에서 PXE Boot Loader 및 Kernel 다운로드  
→ Kickstart 스크립트 실행  
→ 디스크 파티셔닝 / 네트워크 / 패키지 설치 자동 진행  
→ Rocky Linux 설치 완료 후 자동 재부팅  
→ 시스템 부팅 및 로그인 화면 확인

<b>자동화 핵심</b>

• PXE Network Boot 기반 OS 자동 설치  
• Kickstart 기반 무인 설치  
• 디스크 / 네트워크 / 패키지 설정 자동 구성  
• 설치 완료 후 자동 재부팅

[test02 - VMware Workstation 2026-03-06 10-41-11.zip](https://github.com/user-attachments/files/25784098/test02.-.VMware.Workstation.2026-03-06.10-41-11.zip)

</details>

<details>
<summary>📡 DHCP / TFTP 서비스 동작 확인</summary>

</details>

<details>
<summary>📄 Kickstart 자동 설치 스크립트 확인</summary>

</details>