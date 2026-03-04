# 🚀 PXE + Ansible Kubernetes Automation

VMware 기반 OS 프로비저닝부터 Kubernetes 멀티노드 구성까지 자동화 인프라

---

<p align="center">

<img src="https://img.shields.io/badge/OS-Rocky%20Linux%209-6C3483?style=for-the-badge&logo=linux&logoColor=white"/>
<img src="https://img.shields.io/badge/Cluster-Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white"/>
<img src="https://img.shields.io/badge/Runtime-CRI--O-117A65?style=for-the-badge&logo=containers&logoColor=white"/>
<img src="https://img.shields.io/badge/Network-Calico-EE0000?style=for-the-badge&logo=calico&logoColor=white"/>
<img src="https://img.shields.io/badge/Storage-NFS-CA6F1E?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Automation-Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white"/>
<img src="https://img.shields.io/badge/Version%20Control-GitLab-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white"/>
<img src="https://img.shields.io/badge/Monitoring-Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white"/>
<img src="https://img.shields.io/badge/Visualization-Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white"/>
<img src="https://img.shields.io/badge/Environment-VMware-607078?style=for-the-badge&logo=vmware&logoColor=white"/>

</p>

---

## 📑 목차

- [프로젝트 개요](#overview)
- [배경 및 문제 정의](#background)
- [아키텍처 개요](#architecture)
- [자동화 범위](#automation)
- [프로젝트 목표](#goals)
- [문서 안내](#docs)

---

<a id="overview"></a>

## 프로젝트 개요

본 프로젝트는 VMware 기반 가상 환경에서  
PXE와 Ansible을 활용하여 Kubernetes 멀티 노드 클러스터를 자동으로 구축하는 인프라 자동화 모델입니다.

서버 전원 인가 이후 **OS 설치부터 Kubernetes 구성까지 전 과정을 자동화**하여  
반복 재현 가능한 클러스터 환경을 구현하는 것을 목표로 합니다.

---

<a id="background"></a>

## 배경 및 문제 정의

테스트 환경 재구성, 노드 교체, 클러스터 초기화 작업이 반복되는 환경에서는  
OS 설치부터 Kubernetes 구성까지 매번 수작업이 필요했습니다.

본 프로젝트는 이러한 반복 작업을 제거하고

- 서버 투입 즉시 동일한 클러스터를 자동으로 재현
- 인프라 구축 과정의 표준화
- 자동화 기반 운영 환경 구축

을 목표로 설계되었습니다.

---

<a id="architecture"></a>

# 🏗 아키텍처

본 프로젝트의 인프라는 **Provisioning Layer**와  
**Automation Layer** 중심으로 설계되었습니다.

---

## PXE Provisioning Architecture

PXE 서버는 새로운 노드가 네트워크 부팅 시  
자동으로 OS를 설치할 수 있도록 구성됩니다.

- DHCP 기반 네트워크 부팅
- TFTP 기반 부트 이미지 전달
- Kickstart 기반 무인 OS 설치

<p align="center">
<img src="https://github.com/user-attachments/assets/88c62908-f222-45aa-b58e-a4c5a8098490" width="900">
</p>

---

## Ansible Automation Architecture

OS 설치가 완료된 이후에는 Ansible을 통해  
클러스터 초기 설정 및 Kubernetes 설치가 자동으로 진행됩니다.

자동화 범위

- 노드 초기 설정
- Kubernetes 패키지 설치
- Control Plane 초기화
- Worker 노드 자동 Join
- 클러스터 네트워크 구성
- 운영 스택 배포

<p align="center">
<img src="https://github.com/user-attachments/assets/c28d0d23-4a5f-402d-9836-c4bde2a61889" width="900">
</p>

---

<a id="automation"></a>

# ⚙ 자동화 범위

본 프로젝트에서 구현된 자동화 범위는 다음과 같습니다.

- PXE 기반 OS 자동 설치  
- Kickstart 기반 무인 OS 프로비저닝  
- Ansible 기반 노드 초기 설정  
- Kubernetes Control Plane 자동 구성  
- Worker 노드 Join 자동화  
- Storage 구성 (NFS PersistentVolume)  
- Monitoring Stack 연동 (Prometheus / Grafana)

---

<a id="goals"></a>

# 🎯 프로젝트 목표

본 프로젝트의 핵심 목표는 다음과 같습니다.

- 반복 가능한 클러스터 재현성 확보  
- 수작업 제거 및 자동화 기반 구축  
- 인프라 구성 표준화  
- 운영 관측 기반 확장 가능 구조 설계  

---

> 본 프로젝트는 단순 Kubernetes 설치 실습이 아닌  
> **OS 프로비저닝 → 클러스터 구축 → 운영 관측까지 포함한  
> Kubernetes 자동화 인프라 모델 구현**을 목표로 합니다.

---

<a id="docs"></a>

# 📖 문서 안내

프로젝트의 상세 설계와 구축 과정은 Wiki 문서에서 확인할 수 있습니다.

| 문서 | 설명 | 바로가기 |
|-----|-----|-----|
| 📚 전체 기술 문서 | 아키텍처, 구축 과정, 운영 전략 | [Wiki 이동](https://github.com/msp-architect-2026/yang-junpyo/wiki) |
| 🏗 인프라 아키텍처 | PXE / Ansible / Kubernetes 구조 | [아키텍처 문서](https://github.com/msp-architect-2026/yang-junpyo/wiki) |
| ⚙ 자동화 구성 | PXE + Ansible 자동화 구조 | [자동화 문서](https://github.com/msp-architect-2026/yang-junpyo/wiki) |
| 📊 운영 모니터링 | Prometheus / Grafana | [모니터링 문서](https://github.com/msp-architect-2026/yang-junpyo/wiki) |
| 🔐 보안 정책 | RBAC / Secret / NetworkPolicy | [보안 정책](https://github.com/msp-architect-2026/yang-junpyo/wiki) |