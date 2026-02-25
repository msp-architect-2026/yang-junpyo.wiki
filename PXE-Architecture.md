<img width="1034" height="643" alt="PXE Architecture" src="https://github.com/user-attachments/assets/d35b9d4e-074e-4b28-817e-1a3350275e41" />

## PXE 기반 OS 자동 프로비저닝 아키텍처 (구성 관점)

본 인프라는 192.168.0.101 PXE 서버를 중심으로
DHCP → TFTP → FTP → Kickstart 흐름으로 자동 설치가 수행된다.

1. DHCP
- PXE 대역: 192.168.0.0/24
- next-server: 192.168.0.101
- filename: pxelinux.0
→ 클라이언트에 IP 및 Bootloader 정보 전달

2. TFTP
- pxelinux.0
- vmlinuz
- initrd.img
→ Kernel 로드 및 설치 환경 진입

3. FTP Repository
- Rocky Linux 9.3 BaseOS / AppStream 제공
- Kickstart: rockypxe.ks
→ OS 무인 자동 설치 수행

설계 특징
- Control / Worker / Storage 단일 템플릿 사용
- 노드 역할은 OS 설치 이후 Ansible에서 결정
- PXE 재설치 기반 재현 및 복구 가능
