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

PXE Network Boot 환경에서 DHCP 서버와 TFTP 서버는 다음 기능을 수행한다.

<b>DHCP 서버 기능</b>

• PXE Client에 IP 주소 자동 할당  
• PXE Boot Server 주소 전달  
• PXE Boot 파일(pxlinux.0) 위치 전달  
• PXE Client 네트워크 부팅 초기 단계 처리  

<img width="1060" height="425" alt="스크린샷 2026-03-06 114537" src="https://github.com/user-attachments/assets/4a2d8bdc-39a8-42cc-bdbd-e686d894d095" />


<br>

<b>TFTP 서버 기능</b>

• PXE Boot Loader(pxelinux.0) 전달  
• PXE Boot 모듈(ldlinux.c32) 전달  
• Linux Kernel(vmlinuz) 전달  
• Initial RAM Disk(initrd.img) 전달  
• PXE Boot 설정 파일(pxelinux.cfg) 제공  

<img width="1033" height="318" alt="image" src="https://github.com/user-attachments/assets/11a63520-200b-4346-99e5-d648c1215201" />


<br>

DHCP와 TFTP 서비스는 PXE 부팅 과정에서 네트워크 기반 OS 설치를 위한 초기 부팅 환경을 제공한다.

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