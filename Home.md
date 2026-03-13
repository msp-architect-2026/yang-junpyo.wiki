# 🚀 온프레미스 Kubernetes 인프라 자동화 플랫폼

> VMware 기반 온프레미스 환경에서 **전원 ON부터 애플리케이션 배포까지**  
> 전 과정을 자동화한 Kubernetes 인프라 플랫폼 프로젝트입니다.

---

## 🧩 핵심 구성

| 영역 | 기술 |
|------|------|
| OS 프로비저닝 | PXE + Kickstart + Rocky Linux 9.3 |
| 인프라 자동화 | Ansible (playbook 01~16) |
| 컨테이너 오케스트레이션 | Kubernetes v1.30 + CRI-O + Calico CNI |
| CI/CD | GitLab CE (HTTPS) + GitLab Runner (K8s Executor) |
| GitOps | ArgoCD |
| 모니터링 | Prometheus + Grafana + Alertmanager (Slack 연동) |
| 스토리지 | NFS Dynamic Provisioning |
| 서비스 접근 | Nginx Ingress Controller |

---

## 📖 문서 구성

좌측 사이드바를 통해 각 영역별 문서를 확인할 수 있습니다.

- **프로젝트** — 프로젝트 소개, 기술 스택 선정 근거, 요구사항, 전체 아키텍처, 설치 가이드
- **기획 문서** — 문제 정의, 설계 의사결정, 시스템 전체 흐름, 운영 시나리오
- **기술 문서** — 각 컴포넌트별 아키텍처 및 구현 상세
- **운영** — 장애 대응, 백업/복구, 운영 정책, 릴리즈 기록
- **프로세스** — 스프린트 회고, 한계점 및 개선 계획
- **검증** — 기능별 시연 영상 및 증빙

---

## ⚡ Quick Start
```bash
# pxe-ansible 서버에서 실행
ansible-playbook ~/ansible-k8s/install-platform.yml
```

> 명령어 하나로 K8s 클러스터 + GitLab + NFS + ArgoCD + Monitoring 전체 구성 완료

---
[다음 ▶ 프로젝트 소개](Project-Overview)