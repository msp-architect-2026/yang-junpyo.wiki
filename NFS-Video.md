<details>
<summary>📹 NFS 서버 구성 확인</summary>
<br>

`05_storage_server.yml` 플레이북 실행으로 k8s-storage-1(192.168.0.155)에 NFS 서버가 자동 구성됩니다.
NFS는 네트워크 기반 공유 스토리지로 Kubernetes 클러스터의 영구 볼륨을 중앙에서 관리할 수 있게 해줍니다.

<br>

| 운영 기능 | 내용 |
|---|---|
| Dynamic Provisioning | PVC 요청만으로 NFS 볼륨 자동 생성 |
| ReadWriteMany | 여러 Pod이 동시에 같은 볼륨에 접근 가능 |
| 데이터 영속성 | Pod 재시작 / 노드 이동 시에도 NFS 서버에 데이터 유지 |
| 노드 독립성 | 어느 워커 노드에 Pod이 뜨든 동일한 데이터 접근 가능 |

<br>

| 확인 항목 | 명령어 | 결과 |
|---|---|---|
| NFS 디렉토리 생성 | `ls -la /nfs` | `/nfs` 디렉토리 `nobody:nobody` 권한으로 자동 생성 확인 |
| exports 설정 | `cat /etc/exports` | `/nfs *(rw,sync,no_subtree_check,no_root_squash)` 자동 설정 확인 |
| nfs-server 서비스 | `systemctl status nfs-server` | `active (exited)` 자동 기동 및 enabled 확인 |

<br>

> Ansible 플레이북 하나로 NFS 서버 구성부터 exports 설정, 서비스 기동까지 완전 자동화되어 별도 스토리지 서버 구성 없이 운영이 가능합니다.

<br>

[NFS 서버 구성 확인.zip](https://github.com/user-attachments/files/25824647/NFS.zip)


</details>

<details>
<summary>📹 StorageClass / PVC 자동 생성 및 Bound 확인</summary>
<br>

`07_storage_dynamic.yml` 플레이북 실행으로 Helm을 통해 nfs-subdir-external-provisioner가 자동 배포됩니다.
StorageClass가 기본값으로 설정되어 PVC 요청만으로 NFS 기반 볼륨이 동적으로 생성되고 즉시 사용 가능한 상태가 됩니다.

<br>

| 운영 기능 | 내용 |
|---|---|
| Dynamic Provisioning | PVC 생성 즉시 NFS 서버에 볼륨 디렉토리 자동 생성 |
| 기본 StorageClass | `nfs-client`가 default로 설정되어 별도 지정 없이 자동 할당 |
| RWX 지원 | ReadWriteMany로 여러 Pod에서 동시 접근 가능 |
| 볼륨 추적 | PVC 이름 기반으로 NFS 서버 내 디렉토리 자동 생성 및 관리 |

<br>

| 확인 항목 | 명령어 | 결과 |
|---|---|---|
| StorageClass 생성 | `kubectl get storageclass` | `nfs-client` 기본 StorageClass 자동 생성 확인 |
| PVC Bound 상태 | `kubectl get pvc` | `auto-test-pvc` 1Gi RWX Bound 상태 확인 |
| Pod 마운트 확인 | `kubectl get pods` | `auto-test-pod` Running 상태 확인 |
| 마운트 경로 확인 | `kubectl exec auto-test-pod -- ls /data` | `/data` 경로 정상 마운트 확인 |

<br>

> PVC 요청만으로 NFS 볼륨이 동적으로 프로비저닝되어 스토리지 수동 설정 없이 Kubernetes 워크로드에 영구 스토리지를 즉시 제공할 수 있습니다.

<br>

[StorageClass PVC 자동 생성 및 Bound 확인.zip](https://github.com/user-attachments/files/25824661/StorageClass.PVC.Bound.zip)

</details>