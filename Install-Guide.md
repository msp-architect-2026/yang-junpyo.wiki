# 설치 가이드
 
본 가이드는 VMware 환경에서 PXE 부팅부터 전체 플랫폼 구성 완료까지  
처음부터 따라할 수 있도록 작성되었다.
 
---
 
## 전체 설치 흐름
```
Step 1. 사전 요구사항 확인
   │
   ▼
Step 2. PXE 서버 구성 확인
   │
   ▼
Step 3. VM PXE 부팅 → Rocky Linux 자동 설치
   │
   ▼
Step 4. Ansible SSH 연결 확인
   │
   ▼
Step 5. 전체 플랫폼 설치 실행
   │
   ▼
Step 6. 설치 검증
```
 
---
 
## Step 1 — 사전 요구사항 확인
 
<details>
<summary><strong>VM 구성</strong></summary>
 
| 호스트명 | IP | 역할 | 최소 사양 |
|----------|----|------|-----------|
| pxe-ansible | 192.168.0.101 | PXE + Ansible 제어 노드 | 2 vCPU / 4GB RAM / 100GB |
| k8s-control-1 | 192.168.0.120 | Control Plane | 2 vCPU / 4GB RAM / 50GB |
| k8s-worker-1~5 | 192.168.0.118 / 181 / 166 / 156 / 180 | Worker Node | 2 vCPU / 4GB RAM / 50GB |
| k8s-storage-1 | 192.168.0.155 | NFS Storage | 2 vCPU / 2GB RAM / 100GB |
| gitlab-server | 192.168.0.112 | GitLab CE | 4 vCPU / 8GB RAM / 100GB |
 
</details>
 
<details>
<summary><strong>네트워크 요구사항</strong></summary>
 
- 모든 VM이 동일 네트워크 대역 `192.168.0.0/24` 에 있어야 함
- pxe-ansible 서버는 인터넷 연결 필요 (패키지 다운로드)
- VMware 네트워크 어댑터 — Bridged 또는 Host-only 설정
 
</details>
 
<details>
<summary><strong>pxe-ansible 서버 사전 준비</strong></summary>
 
```bash
# root 계정으로 진행
sudo su -
 
# Ansible 설치 확인
ansible --version
 
# 프로젝트 디렉토리 확인
ls ~/ansible-k8s/
```
 
</details>
 
---
 
## Step 2 — PXE 서버 구성 확인
 
<details>
<summary><strong>DHCP 서버 확인</strong></summary>
 
```bash
cat /etc/dhcp/dhcpd.conf
```
 
아래 항목이 포함되어 있어야 한다.
```
next-server 192.168.0.101;
filename "pxelinux.0";
```
```bash
systemctl status dhcpd
```
 
</details>
 
<details>
<summary><strong>TFTP 서버 확인</strong></summary>
 
```bash
ls /var/lib/tftpboot/
```
```
/var/lib/tftpboot
 ├── pxelinux.0
 ├── vmlinuz
 ├── initrd.img
 └── pxelinux.cfg
       └── default
```
```bash
systemctl status tftp
```
 
</details>
 
<details>
<summary><strong>FTP Repository 확인</strong></summary>
 
```bash
ls /var/ftp/pub/
```
```
/var/ftp/pub
 ├── BaseOS
 ├── AppStream
 └── rockypxe.ks
```
```bash
systemctl status vsftpd
```
 
</details>
 
---
 
## Step 3 — VM PXE 부팅
 
> Control Plane → Worker 1~5 → Storage → GitLab 순서로 진행
 
<details>
<summary><strong>VMware 부팅 설정</strong></summary>
 
1. VMware에서 VM 선택 → Settings → Boot Options
2. Boot Order에서 **Network** 를 첫 번째로 설정
3. VM 전원 ON
 
</details>
 
<details>
<summary><strong>PXE 부팅 진행 확인</strong></summary>
 
```
1. DHCP 응답 수신 → IP 할당
2. TFTP에서 pxelinux.0 / vmlinuz / initrd.img 로드
3. Kickstart 파일 자동 로드
   (ftp://192.168.0.101/pub/rockypxe.ks)
4. Rocky Linux 9.3 무인 설치 진행
5. 설치 완료 → 자동 재부팅
```
 
