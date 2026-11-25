# 천상천하유아독존 — 전문직무·기술선정·외부 업무문화 v2.4
기준일: 2026-11-24 | 상태: 설계 제안, 실행/성과 검증 전

## 1. 적용 범위
v2.3의 13개 책임 조직, 150명 목표 프로필, 27개 업무 계약을 유지한다. 이 문서는 각 조직의 전문 업무 기준을 보완한다. 가상 증권시장 폐기, 실측 데이터, 가상 급여 분리, 추가 현금지출 0원 목표, 위임 범위 내 자율 실행, 커리온 공식 기록과 개인 데이터 분리를 유지한다. 실제 기업의 사례는 참고 모델이지 그 기업과 동일한 규모·규제·성과를 주장하는 근거가 아니다. 현행 커리온 소스, 실행 환경, 연결 권한 및 구독 한도를 직접 검사하기 전 기술 이전이나 배포를 확정하지 않는다.

## 2. 전사 의사결정 표준
모든 중요한 기술·도구·업무 방식의 채택에는 결정 기록(DEC/ADR/MDR)을 남긴다. 경미하고 가역적인 선택은 간소화된 업무 기록으로 처리한다. 위험 또는 부서 간 영향이 큰 변경은 기존 위임전결·합의 규정에 따른다.
필수 필드: 결정번호, 사업/업무번호, 기안자·책임자·검토자, 요구사항, 현행 기준선, 대안(현행 유지/비개발 포함), 제약, 선정 기준 및 가중치, 출처·확인 시각·버전, 측정 환경과 원본 결과, 채택/기각 이유, 비용·권리·보안 검토, 실패/철수 조건, 복구 방법, 재검토일, 시행 정책 버전. 결정 전 예측과 시행 후 관측은 구분한다. 발행 후 변경은 새 버전으로 연결한다. 근거가 부족한 항목은 미측정, 승인되지 않은 방식은 후보로 표시한다.

## 3. H 기술개발센터 — 기술 스택 후보와 근거
현행 코드 유지가 기본 후보. 아래는 추가 비용과 운영 복잡도를 낮추는 초기 아키텍처 후보이며 확정 스택이 아니다. 초기 1~2 워커와 단일 호스트 가정은 부하 시험으로 검증한다.

