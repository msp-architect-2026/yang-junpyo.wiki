# 🎬 PXE 부팅 · Kickstart 자동 OS 설치

<details>
<summary>📹 VM 전원 ON → PXE 부팅 → Rocky Linux 자동 설치 완료</summary>
<br>

ISO 마운트나 수동 입력 없이 VM 전원 ON만으로 OS 설치 전 과정이 완전 자동화됩니다.

<br>

| 운영 기능 | 내용 |
|---|---|
| 네트워크 부팅 | ISO 없이 PXE 서버로부터 부팅 이미지 자동 수신 |
| 무인 설치 | 수동 입력 없이 Rocky Linux 설치 전 과정 자동 진행 |
| 확장성 | 새 VM 추가 시 전원 ON만으로 동일한 OS 환경 자동 구성 |

<br>

| 단계 | 내용 |
|---|---|
| VM 전원 ON | VMware에서 전원 ON 즉시 PXE 서버(192.168.0.101)로부터 부팅 이미지 수신 |
| Rocky Linux 자동 설치 | 별도 ISO 마운트 없이 네트워크 부팅만으로 설치 자동 진행 |
| 설치 완료 | 수동 입력 없이 CLI 로그인 화면까지 자동 완료 |

<br>

> 네트워크 부팅만으로 OS 설치 전 과정이 완전 자동화됨을 증명합니다.

<br>

[pxe부팅.zip](https://github.com/user-attachments/files/25823558/pxe.zip)

</details>

<details>
<summary>📹 Kickstart 자동 구성 확인</summary>
<br>

Kickstart `%post` 설정으로 OS 설치 완료 후 계정 생성, 네트워크 보안, SSH 키 등록까지 모든 초기 구성이 자동화됩니다.

<br>

| 운영 기능 | 내용 |
|---|---|
| 계정 자동 생성 | `yangpyo` 계정 및 wheel 그룹 자동 등록으로 즉시 운영 가능 |
| 보안 정책 자동 적용 | root SSH 차단, 비밀번호 인증 차단, 공개키 인증만 허용 |
| SSH 키 자동 등록 | ED25519 공개키 자동 등록으로 비밀번호 없이 즉시 접속 가능 |
| 방화벽 / SELinux | Kubernetes 운영에 맞게 방화벽 비활성화, SELinux permissive 자동 설정 |

<br>

**① 테스트 노드 CLI 로그인**

> VM 화면 전환 시 전원이 꺼지는 환경 특성상 CLI 로그인 장면은 영상 대신 텍스트로 대체합니다.
> Kickstart `%post`에 의해 `yangpyo` 계정이 자동 생성되며, `yangpyo / yang9326` 으로 CLI 로그인이 가능합니다.

<br>

**② pxe-ansible 서버에서 SSH 접속 후 전체 구성 확인**

| 확인 항목 | 명령어 | 결과 |
|---|---|---|
| SSH 키 기반 무비밀번호 접속 | `ssh yangpyo@192.168.0.156` | Kickstart 등록 ED25519 키로 비밀번호 없이 자동 접속 |
| 언어 / 키보드 설정 | `localectl` | `ko_KR.UTF-8` / `kr` 자동 설정 확인 |
| 시간대 설정 | `timedatectl` | `Asia/Seoul (KST, +0900)` 자동 설정 확인 |
| 디스크 자동 파티션 | `lsblk` / `df -h` | `/boot` 1G, `rl-root` 21.5G, `rl-swap` 2.5G 자동 구성 확인 |
| 계정 생성 및 그룹 | `id yangpyo` | `yangpyo` 계정 `wheel` 그룹 자동 등록 확인 |
| 방화벽 비활성화 | `systemctl status firewalld` | `inactive (dead)` 자동 비활성화 확인 |
| SELinux 설정 | `getenforce` | `Permissive` 자동 설정 확인 |
| SSH 보안 정책 | `sudo cat /etc/ssh/sshd_config.d/99-security.conf` | root 차단 / 비밀번호 차단 / 공개키 인증만 허용 자동 구성 확인 |

<br>

> Kickstart 하나로 보안 정책부터 계정 생성, SSH 키 등록까지 운영 가능한 초기 상태가 완전 자동 구성됩니다.

<br>

[Kickstart 자동 구성 확인.zip](https://github.com/user-attachments/files/25823844/Kickstart.zip)

</details>