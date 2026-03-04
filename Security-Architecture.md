# 보안 아키텍처 (Security Architecture)

## Kubernetes 기반 인프라 보안 정책 및 접근 제어 구조

본 페이지에서는 Kubernetes 기반 인프라 환경에서 적용된
보안 정책 및 접근 제어 구조를 설명한다.

단순 네트워크 차단 수준이 아니라,
인프라 접근 제어, 컨테이너 이미지 보안, Git 기반 형상관리 보안 정책을 포함한
운영 환경 수준의 보안 아키텍처를 목표로 설계하였다.

---

## 역할 기반 접근 제어 (RBAC)

Kubernetes 클러스터 접근 제어를 위해 역할 기반 권한 관리 체계를 적용하였다.

- 서비스 계정(ServiceAccount) 기반 인증
- 역할(Role / ClusterRole) 권한 정의
- 역할 바인딩(RoleBinding / ClusterRoleBinding) 권한 연결