| 영역 | 우선 후보/선정 이유 | 비교 대안 및 전환 조건 | 수용 검증 |
|---|---|---|---|
| 웹 UI | 기존 React/Next.js·TypeScript를 사용 중이면 재사용; 인터페이스 및 타입 공유 | Vue/Svelte, 신규 프레임워크는 유지보수/접근성 이점 증명 시 | 기존 기능 회귀, 접근성, 빌드, 로딩 성능 |
| 백엔드 | 현행 언어/프레임워크 유지, 모듈러 모놀리스 우선; 업무·결재·기억의 경계 명확화 | NestJS는 TS 기반 통합이 유리할 때; Spring은 기존 Java 자산/트랜잭션 요구가 클 때; Go/Rust는 측정된 병목·메모리 요구가 있을 때 | API 계약, 트랜잭션, RAM/CPU, 장애 복구, 유지보수 비용 |
| AI/데이터 처리 | 기존 런타임 우선, Python/FastAPI는 데이터·모델 라이브러리 및 OpenAPI 계약이 필요할 때 독립 워커 후보 | Node 워커로 충분하면 추가 런타임 없음; Python 도입은 의존성/운영비 비교 | 실제 샘플, 구조화 출력 검증, 오류·쿼터 대응 |
| 저장소 | 기존 SQLite가 적합하면 로컬 단일 쓰기 조정 및 백업으로 시작 | PostgreSQL: 다중 동시 쓰기·원격 접속·강화된 DB 권한 관리가 필요할 때 | 실제 쓰기 경합·지연·복원·권한 격리, 데이터 유실 0 시험 |
| 작업 큐 | DB 내 영속 작업 테이블 + transactional outbox, idempotency, lease/heartbeat | Redis/BullMQ 또는 브로커: DB 큐 한계가 확인된 후; Kafka는 스트림 재생/다중 소비 요건이 입증될 때 | 중복 이벤트, 워커 강제 종료, 재시도·복구, 외부 실행 불명 시 대사 |
| 일정/가동 | OS 작업 스케줄러 + 기존 런타임 스케줄러, 중복 실행 방지 | 상시 서버/워크플로 런타임은 가용성 필요와 비용을 확인 후 | 재부팅·절전·오프라인 복구, 마감 및 타임존 |
| AI 모델 | 공식 허용 실행 경로별 어댑터, Codex/Claude 등 후보를 직무별 동일 과제로 비교 | 다른 모델/로컬 모델은 품질·권리·RAM·한도 비교 후; 웹 구독이 API 권한이라는 가정 금지 | 실제 실행/종료 코드, 산출물, 정확도, 한도, 사용 비용, 외부 행동 권한 |
| 지식 검색 | 메타데이터·권한 필터 + 키워드/전문검색 우선 | 임베딩·벡터 검색은 누락 개선이 입증될 때; 개인정보 외부 전송 별도 승인 | 정답 있는 검색셋, recall@k, 권한 누출 0, 정정 반영 |
| 협업/CI | Git, 기존 GitHub, PR 및 자동 시험; Git worktree로 작업 분리 | 다른 CI는 한도·관리성 비교 후 | 재현 빌드, 분기 격리, 회귀/보안 시험 |
| 테스트 | 언어별 기존 단위 테스트 + 통합 테스트 + 브라우저 E2E(Playwright 후보) | 기존 도구가 충분하면 유지 | 핵심 업무 흐름, 중복 지급, 승인 우회, 개인/회사 격리 |
| 운영/관측 | 구조화 로그·작업 실행 ID·DB 지표, 로컬부터 시작 | OpenTelemetry/Prometheus/Grafana는 운영 복잡도 대비 필요 확인 | 작업 지연·실패·복구·자원 사용, 비밀정보 로그 차단 |
| 디자인/영상 | Figma/Canva 연결 가능 범위, Blender/FFmpeg 등 로컬 후보 | 다른 도구는 라이선스·표현 품질·제작 시간 비교 후 | 원본 및 라이선스 기록, 실제 렌더 확인, 접근성·브랜드 검수 |

### ADR 채점 기준 (초기 정책 후보)
요구 적합성 25, 안정성·보안 20, 유지보수·기존 호환 15, 실제 비용·한도 15, 성능·자원 10, 운영·복구 10, 이식성·종속성 5. 각 기준 0~5 척도에 측정 근거 연결; 미측정은 0점이 아니라 N/A. 권리/예산/보안/데이터 격리 필수 기준을 통과하지 못하면 점수와 무관하게 기각. 유사한 선택 간 작은 차이는 현행 유지 우선. 구체 기준선과 임계치는 실측 후 확정.

### 개발 SOP
요구·수용조건 → 기존 코드·비개발 대안 → RFC/ADR(필요시) → 격리 구현·테스트 → 실제 PR 검토 → CI 및 보안 검사 → 위험도별 배포 승인 → 관측·롤백 → 결과 및 기술 지식 등록. 단순 수정은 경량 기록. 작성자와 최종 독립 검수자 분리. DORA의 현행 지표를 팀 단위로 측정(변경 리드타임, 배포 빈도, 실패 배포 복구시간, 변경 실패율, 배포 재작업률); 코드 줄 수/PR 개수로 개인 평가 금지. SLO·오류 예산은 실제 서비스 기준선이 있을 때 설정. 오류 예산 소진 시 위험 변경을 제한하고 신뢰성 개선 우선. 장애 회고는 비난 대신 원인, 완화, 재발 방지, 책임자와 검증일 기록.

## 4. 전 조직 전문 업무문화와 직무별 학습 계약
다음 표에서 참고 원문은 7절 출처와 연결한다. 각 부서는 업무 방식마다 채택 이유, 적용 범위, 반려 기준, 증빙, 측정 계획을 등록한다. 사례를 복사하지 않고 문제와 결과를 비교한다.

