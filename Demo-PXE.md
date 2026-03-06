<details>
<summary>🎬 PXE 부팅부터 OS 설치 완료 및 접속까지 전체 영상</summary>

<br>

본 영상은 PXE Network Boot를 이용하여 Rocky Linux 9.3이 자동 설치되는 과정을 기록한 데모이다.  
VM 전원 인가 후 PXE 부팅이 시작되며, 설치 과정이 자동으로 진행된 뒤 최종적으로 로그인 화면까지 정상적으로 부팅되는 흐름을 확인하였다.

<b>확인된 동작 흐름</b>

1. VM 전원 인가 후 PXE Network Boot 시작
2. DHCP 서버를 통해 PXE Client IP 할당
3. TFTP 서버에서 PXE Boot Loader 로드
4. Rocky Linux 설치 진행
5. 설치 완료 후 시스템 자동 재부팅
6. Rocky Linux 정상 부팅 및 로그인 화면 확인

<b>확인 목적</b>

• PXE 기반 OS 자동 설치 동작 검증  
• Rocky Linux 설치 완료 및 정상 부팅 여부 확인  

[test02 - VMware Workstation 2026-03-06 10-41-11.zip](https://github.com/user-attachments/files/25784098/test02.-.VMware.Workstation.2026-03-06.10-41-11.zip)

</details>


<details>
<summary>📡 DHCP / TFTP 서비스 동작 확인</summary>

<br>

PXE 부팅을 위해 사용되는 DHCP 및 TFTP 서비스의 동작 상태를 확인한다.

<b>DHCP 서버 역할</b>

• PXE Client에 IP 주소 자동 할당  
• PXE Boot Server 정보 전달  

<b>TFTP 서버 역할</b>

• PXE Boot Loader 전달  
• Kernel 및 initrd 파일 전달  

해당 서비스가 정상 동작할 경우 PXE Client는 네트워크를 통해 OS 설치 과정을 시작할 수 있다.

</details>


<details>
<summary>📄 Kickstart 자동 설치 스크립트 확인</summary>

<br>

Kickstart는 Rocky Linux 자동 설치를 위한 무인 설치 스크립트이다.  
PXE Boot 과정에서 Kickstart 파일을 호출하여 OS 설치 과정을 자동으로 진행한다.

<b>Kickstart 자동 구성 항목</b>

• 디스크 파티셔닝 자동 설정  
• 네트워크 설정 자동 적용  
• 패키지 설치 자동 수행  
• 시스템 기본 설정 적용  

Kickstart 스크립트를 통해 Rocky Linux 설치 과정이 수동 입력 없이 자동으로 진행된다.

</details>