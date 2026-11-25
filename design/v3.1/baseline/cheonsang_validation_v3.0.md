# v3.0 문서 구조 검증 보고서

기준일 2026-11-25. 정규식 기반 ID/참조/개수 검증만 수행. 실제 제품·외부 호출·역량·권한·수용시험 실행 없음. 원문 의미의 모든 충돌을 자동 검출한 것이 아니다.

| 검사 | 결과 | 관측 |
|---|---|---|
| 직제 역할 | PASS | 발견 163, 고유 163, 기대 163 |
| 역량 역할 | PASS | 발견 163, 고유 163, 기대 163 |
| 실무 매뉴얼 | PASS | 발견 42, 고유 42, 기대 42 |
| 서비스 후보 | PASS | 발견 38, 고유 38, 기대 38 |
| 개념 화면 | PASS | 발견 30, 고유 30, 기대 30 |
| 통합 시나리오 | PASS | 발견 16, 고유 16, 기대 16 |
| 통합 시나리오 시험 | PASS | 발견 48, 고유 48, 기대 48 |
| UI 시험 | PASS | 발견 24, 고유 24, 기대 24 |
| 감사 발견 | PASS | 발견 18, 고유 18, 기대 18 |
| 전사 규정 | PASS | 발견 23, 고유 23, 기대 23 |
| 헌장 | PASS | 발견 12, 고유 12, 기대 12 |
| 기존 자동 계약 | PASS | 발견 27, 고유 27, 기대 27 |
| 기존 자체 도구 | PASS | 발견 39, 고유 39, 기대 39 |
| UX 요구 | PASS | 발견 12, 고유 12, 기대 12 |
| 실무 시험 | PASS | 발견 42, 고유 42, 기대 42 |
| 직무 ID 교차 일치 | PASS | v2.10 ↔ v2.11 |
| 부서별 정원 | PASS | {'A': 2, 'B': 8, 'C': 15, 'D': 14, 'E': 14, 'F': 17, 'G': 20, 'H': 18, 'I': 6, 'J': 8, 'K': 12, 'L': 8, 'M': 8, 'N': 13} |
| UX 요구 교차 일치 | PASS | v2.14 ↔ v2.15 |
| 실무 책임자 참조 | PASS | 42개 참조 모두 존재 여부 |
| UX 화면 참조 | PASS | 30개 고유 화면 참조 |
| 서비스/화면 번호 충돌 인식 | PASS | 공통 S01~S30은 네임스페이스 분리 |
| 원본 명세 수 | PASS | 20개 |

## 원문 SHA-256 및 파일 목록

- `cheonsang_autonomous_foundation_v2.0.md` — `48539f594400f90bcf17098ccc9d53194cda9c8c3d78da7a52485d72c1f6ef1b`
- `cheonsang_career_on_ux_v2.15.md` — `f8de8d16389d84738f23c7aa44bfeae049735d106530da73944806a85d4edc40`
- `cheonsang_corporate_charter_v2.9.md` — `bb50a1f6c27b165a9b41ea66850ed0caef80c0eb7e5d7e2a1f3a3f289b9938bc`
- `cheonsang_deep_practice_v2.5.md` — `d83178fce8c3a4e7d6a4e8923914ba51697bc7f856e67ca1653cc7ea3ccaed16`
- `cheonsang_design_audit_v2.8.md` — `819f5eb6136b4380b6ba473ba871bf28d1206842c8a10e3aa3ce338970974e28`
- `cheonsang_division_charter_v1.1.md` — `14ab5e9f77936471a08d698333dc49d9507526d3e2252f52fe1e946eab2cc115`
- `cheonsang_evidence_foundation_v2.2.md` — `94e1efd1106426e17168405e63615bc584040b4606a296cadea7e9e4d1ab3311`
- `cheonsang_governance_foundation_v2.1.md` — `24b4120b0c849647512624db3d872c8898a18ecc23738a3d62205988f316c908`
- `cheonsang_integrated_operations_v2.14.md` — `c70c01a24ebfc4f13c80a2926910c4c1688768731d3fa5fc22fdf371c955978b`
- `cheonsang_integration_readiness_v2.7.md` — `03f0b0f0b82fbe511ba0e8a5e890555699ca3b23afefbe6f5914ccebd0dd9d68`
- `cheonsang_internal_tooling_v2.6.md` — `18a2472c422cf735090e3f0d2098e8c5018ea8ac131f3bbc902648cf4f62db9e`
- `cheonsang_operating_charter_v1.2.md` — `d6eeaf6e43db91070d119ba0905f7afe03758788a2df32e4b12ff18c6abe1e60`
- `cheonsang_operations_foundation_v2.3.md` — `cad7e00d585ecfccec0c2c2470ef9213e332079553eeed6bcb1c9ff270ec30c8`
- `cheonsang_org_v1.0.md` — `5c9bdca846c0baab0a4468505ec847e3b98acd744e328bd7145cc75373cfcc81`
- `cheonsang_organization_staffing_v2.10.md` — `e74a191c01a0f98b1eeb3ab0d1b57689fcb23ca6b7ea8e31f6d9bd331709642e`
- `cheonsang_organization_v1.1_plan.md` — `1afa6415d7819efb005a419fa740de175c02aef2c672fb4ca2ad8f5e37ca874e`
- `cheonsang_practice_manual_v2.13.md` — `82a7650d2712efe858eafcfd8b9f3a86cf6292cfc5ad9725704ad43cf3b0bb27`
- `cheonsang_professional_standards_v2.4.md` — `a6aac512e23a86d24b8f7dfb6ad4d83263217adfb5344dc88830c7c2e188f89d`
- `cheonsang_role_competency_v2.11.md` — `86ad44b97924004b877833439c17622072cf60666e9cecfceccd2a5212674dd0`
- `cheonsang_service_selection_v2.12.md` — `b3afad22d6685e47ae6ff13e5855875853944b75a096c73301ac0b607dcbd4af`