| 조직 | 참고 기준/외부 문화 | 도입 이유 및 실제 업무 | 공식 기록/검증 | 학습·실험 과제 |
|---|---|---|---|---|
| A 대표이사실 | Amazon Day 1, Working Backwards [S1] | 고객 가치와 되돌릴 수 있는 결정 우선, 비가역 위험은 별도 승인 | 경영결정서/대안/예측/실제 결과 | 과거 전략 실패 재평가, 사업별 투자·철수 사례 |
| B 경영전략·운영 | Toyota TPS, GitLab 문서 기반 운영 [S2,S3] | WIP 제한·병목 제거·단일 DRI, 업무 대기와 승인 대기를 분리 | 운영계획·병목 보고·위임 규정·처리시간 | 큐 지연 원인, 업무 절차 간소화 전후 실험 |
| C 세계전략연구소 | OECD 전략적 미래예측, AAPOR 조사 공개 기준 [S4,S5] | 가설·시나리오·표본·편향·반대 근거, 미래 예측과 사실 분리 | 연구설계서·원자료·방법·예측 검증 | 경제·사회·심리·정책·문화 교차 연구, 재현성 평가 |
| D 공모전사업 | 대회별 공식 공고/심사기준/FAQ·결과, GOV.UK discovery 참고 [S6] | 주최자 목적·자격·평가표·제출 형식·AI 규정 검증, 비개발 해법 포함 | 공고 원문 버전·평가 대응표·참가/철수 결정·실제 제출 결과 | 역대 공개 수상작과 비수상 사례(접근 가능할 때), 모의 심사 편향 검토 |
| E 트렌드사업 | TikTok Creative Center, YouTube Analytics, Meta Reels [S7-S9] | 실제 숏폼 관측·성장 기준선·표본·문화 맥락; 인과 가설 검증 | 영상 관측서·실험계획·24h/7d 결과·실패 기록 | 성공/저성과 영상 비교, 도입·편집·음향·밈 확산 실험 |
| F 일반사업 | Working Backwards, GOV.UK 사용자 연구, Design Council [S1,S6,S10] | 문제 발견부터 수요 검증, 비개발 대안, 작게 실험하고 확대/철수 | PRD·고객 인터뷰·실험·단위경제·수용기준 | 실제 사용자의 불편 검증, 프로토타입 전후 행동 비교 |
| G 크리에이티브 | Double Diamond, GOV.UK Design System, Toss Tech 디자인 자료 [S10,S11,S12] | 발산/수렴, 시각·음향·사용성·브랜드 맥락, 독창성과 접근성 | 크리에이티브 브리프·시안 대안·권리 증빙·검수서 | 구성·타이포·모션·영상 연출 재현 실험, 실제 사용자 피드백 |
| H 기술개발 | Toss, GitLab, Google SRE, AWS ADR, DORA, OWASP [S3,S12-S17] | 선택 근거·테스트·안정성·협업·회고를 기본 문화로 | RFC/ADR·PR/CI·테스트·장애 회고 | 비교 구현·부하 시험·복구 훈련·기술 세션 |
| I 재무회계 | IFRS 개념체계 [S18] 참고 | 실제 증빙·대사·관리회계·기회비용, 실제 원화와 가상 화폐 분리 | 장부·예산·손익·현금흐름·예측 편차 | 원가 배부·손익분기·투자 대안·대사 오류 탐지 |
| J 독립 감사 | IIA 3선 모델, NIST AI RMF, OWASP [S17,S19,S20] | 위험 기반 독립 검수, 권한/증거/규정 적합성; 자기 승인 금지 | 감사 계획·발견사항·시정·재검증 | 허위 출처·중복 보상·데이터 누출·권한 우회 시험 |
| K 영업·홍보 | Amazon 고객 중심, YouTube/Meta 공식 성과 정의 [S1,S8,S9] | 실제 고객/채널 반응, 창작과 배포 구분, 과장 홍보 금지 | 리드·동의/요구사항·콘텐츠 기획·게시 증빙·성과 분석 | 타깃별 소재/포맷 비교, 실제 고객 유입/전환 추적 |
| L 정보자산 | 국가기록원 표준 목록, NARA ERM [S21,S22] | 기록 생애주기, 분류·검색·정정·보존·접근권한, 지식 출처 | 기록물 분류표·정정 이력·보존/폐기·검색 평가 | 기억 충돌·정정 전파·백업 복원·권한 격리 시험 |
| M 인사·플랫폼 | CIPD 증거 기반 인사, GitLab 제품 프로세스 [S23,S24] | 직무 역량·검증된 기여·독립 평가, 내부 사용자 개선 | 직무기술서·평가표·가상 지급 원장·개선 요청 | 기준 과제·직무 적합도·개선 전후 효과·이의 제기 |

