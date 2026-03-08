# 🎬 NFS 스토리지 자동 구성

<details>
<summary>📹 NFS 서버 구성 확인</summary>
<br>

Ansible로 k8s-storage-1(192.168.0.155)에 NFS 서버가 자동 구성되며 전체 노드에서 마운트 가능한 공유 스토리지가 만들어집니다.

<br>

| 확인 항목 | 명령어 | 결과 |
|---|---|---|
| NFS 디렉토리 생성 | `ls -la /nfs` | `/nfs` 디렉토리 `nobody:nobody` 권한으로 자동 생성 확인 |
| exports 설정 | `cat /etc/exports` | `/nfs *(rw,sync,no_subtree_check,no_root_squash)` 자동 설정 확인 |
| nfs-server 서비스 | `systemctl status nfs-server` | `active (running)` 자동 기동 확인 |

<br>

> Ansible 하나로 NFS 서버 구성부터 exports 설정까지 완전 자동화됩니다.

<br>

<!-- 영상 URL 삽입 -->

</details>

<details>
<summary>📹 StorageClass / PVC 자동 생성 및 Bound 확인</summary>
<br>

Helm으로 nfs-subdir-external-provisioner가 자동 배포되며 PVC 요청 즉시 NFS 기반 볼륨이 동적으로 생성됩니다.

<br>

| 확인 항목 | 명령어 | 결과 |
|---|---|---|
| StorageClass 생성 | `kubectl get storageclass` | `nfs-client` 기본 StorageClass 자동 생성 확인 |
| PVC Bound 상태 | `kubectl get pvc` | `auto-test-pvc` Bound 상태 자동 확인 |
| Pod 마운트 확인 | `kubectl get pods` | `auto-test-pod` Running 및 `/data` 마운트 정상 확인 |

<br>

> PVC 요청만으로 NFS 볼륨이 동적으로 프로비저닝되어 별도 스토리지 설정 없이 운영이 가능합니다.

<br>

<!-- 영상 URL 삽입 -->

</details>