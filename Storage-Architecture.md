# 스토리지 아키텍처

---

## 1️⃣ 개요

이 프로젝트의 스토리지는 NFS 기반 외부 스토리지 서버로 구성된다.  
Kubernetes 클러스터와 독립된 VM(192.168.0.155)에서 NFS 서버를 운영해  
클러스터 장애 시에도 데이터가 보존된다.

nfs-subdir-external-provisioner를 통해 Dynamic Provisioning을 지원하며  
PVC 요청 시 PV가 자동 생성된다.

> 스토리지를 클러스터 외부에 분리한 이유 —  
> 클러스터를 재구성하거나 초기화해도 NFS 서버의 데이터는 영향을 받지 않는다.

---

## 2️⃣ 구성 요소

| 구성 요소 | 역할 | 위치 |
|-----------|------|------|
| NFS Server | 공유 스토리지 제공 | k8s-storage-1 (192.168.0.155) |
| NFS Client | NFS 마운트를 위한 nfs-utils 설치 | k8s-control-1 / k8s-worker-1~4 |
| nfs-subdir-external-provisioner | Dynamic PV 자동 생성 | 클러스터 내부 |
| StorageClass (nfs-client) | PVC 요청 시 PV 자동 바인딩 | 클러스터 기본값 |

---

## 3️⃣ 동작 흐름
```
[05_storage_server.yml]
   └─ nfs-server → /nfs 디렉토리 생성 / exports 설정 / nfs-server 시작

[06_nfs_client.yml]
   └─ nfs-client → Control Plane + Worker 노드 nfs-utils 설치

[07_storage_dynamic.yml]
   └─ nfs-dynamic
         │
         ├─ Helm 설치
         ├─ nfs-subdir-external-provisioner 배포
         │   nfs.server=192.168.0.155
         │   nfs.path=/nfs
         │   storageClass.defaultClass=true
         │
         ├─ test PVC 생성 (auto-test-pvc / 1Gi / ReadWriteMany)
         ├─ test Pod 생성 (auto-test-pod / busybox / /data 마운트)
         └─ PVC Bound 상태 자동 검증 ✅
```

---

아래는 각 구성 요소의 상세 설정이다.

<details>
<summary><strong>NFS 서버 구성</strong></summary>

NFS 서버는 Kubernetes 클러스터 외부 독립 VM(192.168.0.155)에서 운영된다.  
클러스터와 분리된 구조로 클러스터 재구성 시에도 데이터가 보존된다.
```yaml
- name: Install nfs-utils package
  dnf:
    name: nfs-utils
    state: present

- name: Create NFS shared directory
  file:
    path: /nfs
    state: directory
    owner: nobody
    group: nobody
    mode: '0777'

- name: Configure /etc/exports
  lineinfile:
    path: /etc/exports
    line: "/nfs *(rw,sync,no_subtree_check,no_root_squash)"
    create: yes

- name: Apply NFS export configuration
  command: exportfs -ra
```

**exports 옵션 설명**

| 옵션 | 의미 |
|------|------|
| rw | 읽기/쓰기 허용 |
| sync | 데이터 즉시 디스크 동기화 |
| no_subtree_check | 하위 디렉토리 검사 생략 (성능 향상) |
| no_root_squash | 클라이언트 root 권한 유지 |

**운영 관점**  
NFS 서버가 클러스터 외부에 있어 클러스터를 완전히 초기화해도  
`/nfs` 디렉토리의 데이터는 그대로 보존된다.  
클러스터 재구성 후 Dynamic Provisioner만 재배포하면 기존 데이터에 바로 접근 가능하다.

</details>

<br>

<details>
<summary><strong>NFS 클라이언트 구성</strong></summary>

Control Plane과 Worker 노드 전체에 nfs-utils를 설치해 NFS 마운트를 가능하게 한다.  
Pod이 NFS PV를 마운트하려면 해당 노드에 nfs-utils가 설치되어 있어야 한다.
```yaml
- name: Install nfs-utils on worker nodes
  dnf:
    name: nfs-utils
    state: present
```

**대상 노드:** k8s-control-1 / k8s-worker-1 / k8s-worker-2 / k8s-worker-3 / k8s-worker-4

**운영 관점**  
신규 Worker 노드 투입 시 `06_nfs_client.yml`이 자동으로 nfs-utils를 설치한다.  
수동으로 패키지를 설치할 필요 없이 Playbook 재실행으로 처리된다.

</details>

<br>

<details>
<summary><strong>Dynamic Provisioning (Helm)</strong></summary>

