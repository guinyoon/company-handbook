# 07 — v3.1 실제 문서 검증 보고서

2026-11-25 KST. 아래는 파일/ID/정원/원문/정적 색상 계산의 실제 검사 결과. 운영 수용시험, 모델 시험, 기능 시험, 법적/보안/접근성 인증은 아니다. 초기 호출명 중복 1건은 수정 후 재검사했다.

| 검사 | 결과 | 관측 |
|---|---|---|
| v3.0 ZIP 무결성 | PASS | 원본 22개 파일 |
| v3.0 원본과 현재 파일 일치 | PASS | 22개 파일 바이트 동일 |
| 기존 원본 해시 | PASS | 20개 원문 SHA-256 일치 |
| 직무 자리/호출명 | PASS | 163개 고유 ID 및 호출명 (초기 호출명 중복 1개 수정) |
| 직무명/직급/실기 과제 원문 | PASS | 163개 원문 대조 |
| 부서별 정원 | PASS | {'A': 2, 'B': 8, 'C': 15, 'D': 14, 'E': 14, 'F': 17, 'G': 20, 'H': 18, 'I': 6, 'J': 8, 'K': 12, 'L': 8, 'M': 8, 'N': 13} |
| ^/ (FA-d{2}) / | PASS | 22개 고유 식별자 |
| ^/ (INT-d{2})  | PASS | 16개 고유 식별자 |
| ^/ (ST-d{2}) / | PASS | 12개 고유 식별자 |
| ^/ (EDU-d{2})  | PASS | 8개 고유 식별자 |
| ^/ (PRE-d{2}) / | PASS | 3개 고유 식별자 |
| ^/ (DEV-d{2}) / | PASS | 9개 고유 식별자 |
| 기존 통합 시나리오 일치 | PASS | 16개 참조 일치 |
| 신규 감사 ID 참조 | PASS | 인계/게이트의 FA 참조 존재 |
| CHI/성과/역량/자원 비율 | PASS | 각 후보 가중치 합 100 |
| 텍스트 대비 후보 6쌍 | PASS | 기본 텍스트/흰색 14.10:1, 보조 텍스트/캔버스 7.24:1, 링크/연파랑 강조 5.81:1, 오류/흰색 7.04:1, 성공/흰색 6.17:1, 경고/흰색 6.51:1 |
| 입력 경계 후보/흰색 | PASS | 4.76:1 (실제 UI 검증 별도) |
| 보상 합성 예시 | PASS | 60+40=100 C점; 중복 실행 시험은 아님 |
| 새 문서만 생성 | PASS | 현재 7개 설계 문서, 검사보고서는 별도 추가; 제품 소스 없음 |

총 19개 검사 PASS. 제품 실행·코드 수정·커밋·PR·배포·계정 연결 0건. 실제 운영 수용시험 미실행.

## 패키지 구성
신규 설계/검증 문서 8개, 원본 v3.0 파일 22개를 `baseline/`로 포함(원본 바이트 보존). ZIP 무결성과 원본 일치는 생성 후 별도 검사. 아래 원본과 새 문서 해시를 통해 재검증 가능.