D 공모전의 실제 기준은 각 공식 주최기관 자료가 우선이며 일반 연구방법이 공식 심사기준을 대체하지 않는다. I의 참고는 IFRS 준수 인증을 뜻하지 않는다. J의 AI 평가·감사는 법적/외부 전문가 감사로 표현하지 않는다. L의 참고 역시 법정 공공기관 기록관리 의무 준수 주장이 아니다.

## 5. 외부 연구 및 학습 자동화
- L은 출처 레지스트리(source_id, 기관, 원문 URL, 확인 시각, 적용 직무, 권리, 신뢰·상태, 재검토일)를 관리. 최신 공식 원문을 우선하고, 컨퍼런스는 실제 열람/시청 범위를 기록한다. 영상의 공개 메타데이터만 봤다면 영상 분석 완료로 표시하지 않는다.
- 직무별 연구는 매주 또는 실제 과제/도구 변경/오류 발생 시 큐에 생성. 업무에 도움이 되지 않는 반복 연구는 중지. E의 빠른 트렌드 연구는 데이터·도구 한도 내 별도 주기. 연구/제작/검수의 실제 실행 증빙을 남긴다.
- 스킬 승격: 발견 → 방법/조건 기록 → 실제 사례로 재현 → 독립 검토 → 제한 적용 → 전후 효과 검증 → 승인된 버전 등록 → 재검토 또는 폐기. 모델 내부 가중치 학습이나 인간 수준 전문성 획득을 자동으로 주장하지 않는다.
- 전문직 평가: 실제 과제 정확성, 완성도, 제약 준수, 대안 판단, 검증 가능성. 팀별 기준 과제를 버전 관리하고 모델 교체 시 재평가. 다른 모델/세션 비교와 실제 사람 평가를 구분한다. 감각은 내부 루브릭(맥락 적합성·독창성·완성도·전달력)과 외부 실측 반응을 분리 기록한다.
- 커리온 레지스트리: practice_registry, source_registry, decision_record, technology_candidate, benchmark_run, skill_version, role_competency, learning_run, adoption_review. 기존 객체 중복 여부를 먼저 확인. 개인/기업 워크스페이스 필터 및 감사 이력 필수.

## 6. 구현 전 검증과 우선순위
1. 실제 커리온 저장소/패키지/스키마/실행 경로 인벤토리(비밀정보 제외) 및 보존할 기존 기능 확인.
2. H: 동일한 업무로 현행 스택과 필요한 대안만 비교. 동일 장비·데이터·조건, 재현 가능한 명령, 오류 및 한도 기록. 별도 비교 브랜치에서 실험.
3. D/E/K: 공식 공고 1건, 접근 가능한 영상 1건으로 근거→업무→검수→기록 수직 실증. 외부 제출/게시 권한 별도.
4. L/J/M: 기록물 정정·기억 격리·독립 승인·성과 중복 방지 실증.
5. 검증 결과에 따라 채택 및 재검토 결정. 이후 직원별 150개 직무 프로필 상세화(이 문서는 전체 부서의 전문 기준이며 개별 프로필 생성 완료가 아님).