nfs-subdir-external-provisioner를 Helm으로 배포해  
PVC 요청 시 NFS 서버에 디렉토리를 자동 생성하고 PV를 자동 바인딩한다.
```yaml
- name: Install NFS dynamic provisioner
  shell: >
    helm upgrade --install nfs-provisioner
    nfs-subdir-external-provisioner/nfs-subdir-external-provisioner
    --set nfs.server=192.168.0.155
    --set nfs.path=/nfs
    --set storageClass.defaultClass=true
```

**StorageClass 구성**

| 항목 | 값 |
|------|----|
| 이름 | nfs-client |
| Provisioner | nfs-subdir-external-provisioner |
| ReclaimPolicy | Delete |
| VolumeBindingMode | Immediate |
| 기본값 | true (defaultClass) |

**실제 클러스터 상태**
```
NAME                   PROVISIONER                                                     RECLAIMPOLICY
nfs-client (default)   cluster.local/nfs-provisioner-nfs-subdir-external-provisioner   Delete
```

**운영 관점**  
`storageClass.defaultClass=true`로 설정해 storageClassName을 명시하지 않아도  
자동으로 nfs-client StorageClass가 적용된다.  
`helm upgrade --install` 방식으로 이미 설치된 경우 업그레이드로 처리되어 멱등성이 보장된다.

</details>

<br>

<details>
<summary><strong>PVC 자동 검증</strong></summary>

Dynamic Provisioner 배포 후 실제 PVC / Pod을 생성해 스토리지 정상 동작을 자동 검증한다.

**test-pvc.yaml**
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: auto-test-pvc
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: nfs-client
  resources:
    requests:
      storage: 1Gi
```

**test-pod.yaml**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: auto-test-pod
spec:
  containers:
  - name: test-container
    image: busybox
    command: ["sh", "-c", "sleep 3600"]
    volumeMounts:
    - mountPath: "/data"
      name: nfs-volume
  volumes:
  - name: nfs-volume
    persistentVolumeClaim:
      claimName: auto-test-pvc
```
```
PVC 생성 요청 (auto-test-pvc / 1Gi / ReadWriteMany)
   │
   ▼
nfs-subdir-provisioner 감지
   │  /nfs/{namespace}/{pvc-name} 디렉토리 자동 생성
   ▼
PV 자동 생성 → PVC Bound
   │
   ▼
auto-test-pod 생성 → /data 마운트
   │
   ▼
✅ 스토리지 정상 동작 검증 완료
```

**실제 클러스터 상태**
```
NAME                                       CAPACITY   ACCESS MODES   STATUS
pvc-44b5d8a5-0dcc-49c8-a00e-51097cccc5a3   1Gi        RWX            Bound
pvc-da14c9b4-1fad-4515-9709-ff6f846a0ea6   1Gi        RWX            Bound
```

**운영 관점**  
Playbook 실행 시 스토리지 동작 검증까지 자동으로 완료된다.  
PVC가 Bound 상태가 되지 않으면 즉시 확인 가능하다.

</details>

---

## 5️⃣ 운영 활용

- PVC 요청 시 별도 작업 없이 NFS 기반 PV 자동 생성
- 클러스터 재구성 후 `07_storage_dynamic.yml` 재실행으로 Provisioner 자동 복원
- NFS 서버가 클러스터 외부에 있어 클러스터 초기화 시에도 데이터 보존
- ReadWriteMany 지원으로 여러 Pod에서 동일 볼륨 동시 접근 가능

---

## 6️⃣ 해결한 문제

| 문제 | 기존 방식 | 도입 후 |
|------|-----------|---------|
| PV 수동 생성 | 매번 yaml 작성 후 apply | PVC 요청만으로 PV 자동 생성 |
| 클러스터 재구성 시 데이터 손실 | 스토리지가 클러스터 내부에 있어 함께 삭제 | 외부 NFS 서버로 데이터 보존 |
| 스토리지 동작 검증 | 수동 PVC / Pod 생성 후 확인 | Playbook 실행 시 자동 검증 |
| 다수 Pod 동시 접근 | ReadWriteOnce 제한 | ReadWriteMany로 동시 마운트 가능 |

---

> 모니터링 및 관측 → [Monitoring-Architecture](Monitoring-Architecture)

---
# 스토리지 아키텍처 페이지 맨 아래 추가
> 📹 실제 동작 증빙 → [Verification - NFS 스토리지 자동 구성](Verification#3️⃣-nfs-스토리지-자동-구성)