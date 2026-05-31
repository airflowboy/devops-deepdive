# DevOps DeepDive 사이드 프로젝트 — 설계 문서

- **작성일**: 2026-05-31
- **목표**: DevOps 개념과 핵심 기술을 직접 손으로 짜며 DeepDive
- **협업 모델**: 사용자=개발자(모든 코드 직접 작성), Claude=기획자 + 시니어 리뷰어

## 1. 배경 & 제약

| 항목 | 내용 |
|---|---|
| 1순위 목표 | 각 기술/개념을 직접 손으로 짜며 깊게 학습 |
| 현재 수준 | 전체 흐름은 경험했으나 직접 작성 경험 거의 없음 (AI 의존 또는 단순 명령 실행 수준) |
| 예산 | 월 2~5만원. IaC로 `apply`/`destroy` 하며 비용 관리 |
| 애플리케이션 | Spring Boot + Postgres 2-tier (앱 코드·SQL 직접 작성) |
| CI/CD | GitHub Actions(CI) + ArgoCD(GitOps CD) |
| 인프라 | AWS + Terraform(IaC) + Kubernetes + Prometheus/Grafana 계열 모니터링 |

## 2. 접근법 (확정: A — 로컬 우선 → 클라우드 승격)

공짜로 빠르게 반복 가능한 로컬에서 K8s를 충분히 체득한 뒤 EKS로 "승격"한다.
프로덕션급 요소(보안/멀티환경/IRSA)는 완주 후 확장 Phase로 얹는다.

> **세부 기술 결정은 각 Phase 도달 시점에 그 맥락에서 함께 결정한다.**
> 지금 단계에서는 "어떤 결정을 내려야 하는지 인지"하는 수준으로 충분.

## 3. 최종 목표 아키텍처 (Phase 4 종료 시점)

- **GitHub**: app repo(Spring 소스 + Dockerfile + GH Actions CI) / gitops repo(K8s 매니페스트, ArgoCD가 watch하는 source of truth)
- **CI 흐름**: app repo push → build/test → 이미지 빌드 → ECR push → gitops repo 이미지 태그 업데이트(commit)
- **CD 흐름**: ArgoCD가 gitops repo 변경을 감지(pull) → EKS에 sync 배포
- **AWS (전부 Terraform 코드화)**: VPC(public/private subnet), EKS, 관리형 노드그룹, ECR, ALB(AWS Load Balancer Controller + IRSA)
- **클러스터 내부**:
  - `ns: app` — Spring Deployment + Postgres StatefulSet(+EBS PVC)
  - `ns: monitoring` — Prometheus / Grafana / Loki / Alertmanager

> 레포 분리 방식, Postgres 위치(in-cluster vs RDS), Kustomize vs Helm 등은 해당 Phase에서 결정.

## 4. Phase 로드맵

각 Phase는 독립적으로 완결되며, 종료 시 "직접 작성한 산출물 + Claude 검수"가 남는다.

| Phase | 주제 | DeepDive 포인트 | 그때 결정할 것 |
|---|---|---|---|
| **0** | Linux/Bash/Git + 앱 + Docker | 셸 스크립트, git 워크플로우, Spring 앱, Dockerfile/멀티스테이지 빌드 | 빌드 도구, 이미지 최적화 |
| **1** | 로컬 K8s (비용 0) | Deployment/Service/Ingress/ConfigMap/Secret, StatefulSet+PVC, 매니페스트 작성 | kind vs k3d, 매니페스트 구조 |
| **2** | Terraform로 AWS 인프라 | VPC/서브넷/EKS/ECR, apply·destroy 규율, remote state | RDS vs in-cluster, 모듈 구조 |
| **3** | CI/CD (GHA + ArgoCD) | GitHub Actions 파이프라인, ECR push, ArgoCD GitOps sync | 레포 분리, 이미지 태깅 전략 |
| **4** | 관측성 | Prometheus 스크랩, Grafana 대시보드, Loki 로그, Alertmanager 알람 | 메트릭/로그/트레이싱 범위 |
| **5+** | (확장) 보안·멀티환경 | IRSA, Secrets 관리, dev/prod 분리, 보안 하드닝 | 완주 후 도전 목표 |

## 5. 협업 루프 (Phase마다 반복)

1. **Claude**: 목표·배경·"왜 필요한지" 설명 + 가이드(스펙/체크리스트/힌트). 답을 바로 주지 않고 사용자가 직접 짜도록 유도.
2. **사용자**: 코드/매니페스트/스크립트 직접 작성.
3. **Claude**: 시니어 코드리뷰 — 오류, 개선점, 실무 맥락까지.
4. **함께**: 회고 — deep-dive한 개념 정리 + 다음 Phase 연결.

## 6. 비용 가드레일

- 기본 원칙: 작업할 때만 `terraform apply`, 끝나면 `terraform destroy`.
- Phase 0~1은 전부 로컬 → AWS 비용 0.
- Phase 2부터 비용 발생. 매 세션 종료 시 destroy 확인 + AWS Billing 알람 설정.
- 비용 큰 리소스 주의: EKS control plane, NAT Gateway, ALB, EBS 볼륨.

## 7. 성공 기준

- 각 Phase의 산출물을 **AI 대필 없이 본인 손으로** 작성하고 그 동작 원리를 설명할 수 있다.
- 전체 파이프라인(코드 push → 자동 빌드 → GitOps 배포 → 모니터링)이 end-to-end로 동작한다.
- `terraform apply`/`destroy`로 전체 인프라를 재현 가능하게 올리고 내릴 수 있다.
