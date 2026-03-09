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
<br>

Ansible이 Helm을 통해 NFS Subdir External Provisioner를 자동으로 배포한다.
PVC 요청 시 NFS 서버에 하위 디렉토리를 자동으로 생성하여 PV를 동적으로 프로비저닝한다.

<br><br>

<b>NFS Provisioner Pod 상태 확인</b>
<br>

- `kubectl get pods -n default | grep nfs` → `Running` 확인
  > NFS Provisioner Pod 정상 기동 → PVC 요청 시 동적 PV 프로비저닝 가능

<img width="700" alt="NFS Provisioner Pod 상태 확인" src="https://github.com/user-attachments/assets/ecf2bde3-eef2-4516-b49c-1b54dd65be9b" />

<br><br>

<b>Helm 배포 상태 확인</b>
<br>

- `helm list -A | grep nfs` → `nfs-provisioner` `deployed` 확인
  > `nfs-subdir-external-provisioner-4.0.18` Helm 차트 자동 배포 완료

<img width="700" alt="Helm 배포 상태 확인" src="https://github.com/user-attachments/assets/695666c9-f483-4bdf-9c5c-5f3e07d57817" />

</details>

<details>
<summary>📁 Dynamic StorageClass 자동 생성 및 기본값 설정</summary>
<br>

Ansible이 NFS 기반 Dynamic StorageClass를 자동으로 생성하고 클러스터 기본 StorageClass로 설정한다.
PVC 생성 시 별도 StorageClass 지정 없이 자동으로 NFS 기반 PV가 동적 프로비저닝된다.

<br><br>

<b>StorageClass 생성 및 기본값 설정 확인</b>
<br>

- `kubectl get storageclass` → `nfs-client (default)` 확인
  > NFS 기반 StorageClass 자동 생성 및 클러스터 기본값으로 자동 설정

<img width="700" alt="StorageClass 확인" src="https://github.com/user-attachments/assets/f705629f-75be-40ea-8b28-d66fb95a888e" />

<br><br>

<b>StorageClass 상세 설정 확인</b>
<br>

- `kubectl describe storageclass nfs-client` → 상세 설정 확인
  > `IsDefaultClass: Yes` → 클러스터 기본 StorageClass 자동 설정
  > `archiveOnDelete: true` → PVC 삭제 시 데이터 자동 아카이빙
  > `AllowVolumeExpansion: true` → PVC 용량 확장 가능
  > `VolumeBindingMode: Immediate` → PVC 생성 즉시 PV 자동 바인딩

<img width="700" alt="StorageClass 상세 설정 확인" src="https://github.com/user-attachments/assets/b2be674c-0999-4d01-8880-aab926f48df8" />

</details>

<details>
<summary>🔖 PVC 자동 생성 및 PV 동적 프로비저닝 확인</summary>
<br>

PVC 생성 요청 시 NFS Subdir External Provisioner가 자동으로 PV를 생성하고 바인딩한다.
별도 PV 수동 생성 없이 PVC 요청만으로 동적 프로비저닝이 완료된다.

<br><br>

<b>PVC 상태 확인</b>
<br>

- `kubectl get pvc -A` → `Bound` 상태 확인
  > PVC 생성 즉시 NFS 기반 PV 자동 바인딩 완료
  > `nfs-client` StorageClass 기반 동적 프로비저닝 적용

<img width="700" alt="PVC 상태 확인" src="https://github.com/user-attachments/assets/c8c1d296-2b70-4115-8720-f1979b9064e5" />

<br><br>

<b>PV 동적 프로비저닝 확인</b>
<br>

- `kubectl get pv` → PVC 요청에 대한 PV 자동 생성 및 `Bound` 확인
  > PVC 생성 시 NFS 서버에 하위 디렉토리 자동 생성 → PV 동적 프로비저닝 완료

<img width="700" alt="PV 동적 프로비저닝 확인" src="https://github.com/user-attachments/assets/8a00d979-20ce-4eaa-955d-d716a63a7899" />

</details>

<details>
<summary>🧪 테스트 Pod 마운트 검증</summary>
<br>

NFS 기반 PVC가 실제 Pod에 정상적으로 마운트되는지 테스트 Pod를 통해 검증한다.

<br><br>

<b>테스트 Pod 상태 확인</b>
<br>

- `kubectl get pods | grep auto-test` → `Running` 확인
  > NFS PVC 마운트 테스트 Pod 정상 동작 중

<img width="700" alt="테스트 Pod 상태 확인" src="https://github.com/user-attachments/assets/aa675065-5e86-4dcd-b25a-618443b9fca5" />

