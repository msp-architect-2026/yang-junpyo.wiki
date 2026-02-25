# PXE 기반 OS 자동 프로비저닝 아키텍처

![PXE Architecture](images/pxe-os-provisioning-architecture.png)

## 목적

모든 노드(Control / Worker / Storage)를 동일 Kickstart 템플릿 기반
무인 자동 설치 구조로 표준화한다.  
노드 역할은 OS 설치 이후 Ansible 단계에서 결정된다.

## PXE 서버 구성 (bootstrap: 192.168.0.101)

- DHCP – IP 할당 및 PXE Boot 정보 전달  
  `/etc/dhcp/dhcpd.conf`

- TFTP – Bootloader, Kernel 제공  
  `/var/lib/tftpboot`

- FTP – Rocky 9 Repository 및 Kickstart 제공  
  `/var/ftp/pub/rockypxe.ks`

## 설치 흐름

1. VM PXE Boot 활성화  
2. DHCP 응답 수신  
3. TFTP에서 Bootloader 및 Kernel 로드  
4. Kickstart 기반 무인 설치 수행  
5. OS 설치 완료 후 재부팅  

## 결과

- 수동 설치 제거  
- 모든 노드 동일 OS 상태 보장  
- PXE 재설치 + Ansible 재적용으로 복구 가능  