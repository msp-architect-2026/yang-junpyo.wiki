# 🏗️ 플랫폼 통합 아키텍처

<p align="center">
<img width="1000" alt="Architecture" src="https://github.com/user-attachments/assets/50c09f7f-9906-4579-994e-3d2e26f37262" />
</p>

본 플랫폼은 **전원 ON부터 애플리케이션 배포·관측·복구까지**  
전 과정이 자동화된 온프레미스 운영 플랫폼 구조로 설계되었다.

---

## 1️⃣ 인프라 구성

| 구분 | 호스트명 | IP | 역할 |
|------|----------|----|------|
| ⚙️ PXE + Ansible | pxe-ansible | 192.168.0.101 | OS 자동 설치, 플랫폼 전체 프로비저닝 |
| ☸️ Control Plane | k8s-control-1 | 192.168.0.120 | Kubernetes 클러스터 마스터 |
| 💻 Worker Node 1~5 | k8s-worker-1~5 | 192.168.0.118 / 181 / 166 / 156 / 180 | 워크로드 실행 노드 |
| 🦊 GitLab VM | gitlab-server | 192.168.0.112 | GitLab CE HTTPS, Container Registry, CI/CD |
| 💾 NFS Storage | k8s-storage-1 | 192.168.0.155 | PersistentVolume 제공 (K8s 외부 독립 VM) |

---

## 2️⃣ 플랫폼 통합 흐름
```
PROVISIONING FLOW
Power ON → PXE 부팅 → Rocky Linux 자동 설치 → Ansible 자동 구성 → ✅ Platform Ready

CI/CD + GitOps FLOW
Git Push → GitLab CI → Kaniko 빌드 → Registry Push → ArgoCD 감지 → Helm 배포 → ✅ NodePort :30080

MONITORING FLOW
노드 메트릭 수집 → Prometheus → Grafana 시각화
                             → Alertmanager → Slack #qwe 알림

RECOVERY FLOW
장애 감지 (CNI / Service CIDR / 노드 이탈) → Ansible 자동 복구 → ✅ 정상화
```

---

## 3️⃣ 컴포넌트 연결 구조
```
pxe-ansible (192.168.0.101)
   ├─ PXE     → k8s-control-1 / worker-1~5 / storage-1
   └─ Ansible → 전체 노드 자동 구성

k8s-control-1 (192.168.0.120)
   ├─ kubeadm Control Plane
   ├─ ArgoCD          :30499
   ├─ Prometheus      :30860
   ├─ Grafana         :30300
   ├─ Alertmanager    :31257
   └─ sample-app      :30080

gitlab-server (192.168.0.112)
   ├─ GitLab CE HTTPS  :443
   └─ Container Registry :5050

k8s-storage-1 (192.168.0.155)
   └─ NFS → Worker 1~5 PVC 동적 프로비저닝
```

---

> PXE 자동 프로비저닝 → [PXE-Architecture](PXE-Architecture)  
> Ansible 자동화 → [Automation-Architecture](Automation-Architecture)  
> Kubernetes 클러스터 → [Kubernetes-Platform-Architecture](Kubernetes-Platform-Architecture)