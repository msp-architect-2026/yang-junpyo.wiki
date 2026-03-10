# 🌐 전체 아키텍처

본 프로젝트는 **PXE 기반 OS 프로비저닝** → **Ansible 구성 자동화** → **Kubernetes 클러스터** → **운영 통합(플랫폼)** 으로 이어지는 구조로 설계되었다.

---

## 📌 아키텍처 참조 페이지

| 단계 | 아키텍처 | 설명 |
|------|----------|------|
| 1단계 | [PXE Architecture](PXE-Architecture) | PXE 기반 OS 자동 설치 (DHCP → TFTP → Kickstart) 구조 |
| 2단계 | [Ansible Architecture](Ansible-Architecture) | Inventory → Playbook → Role 기반 Kubernetes 자동화 구조 |
| 3단계 | [Kubernetes Platform Architecture](Kubernetes-Platform-Architecture) | 클러스터 내부 컴포넌트 / 리소스 / 네트워크 구조 |
| 4단계 | [Platform Integration Architecture](Platform-Integration-Architecture) | CI/CD, 모니터링, 스토리지, 복구 전략 운영 통합 구조 |

---

## 🔄 정리 기준
```
PXE (설치) → Ansible (구성) → Kubernetes (클러스터) → Overall (운영)
```