<br><br>

<b>Pod 내부 NFS 마운트 확인</b>
<br>

- `kubectl exec auto-test-pod -- df -h | grep nfs` → NFS 마운트 경로 확인
  > `192.168.0.155:/nfs/default-auto-test-pvc-...` NFS 서버 볼륨 정상 마운트

<img width="700" alt="Pod NFS 마운트 확인" src="https://github.com/user-attachments/assets/5f19d594-1ac8-4a5d-80d4-b89705a931a0" />

<br><br>

<b>NFS 마운트 상세 옵션 확인</b>
<br>

- `kubectl exec auto-test-pod -- mount | grep nfs` → 마운트 상세 옵션 확인
  > `/data` 경로에 `nfs4` 프로토콜로 마운트 → `rw` 읽기/쓰기 정상 동작
  > `vers=4.2` / `proto=tcp` / `hard` 옵션 자동 적용

<img width="700" alt="NFS 마운트 상세 옵션 확인" src="https://github.com/user-attachments/assets/a5429311-95f3-40ce-941f-7ee699f96f7d" />

</details>

<details>
<summary>🔴 NFS 장애 시뮬레이션 및 자동 복구 확인</summary>
<br>

NFS 서버 강제 중지 시 Pod의 파일 I/O가 대기 상태로 전환되고,
NFS 서버 복구 후 자동으로 정상 동작이 재개되는 흐름을 확인한다.

<br><br>

<b>① NFS 서버 강제 중지</b>
<br>

- `sudo systemctl stop nfs-server` → `inactive (dead)` 확인
  > NFS 서버 중지 → 클러스터 노드의 NFS 마운트 I/O 대기 상태로 전환

<img width="700" alt="NFS 서버 중지 확인" src="https://github.com/user-attachments/assets/4e710864-254a-48a7-b35a-1c8439144714" />

<br><br>

<b>② NFS 장애 중 파일 쓰기 대기 (hang)</b>
<br>

- `kubectl exec auto-test-pod -- sh -c "echo test > /data/testfile"` 실행 후 응답 없음
  > NFS 서버 중지로 인해 파일 I/O 요청이 응답 없이 대기 → `hard` 마운트 옵션으로 인한 정상 동작

<img width="700" alt="NFS 장애 중 파일 쓰기 대기" src="https://github.com/user-attachments/assets/11e393f8-4fc9-4ca3-a293-31e5553847a5" />

<br><br>

<b>③ NFS 서버 재시작</b>
<br>

- `sudo systemctl start nfs-server` → `active (exited)` 확인
  > NFS 서버 복구 → 대기 중이던 파일 I/O 요청 자동 처리 재개

<img width="700" alt="NFS 서버 재시작 확인" src="https://github.com/user-attachments/assets/4c361119-5550-4ae1-ac04-eacdbc8f3864" />

<br><br>

<b>④ 복구 후 파일 쓰기 / 읽기 정상 확인</b>
<br>

- `kubectl exec -it auto-test-pod -- sh -c "echo test > /data/testfile"
kubectl exec -it auto-test-pod -- cat /data/testfile` 
  → `test` 출력 확인
  > NFS 복구 후 파일 I/O 자동 재개 → 데이터 정상 읽기/쓰기 확인

<img width="700" alt="NFS 복구 후 파일 쓰기 읽기 확인" src="https://github.com/user-attachments/assets/4f41996e-c0d7-4531-8465-9754f7813dbb" />

</details>

<details>
<summary>✅ NFS 마운트 상태 최종 확인</summary>
<br>

NFS 장애 시뮬레이션 및 복구 완료 후 전체 PVC 및 NFS 서버 export 상태를 최종 확인한다.

<br><br>

<b>전체 PVC 상태 최종 확인</b>
<br>

- `kubectl get pvc -A` → 전체 PVC `Bound` 상태 확인
  > NFS 장애 복구 후에도 PVC 바인딩 정상 유지 → 스토리지 연결 안정성 확인

<img width="700" alt="전체 PVC 상태 최종 확인" src="https://github.com/user-attachments/assets/5d16fa6c-130b-482d-a57c-2d0e3879c367" />

<br><br>

<b>NFS 서버 export 상태 최종 확인</b>
<br>

- `sudo exportfs -v` → `/nfs` 공유 설정 정상 유지 확인
  > NFS 재시작 후 export 설정 자동 복원 → 클러스터 스토리지 환경 정상 동작

<img width="700" alt="NFS export 상태 최종 확인" src="https://github.com/user-attachments/assets/dd4ed7d4-4f57-45c1-b684-69eabb4db995" />

</details>