## 7. 참고 원문 (2026-11-24 검색 확인)
- S1 Amazon/AWS Day 1: https://aws.amazon.com/it/executive-insights/content/how-amazon-defines-and-operationalizes-a-day-1-culture/ — 고객 중심, 의사결정 가역성.
- S2 Toyota Production System: https://global.toyota/en/company/vision-and-philosophy/production-system/ — 낭비 제거, jidoka.
- S3 GitLab Engineering Principles: https://handbook.gitlab.com/handbook/engineering/development/principles/ — 개발 원칙, 아키텍처 흐름.
- S4 OECD Strategic Foresight Toolkit: https://www.oecd.org/en/publications/foresight-toolkit-for-resilient-public-policy_bcdd9304-en.html — 가정 검토, 시나리오, 스트레스 테스트.
- S5 AAPOR Disclosure Standards: https://aapor.org/standards-and-ethics/disclosure-standards/ — 공개 조사 방법의 투명성.
- S6 GOV.UK User Research: https://www.gov.uk/service-manual/user-research — 단계별 사용자 연구.
- S7 TikTok Creative Center: https://ads.tiktok.com/help/article/about-the-creative-tips-finder — 공개 트렌드/창작 참고 자료.
- S8 YouTube content performance: https://support.google.com/youtube/answer/12220281 — 쇼츠 지표 정의.
- S9 Meta Reels features: https://about.fb.com/news/2023/04/instagram-reels-trending-audio-and-gifts-updates/ — 릴스 트렌드 및 시청시간 지표 소개, 현재 API/계정 접근은 별도 확인.
- S10 Design Council Double Diamond: https://www.designcouncil.org.uk/resources/the-double-diamond/ — 디자인 탐색과 수렴.
- S11 GOV.UK Design System: https://design-system.service.gov.uk/ — 연구 기반 재사용 디자인 패턴.
- S12 Toss 개발문화: https://toss.im/career/article/next-developer-2023-culture ; 기술 블로그 https://toss.tech/ — 기술 교류 및 실무 사례.
- S13 Google SRE Error Budget: https://sre.google/workbook/error-budget-policy/ — 안정성 예산 및 정책 예시.
- S14 AWS ADR: https://docs.aws.amazon.com/prescriptive-guidance/latest/architectural-decision-records/best-practices.html — 결정 변경 이력 보존.
- S15 DORA metrics: https://dora.dev/guides/dora-metrics/ — 현행 5개 전달 성과 지표.
- S16 GitHub CI: https://docs.github.com/en/actions/get-started/continuous-integration — 자동 CI 워크플로.
- S17 OWASP ASVS: https://owasp.org/projects/asvs/ — 보안 검증 요구사항.
- S18 IFRS Conceptual Framework: https://www.ifrs.org/issued-standards/list-of-standards/conceptual-framework/ — 재무 보고 개념.
- S19 IIA Three Lines Model: https://www.theiia.org/en/content/position-papers/2020/the-iias-three-lines-model-an-update-of-the-three-lines-of-defense — 독립 감사 및 거버넌스.
- S20 NIST AI RMF Govern: https://airc.nist.gov/airmf-resources/playbook/govern/ — 위험 관리 및 독립적 검토.
- S21 국가기록원 공공표준 목록: https://www.archives.go.kr/next/newdata/standardCondition.do — 전자기록관리 관련 표준 목록.
- S22 NARA ERM Requirements: https://www.archives.gov/records-mgmt/policy/universalermrequirements — 전자기록관리 요구사항.
- S23 CIPD Evidence-based practice: https://www.cipd.org/en/the-people-profession/the-profession-map/explore-the-profession-map/core-knowledge/evidence-based-practice/ — 데이터·근거 기반 인사.
- S24 GitLab Product Processes: https://handbook.gitlab.com/handbook/product/product-processes/ — 제품 운영 및 자원 배분.
- S25 SQLite Appropriate Uses: https://www.sqlite.org/whentouse.html — 동시 쓰기·클라이언트 서버 선택 기준.
- S26 FastAPI Features: https://fastapi.tiangolo.com/features/ — OpenAPI/데이터 검증 기능.

상태: 외부 공개 자료 기반 전문 기준 및 기술 후보 설계. 실제 도입·벤치마크·자동화 실행·성과는 아직 검증하지 않았다.