- `baseline/cheonsang_master_v3.0.md` — `260605237376d27f2b5dae30e37cc1e72de0def54e0d58c0152bcda15cd0bf60`
- `baseline/cheonsang_validation_v3.0.md` — `1a18bb9678a38744e7e259b2682c083b249cfdccf451be03cb29f242cabb9168`
- `baseline/references/cheonsang_autonomous_foundation_v2.0.md` — `48539f594400f90bcf17098ccc9d53194cda9c8c3d78da7a52485d72c1f6ef1b`
- `baseline/references/cheonsang_career_on_ux_v2.15.md` — `f8de8d16389d84738f23c7aa44bfeae049735d106530da73944806a85d4edc40`
- `baseline/references/cheonsang_corporate_charter_v2.9.md` — `bb50a1f6c27b165a9b41ea66850ed0caef80c0eb7e5d7e2a1f3a3f289b9938bc`
- `baseline/references/cheonsang_deep_practice_v2.5.md` — `d83178fce8c3a4e7d6a4e8923914ba51697bc7f856e67ca1653cc7ea3ccaed16`
- `baseline/references/cheonsang_design_audit_v2.8.md` — `819f5eb6136b4380b6ba473ba871bf28d1206842c8a10e3aa3ce338970974e28`
- `baseline/references/cheonsang_division_charter_v1.1.md` — `14ab5e9f77936471a08d698333dc49d9507526d3e2252f52fe1e946eab2cc115`
- `baseline/references/cheonsang_evidence_foundation_v2.2.md` — `94e1efd1106426e17168405e63615bc584040b4606a296cadea7e9e4d1ab3311`
- `baseline/references/cheonsang_governance_foundation_v2.1.md` — `24b4120b0c849647512624db3d872c8898a18ecc23738a3d62205988f316c908`
- `baseline/references/cheonsang_integrated_operations_v2.14.md` — `c70c01a24ebfc4f13c80a2926910c4c1688768731d3fa5fc22fdf371c955978b`
- `baseline/references/cheonsang_integration_readiness_v2.7.md` — `03f0b0f0b82fbe511ba0e8a5e890555699ca3b23afefbe6f5914ccebd0dd9d68`
- `baseline/references/cheonsang_internal_tooling_v2.6.md` — `18a2472c422cf735090e3f0d2098e8c5018ea8ac131f3bbc902648cf4f62db9e`
- `baseline/references/cheonsang_operating_charter_v1.2.md` — `d6eeaf6e43db91070d119ba0905f7afe03758788a2df32e4b12ff18c6abe1e60`
- `baseline/references/cheonsang_operations_foundation_v2.3.md` — `cad7e00d585ecfccec0c2c2470ef9213e332079553eeed6bcb1c9ff270ec30c8`
- `baseline/references/cheonsang_org_v1.0.md` — `5c9bdca846c0baab0a4468505ec847e3b98acd744e328bd7145cc75373cfcc81`
- `baseline/references/cheonsang_organization_staffing_v2.10.md` — `e74a191c01a0f98b1eeb3ab0d1b57689fcb23ca6b7ea8e31f6d9bd331709642e`
- `baseline/references/cheonsang_organization_v1.1_plan.md` — `1afa6415d7819efb005a419fa740de175c02aef2c672fb4ca2ad8f5e37ca874e`
- `baseline/references/cheonsang_practice_manual_v2.13.md` — `82a7650d2712efe858eafcfd8b9f3a86cf6292cfc5ad9725704ad43cf3b0bb27`
- `baseline/references/cheonsang_professional_standards_v2.4.md` — `a6aac512e23a86d24b8f7dfb6ad4d83263217adfb5344dc88830c7c2e188f89d`
- `baseline/references/cheonsang_role_competency_v2.11.md` — `86ad44b97924004b877833439c17622072cf60666e9cecfceccd2a5212674dd0`
- `baseline/references/cheonsang_service_selection_v2.12.md` — `b3afad22d6685e47ae6ff13e5855875853944b75a096c73301ac0b607dcbd4af`
- `00_README.md` — `25efa1b61c80b033db824838707bfb11132ab0ed3367d22bb877c7aab37b3684`
- `01_final_audit.md` — `2eda2a25d0f7182bb7cd3fe76975a293a1d25037e3186abd785dd489b399ad36`
- `02_staff_academy.md` — `020475156ae86cac0aab647c4923580fe96d4d7d86ca217062b2f79f1b2e3038`
- `03_brand_ux.md` — `b5abad61af8734b0ed43fbc6f4c1d4399e9cb4c796753db3be57c7e91a9d3cec`
- `04_management_controls.md` — `513cd77fd32096aadbd1dc182b152675adbc60f9a34e1d913478966bbb34f29f`
- `05_architecture_handoff.md` — `a2020309a20f2b1ac70f7971bd672faaa8c48cb1c5ef860b5c9b86c158ac15e5`
- `06_tabletop_and_gate.md` — `585800c6dd61476ed886f43e2b4c8f0482e5beff8a0bf56bd55b136871619cb1`
