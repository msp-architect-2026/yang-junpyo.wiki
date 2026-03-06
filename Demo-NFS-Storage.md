<details>
<summary>🗄️ NFS 서버 자동 설치 및 공유 디렉토리 구성</summary>
<br>

Ansible이 NFS 서버를 자동으로 설치하고 `/nfs` 공유 디렉토리를 구성한다.
클러스터 전체 노드가 공유 스토리지를 사용할 수 있는 환경이 자동으로 준비된다.

<br><br>

<b>NFS 서버 서비스 상태 확인</b>
<br>

- `systemctl status nfs-server` → `active (exited)` 확인
  > NFS 서버 정상 기동 → 클러스터 노드에 공유 디렉토리 제공 가능
  > `active (exited)` 는 NFS 서버의 정상 상태 — 데몬이 커널 내부에서 동작 중

<br>

<img width="700" alt="NFS 서버 서비스 상태 확인" src="https://github.com/user-attachments/assets/b17bfb37-0d75-4f22-9876-6b8e54455fbf" />

<br><br>

<b>NFS 공유 디렉토리 구성 확인</b>
<br>

- `ls -la /nfs` → `/nfs` 디렉토리 및 하위 PV 디렉토리 자동 생성 확인
  > `nobody:nobody` 권한으로 NFS 공유 디렉토리 자동 구성
  > PVC 생성 시 `/nfs` 하위에 PV 디렉토리 자동 프로비저닝

<img width="700" alt="NFS 공유 디렉토리 확인" src="https://github.com/user-attachments/assets/be58a69f-cce6-41a6-99f9-3cc05750b694" />

</details>

<details>
<summary>📤 NFS exports 설정 및 서비스 자동 시작</summary>
<br>

Ansible이 `/etc/exports` 설정을 자동으로 구성하고 NFS 서비스를 자동으로 시작한다.
전체 클러스터 노드에서 NFS 공유 디렉토리에 접근할 수 있도록 자동으로 설정된다.

<br><br>

<b>NFS exports 설정 확인</b>
<br>

- `cat /etc/exports` → `/nfs *(rw,sync,no_subtree_check,no_root_squash)` 확인
  > 전체 클러스터 노드에 읽기/쓰기 권한으로 `/nfs` 디렉토리 공유 자동 설정

<img width="700" alt="NFS exports 설정 확인" src="https://github.com/user-attachments/assets/36bc2881-8175-4cdf-b05b-5b82f25b6db7" />

<br><br>

<b>NFS export 목록 확인</b>
<br>

- `sudo exportfs -v` → `/nfs` 공유 설정 상세 확인
  > `rw` / `no_root_squash` / `sync` 옵션 자동 적용 → NFS 공유 정상 활성화

<img width="700" alt="NFS export 목록 확인" src="https://github.com/user-attachments/assets/500da470-90ec-48eb-927e-58c3bd71f2c7" />

</details>

<details>
<summary>💻 Worker 노드 NFS Client 자동 설치</summary>
<br>

Ansible이 Control Plane 및 Worker 노드 전체에 NFS Client 패키지를 자동으로 설치한다.
NFS Client 설치 완료 후 Storage 서버의 공유 디렉토리에 접근 가능한 상태로 자동 구성된다.

<br><br>

<b>NFS Client 패키지 설치 확인</b>
<br>

- `rpm -q nfs-utils` → `nfs-utils-2.5.4-38.el9.x86_64` 확인
  > NFS Client 패키지 자동 설치 완료 → NFS 마운트 가능 상태

<img width="700" alt="NFS Client 패키지 설치 확인" src="https://github.com/user-attachments/assets/7d6d067a-68cc-454c-bad7-81339f519890" />

<br><br>

<b>NFS 공유 디렉토리 접근 확인</b>
<br>

- `showmount -e 192.168.0.155` → `/nfs *` 확인
  > Storage 서버(`192.168.0.155`)의 `/nfs` 공유 디렉토리 접근 가능 확인

<img width="700" alt="NFS 공유 디렉토리 접근 확인" src="https://github.com/user-attachments/assets/ae19afa0-d008-4668-9f3c-d929f3cfeb93" />

</details>

<details>
<summary>⚙️ NFS Subdir External Provisioner 자동 배포</summary>
</details>

<details>
<summary>📁 Dynamic StorageClass 자동 생성 및 기본값 설정</summary>
</details>

<details>
<summary>🔖 PVC 자동 생성 및 PV 동적 프로비저닝 확인</summary>
</details>

<details>
<summary>🧪 테스트 Pod 마운트 검증</summary>
</details>

<details>
<summary>🔴 NFS 장애 시뮬레이션 및 자동 복구 확인</summary>
</details>

<details>
<summary>✅ NFS 마운트 상태 최종 확인</summary>
</details>