> 노드 1대당 설치 시간: 약 5~10분
 
</details>
 
<details>
<summary><strong>설치 완료 후 SSH 접속 확인</strong></summary>
 
```bash
ssh root@192.168.0.120   # k8s-control-1
ssh root@192.168.0.118   # k8s-worker-1
ssh root@192.168.0.155   # k8s-storage-1
ssh root@192.168.0.112   # gitlab-server
```
 
</details>
 
---
 
## Step 4 — Ansible SSH 연결 확인
```bash
# inventory 확인
cat ~/ansible-k8s/inventory/inventory.ini
 
# 전체 노드 SSH 연결 테스트
ansible all -i ~/ansible-k8s/inventory/inventory.ini -m ping
```
 
모든 노드에서 아래와 같이 응답이 와야 한다.
```
k8s-control-1 | SUCCESS => { "ping": "pong" }
k8s-worker-1  | SUCCESS => { "ping": "pong" }
...
```
 
<details>
<summary><strong>ping 실패 시</strong></summary>
 
```bash
# SSH 키 등록
ssh-copy-id root@192.168.0.120
ssh-copy-id root@192.168.0.118
# 나머지 노드 동일하게 진행
```
 
</details>
 
---
 
## Step 5 — 전체 플랫폼 설치 실행
```bash
ansible-playbook ~/ansible-k8s/install-platform.yml
```
 
<details>
<summary><strong>Playbook 실행 순서</strong></summary>
 
| 순서 | Playbook | 내용 |
|------|----------|------|
| 01 | prepare | 전체 노드 공통 환경 구성 (SELinux / swap / kernel) |
| 02 | worker_prepare | Worker 사전 구성 |
| 03 | control_plane | Control Plane 초기화 (kubeadm init) |
| 04 | worker_join | Worker 클러스터 조인 |
| 05~07 | storage | NFS 서버 / 클라이언트 / Dynamic Provisioning |
| 08 | gitlab_server | GitLab CE Docker 컨테이너 배포 |
| 09 | healthcheck | CNI 상태 검증 및 자동 복구 |
| 10 | etcd_backup | etcd 스냅샷 백업 |
| 11~11-1 | monitoring | Prometheus + Grafana + Alertmanager + 알림 규칙 |
| 12 | argocd | ArgoCD 설치 및 GitLab 연동 |
| 13 | ingress_nginx | Nginx Ingress Controller 설치 |
| 14~15 | gitlab_https | GitLab CA 인증서 배포 + HTTPS 설정 |
| 16 | gitlab_runner | GitLab Runner K8s Executor 구성 |
 
</details>
 
<details>
<summary><strong>예상 소요 시간</strong></summary>
 
| 단계 | 예상 시간 |
|------|-----------|
| PXE OS 설치 (전체 노드) | 30~50분 |
| Ansible Playbook 전체 실행 | 20~30분 |
| **총 소요 시간** | **약 1시간 내외** |
 
</details>
 
---
 
## Step 6 — 설치 검증
 
**클러스터 노드 상태 확인**
```bash
kubectl get nodes
```
```
NAME            STATUS   ROLES           AGE
k8s-control-1   Ready    control-plane   Xm
k8s-worker-1    Ready    <none>          Xm
k8s-worker-2    Ready    <none>          Xm
k8s-worker-3    Ready    <none>          Xm
k8s-worker-4    Ready    <none>          Xm
k8s-worker-5    Ready    <none>          Xm
```
 
**전체 Pod 상태 확인**
```bash
kubectl get pods -A
```
 
**서비스 접속 확인**
 
| 서비스 | URL | 계정 |
|--------|-----|------|
| ArgoCD | http://192.168.0.120:30499 | admin / (Ansible Vault로 관리) |
| Prometheus | http://192.168.0.120:30860 | — |
| Grafana | http://192.168.0.120:30300 | admin / (설치 시 플레이북이 출력) |
| Alertmanager | http://192.168.0.120:31257 | — |
| sample-app | http://192.168.0.120:30080 | — |
| GitLab | https://192.168.0.112 | root |
 
**NFS 동적 프로비저닝 확인**
```bash
kubectl get storageclass
kubectl get pvc -A
```