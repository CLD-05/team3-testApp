# 🧪 team3-testApp

> Foldy 프로젝트의 **CI/CD 파이프라인 테스트용** 레포입니다.

본 서비스([team3-app](https://github.com/CLD-05/team3-app))에 적용하기 전,
**GitHub Actions → ECR → ArgoCD → EKS** 로 이어지는 배포 흐름을 먼저 검증하기 위해 만든 레포입니다.

---

## 📌 내용
- Hello 컨트롤러 하나만 포함한 최소 Spring Boot 앱
- 실제 서비스 로직 없음 (배포 파이프라인 검증 전용)

---

## ✅ 검증한 것
- Dockerfile 빌드 → ECR push (GitHub Actions, OIDC)
- ArgoCD가 매니페스트를 추적하여 EKS에 배포
- ALB를 통한 외부 접근 (Hello 응답 확인)

> 검증이 끝난 뒤, 동일한 파이프라인을 본 서비스(team3-app)에 적용했습니다.

---

## 🔗 관련 레포
- [team3-app](https://github.com/CLD-05/team3-app) — Foldy 서비스 본체 (Spring Boot) + CI
- [team3-config](https://github.com/CLD-05/team3-config) — 인프라 + 배포 (Terraform, ArgoCD)
