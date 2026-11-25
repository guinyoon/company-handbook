# 05 — 개발 착수용 논리 아키텍처 및 작업 인계
상태: 설계 후보. 제품 소스 작성·수정, 브랜치/PR/커밋, 마이그레이션, 배포, 서비스 실행 없음. 외부 계정 연결 금지 상태 유지. 물리 스키마, 실제 API 경로/코드, 최종 ADR은 G0 현행 확인 후 확정한다.

## 1. 실제 확인한 현행 기반
원격 GitHub 연결의 읽기 전용 호출(2026-11-25): `sunwoo162/chwippo`, repository ID 1447830796, private, master, 소유자 유형 User. 저장소 변경/이전 금지. 아래 원격 파일의 내용 및 blob SHA를 확인했다. 브랜치 HEAD 고정 및 모든 소스/DB 전수 검토는 미실시. 원격 브랜치의 파일 내용과 실제 배포/로컬 변경을 동일시하지 않는다. Desktop Commander의 등록된 장치는 모두 Offline으로 확인되어 로컬 미푸시 코드와 DB는 접근 불가.
| 파일 | blob SHA | 관측 내용 |
|---|---|---|
| [README.md](https://github.com/sunwoo162/chwippo/blob/master/README.md) | f77c5852edb0000587a2ab4650a814fd6fa7008f | 개인 서비스, 계정/스톱워치/경제/리그/학습·기회/PWA, 데이터 디렉터리, 이설 연동 및 배포 한계 |
| [package.json](https://github.com/sunwoo162/chwippo/blob/master/package.json) | 344a8414e75ee980320f9563c6d8a99da8d36678 | Node >=22.13, Next 16.3.4, React 19.2.6, Drizzle 0.45.2, TS 5.9.3, Tailwind 4, 테스트/빌드 명령 |
| [AGENTS.md](https://github.com/sunwoo162/chwippo/blob/master/AGENTS.md) | 1230fe2b643bfce49663c66b3419141ab452b7ec | 기존 경제·시간·권한 규칙 보존, 실제 API/계정 연결과 가상 게임 구분, 경로 및 인계 절차 |
| [HANDOFF.md](https://github.com/sunwoo162/chwippo/blob/master/HANDOFF.md) | 0c11f31bb4233620f0897e70445fa47a17f7a3d7 | 11/20 이후 갱신 여부 미확인, 과거 코드/배포 시험·브리지·수신함·이설·개발 브랜치 기록. 과거 섹션 간 상태 차이 존재 |
| [docs/DEPLOY-SCHOOL.md](https://github.com/sunwoo162/chwippo/blob/master/docs/DEPLOY-SCHOOL.md) | 1d46055a5be210c6cb280a4ab4a15d0a7b7abace | Node 단일 서버 및 SQLite/증빙/백업 경로 등 과거 배포 지침 |
| [drizzle.config.ts](https://github.com/sunwoo162/chwippo/blob/master/drizzle.config.ts) | c2b2f34376984744343453838ce66658ad9d9b6a | sqlite dialect, db/schema.ts, drizzle 디렉터리 |

README/HANDOFF의 과거 테스트·배포 수치를 이번에 재검증하지 않았다. 운영 데이터 및 비밀값 조회 없음. 실제 서비스 연결 상태, 현재 학교 서버 사용 허가 및 안전한 회사 운영 위치는 G0 확인사항. G0에서 AGENTS/HANDOFF의 최신 내용과 실제 git 상태/commit, package lock, schema, migrations, auth, PWA cache, contest bridge, cron, CI, backup, 실제 데이터 분류를 확인한다. 존재를 확인하지 못한 파일은 가정하지 않는다. 개인 게임형 연습 상대와 기업 AI 직원의 신원 및 성과 표시 기준은 구분한다.

## 2. v1.0 프로토타입과 기존 기능 활용
기존 `천상천하유아독존_AI회사_v1.0.zip`의 파일 목록과 README를 직접 확인. 55개 항목, Python 기반 로컬 인증/단일 실행기/SQLite, 모듈과 테스트 존재. 이번에 코드 전체 재검사/실행 시험은 하지 않음. v2.8의 과거 보고를 실측으로 재사용하지 않는다.
| 기존 자산 | 분류 | 계획/차단 조건 |
|---|---|---|
| 개인 계정·학습·가상경제·랭킹·증빙 | 보존 | 별도 개인 영역, 기존 규칙/테스트/데이터 변형 금지. 회사 회계와 섞지 않음 |
| 이설 공고 수신, 브리지, 공용 기회 | 재사용 후보 | 공개 원문/출처/공고 버전만 투영, 실제 배달 및 권한 확인. 개인 지원서·프로필 이동 없음 |
| 기존 공모전 초안/검수·캘린더 | 검토 후 재사용 | 현재 개인 계정 소유권, 호출 비용, AI 규칙, 기업 승인 유형과 정합성 점검; 기존 개인 기능 유지 |
| v1 company_core/company_ops/governance | 정책/설계·테스트 재사용 후보 | 기존 8/12 역할/운영자 모델과 새 14/163 매핑, 증빙 재검증, 이중 쓰기 금지 |
| v1 workers/scheduler/providers | 격리 런타임 참고 | demo/로컬 모델·단일 실행기 및 기존 장애 처리 비교, 공식 Codex/Claude 등 실제 어댑터 검증 후 재사용 결정 |
| v1 engineering/studio/marketing/commerce/enterprise | 기능·도메인 참고 | 승인·증빙·권리·거래·도구의 필요한 부분만 차용, 현재 제공되는 기능을 확인. 데모/수기 실적 이관 시 provenance 유지 |
| v1 dashboard | 보존 참고 | 읽기 전용 모니터; 신 Corporate UI 및 AI 공용 정책으로 대체 후보. 기존 runtime 직접 쓰기 금지 |
| 가상 자본시장/COX | 폐기 요구 | 실제 코드 존재 여부 미확인. 발견해도 개인 학습 기능과 혼동 금지. 활성 기업 백로그 제외 |

## 3. 아키텍처 선택 초안 (ADR 후보)
- ADR-01: 기존 Next/TS/React·Drizzle 활용, 모듈형 단일 기업 앱/서비스부터. 별도의 전사 SaaS 복제·마이크로서비스/Kafka/K8s/Rust/Go/벡터 DB를 기본 도입하지 않음. 현재 스택이 적합한지 G0 확인 후 최종 결정. 초기 1 워커와 정형 데이터면 SQLite 후보. 실제 잠금 경합, 조회 p95, 동시성, 운영 요구가 입증되면 PostgreSQL 등 비교.
- ADR-02: 개인/기업 서버 권한 경계 우선. 별도 Enterprise SQLite 파일 및 파일 루트, 기업 전용 인증 스코프/실행자, 백업, 검색 인덱스와 캐시, 서비스 워커. 공통 UI 컴포넌트와 검증된 공개 공고만 공유 가능. 기업 UI는 별도 앱/경로 후보 중 G0로 선택; 단일 로그인 UX라도 서버에서 양쪽 자격을 재검사. 개인 앱 운영 프로세스에서 기업 워커와 관리자 비밀에 접근 불가하게 구성. 초기에 별도 실행 환경 권장, 학교 VM 기업 사용은 허가 전 금지.
- ADR-03: 업무 상태의 단일 원본은 Enterprise 정책 서비스/DB, 실행기는 작업 패킷을 받아 결과·증빙을 제출. Python v1.0 직접 DB 쓰기를 병행하지 않음. 변경+outbox 동일 트랜잭션, durable queue, dedup, lease generation, retry, 결과 대사. 실제 외부 효과는 별도 기록. 메시지 전달은 초기 조회/폴링 또는 SSE 비교; Talk 실시간 고도화는 실제 병목 확인 후. Kafka/Redis 요구는 측정 근거 필요.
- ADR-04: 모든 호출은 인증된 principal→정책 검사→업무/승인 버전→스코프/쿼터→격리 도구 브로커→실제 결과 대사→증빙. 모델은 정책·비밀·배포 관리자 아님. UI와 AI용 API/MCP는 같은 비즈니스 규칙. 외부 효과는 초기 금지; read-only 공식 공급자 호출 실증부터. 개인 ChatGPT 웹 계정 자동화 및 대체 계정 한도 우회 금지.
- ADR-05: GitHub는 기술 원본과 리뷰의 저장소. 커리온은 DRI/요구사항/승인/테스트 증빙과 참조만. 비개발 부서는 커리온·전문 저장소 사용. 무료 private 보호 제한은 별도 credential 및 운영자 병합으로 보완; 플랫폼의 실제 보호가 미검증이면 에이전트에게 push/merge 제공하지 않음.
- ADR-06: 문서·근거·파일 원본은 명시 자산 저장소. 기업 기억은 접근 필터→유효 버전→텍스트/메타데이터 검색부터. 정정 시 영향·캐시 삭제·알림 ACK. 벡터 사용은 실제 검색 평가에서 유의미한 개선이 있을 때만.

구조: 사람/AI 작업 인터페이스 → 인증/정책/업무 API → 논리 모듈 (Identity, Tasks, Office, Knowledge, Quality, Business, People, Finance, Audit, Security, Tools) → Enterprise DB 및 증빙 저장소. 별도 실행기(로컬 격리) ← 영속 실행 큐 → 모델/도구 브로커 → 공식 서비스. 외부에서 돌아온 자료는 신뢰하지 않는 입력. 실제 비밀은 브로커의 관리 영역에만. 원본과 정책/작업 버전은 분리 저장.

## 4. 논리 객체 및 제약 (물리 테이블/SQL 아님)
| 객체 묶음 | 관계 및 무결성 |
|---|---|
| Workspace/Principal/RoleSlot/Employee/Assignment/Delegation | workspace+resource 범위 검증; role slot과 직원 불변 ID 분리, 활성 배치 및 직급/자격/권한의 이력, 기간 유효성, 권한 회수 |
| Opportunity/Project/Task/Dependency | 원천+외부 ID/공식 URL+버전 중복키; 단일 DRI, 부모 예산, 순환 의존 차단, 상태·outcome·외부 효과 분리 |
| Event/Outbox/Run/Attempt | event ID 유일, 작업+시도 구분, lease owner/generation/expiry, 상태와 outbox 원자성; 오래된 실행자의 결과 거부 |
| Message/ServiceRequest | 채널/스레드/순번, 권한, 원문 참조, 수락/이관/완료, 메시지 중복·순환 방지, 읽음≠수락/승인 |
| DocumentVersion/Approval/Review | 발행 버전 불변, 승인 대상·버전·권한·기한·범위 고정, 검수자 충돌 검사; 필수 UNVERIFIED/FAIL은 관련 실행 차단 |
| ExternalAction/Receipt | action idempotency key, 요청/응답/실제 효과 증빙, unknown 자동 재시도 금지, 대사 이후 전이 |
| Asset/Evidence/Source/Claim/Memory | 원문·정본 위치·파일 버전·분류·유효기간·권리·소유자·대체 담당, 사용 계보/정정 링크; 검색 전 ACL, 파일 직접 조회도 동일 |
| Skill/Tool/Connector/Quota | 버전·검증 상태·행위별 capability·권한·단위·예약/실측·만료·비용 차단·대체; 비밀값 대신 참조 |
| LedgerEntry/RewardEntry/Assessment | 실제 KRW와 가상 C점 별개 저장/집계, 원본 증빙·정정·중복키·독립 승인, 미확인 null |
| Incident/Audit/Decision/PolicyVersion/CalendarEvent | 변경 전후·근거·권한자·영향·재개·시정, J 독립 접근, 공식 기한 및 내부 마감 구분; 정책 버전 불변 |

모든 객체: 안정 ID, workspace, 소유자, 생성/관측/수정 시각(UTC 저장, KST 표시), 기대 버전, 정책 버전, 접근 분류, 원본/증빙 참조. 외부 원본의 개인정보·비밀을 불필요하게 복제하지 않음. 실제 마이그레이션은 기존 schema와 제약·WAL·백업 검사 후 설계. 교차 워크스페이스 외래 참조와 무단 상위 객체 접근 차단. 같은 업무의 두 개 원본 금지.

## 5. 논리 명령·이벤트 계약
| 명령(이름 후보) | 사전 조건 / 결과 |
|---|---|
| discoverOpportunity / qualify / createTask | 원천·중복키·적격성·권한; 등록/중복/보류/미진행 근거 반환 |
| acceptRequest / assignTask / requestHandoff | 실제 주체 자격·스코프·예상 버전·WIP; 책임·기한·수락 기록 |
| claimRun / heartbeat / recordCheckpoint / finishAttempt | lease 세대·만료·한도 검사; 재개/차단/실패/증빙 기록 |
| requestReview / recordReview / closeTask | 작성자-검수자 분리·버전·필수 검사, 실제 외부 효과와 독립 종결 |
| requestApproval / decide / revoke | 대상 버전/기획·출품 유형/권한자/기한; 철회·만료 시 재사용 금지 |
| prepareExternal / dispatchExternal / reconcile | 행위별 위임 및 최신 승인·검수·비용, unknown 대사; 초기 dispatch 비활성 |
| queryKnowledge / correctClaim / acknowledgeCorrection | 선행 ACL·유효 버전, 정정 계보/영향/ACK |
| grantScope / revokeScope / containIncident / resume | 별도 적격 승인자 및 감사; 격리/복구 실효 확인 |
| reserveQuota / reconcileQuota / recordLedger / awardContribution | 실제 한도/비용 확인, 원장·중복키·정정·독립 승인 |

명령 공통 입력: 대상 ID/기대 버전·업무·목적·payload·idempotency key(변경/효과)·승인 참조. 실제 principal/스코프는 서버 인증에서, 모델이 선언한 신원은 무시. 출력: status=success/blocked/denied/conflict/unknown/error, 현재 버전, 이유 코드, 다음 허용 행동, 증빙 참조. 이벤트 예: opportunity.changed, task.qualified, request.accepted, approval.revoked, review.failed, run.lease_expired, action.unknown, knowledge.corrected, quota.exhausted, incident.contained. 이벤트 소비는 멱등; 발행이 실제 외부 효과 또는 사람 결재 아님. 실제 API URL/스키마/언어별 구현은 G0 이후.

## 6. 개발 백로그 및 검증 순서
| 작업 ID | 목표 및 선행 | 수용 기준/참조 |
|---|---|---|
| PRE-01 | 회사 조직 소유권·계정·실제 권한·무료 기능 확인 | G0, FA-03/07/20, 사용자 직접 인증. 코드 없음 |
| PRE-02 | 최신 local/remote 비교, 기준 commit, 미커밋 파일 및 개인 DB·이설·배포 상태 인벤토리 | G0, AU10, 실제 경로/버전, 이관 목록. 코드 없음 |
| PRE-03 | G0 근거로 ADR-01~06, 백업/복원 및 격리 환경·비용·보안 계획 승인 | G0/G1, 실제 접근 검증. 코드 없음 |
| DEV-01 | 첫 제품 코드: 기업 인증·스코프·저장소 격리의 최소 수직 골격 및 부정/개인 회귀 시험 | PRE 모두 확인, AU03/10, INT-08/15, UI:S17/S27; 다른 workspace 접근 거부, 기존 개인 기능 유지 |
| DEV-02 | 공식 업무·원본·상태·증빙 및 outbox | DEV-01, AU05/06/07, INT-01/12, UI:S06/S08/S09/S12 |
| DEV-03 | 단일 실행 큐·공식 모델 어댑터·쿼터·실행 로그·복구 | DEV-02, AU04/05/16, INT-10/11/16, UI:S25/S26; 실제 호출 한도 검증 |
| DEV-04 | 승인/검수 및 공모전 수직 실증 | DEV-02/03, INT-01, UI:S10/S13/S21, AU08/17; 실제 공고 1건과 산출물, 외부 제출 없음 |
| DEV-05 | 지식/출처 정정·검색 및 협조/수신함·창립자 승인 화면 | DEV-02/04, INT-07/12, AU06/09, UI:S01~04/S11/S12 |
| DEV-06 | 외부 실행 차단·권한 재검사·장애/백업 복구·감사 및 운영 시험 | DEV-01~05, G3, AU03/13/16/18, INT-06/11/14/15; 고위험 자동화 미활성 |
| DEV-07 | E/G/K/F의 실제 업무 파일럿 및 Talk·CRM·자원 운영 확장 | G2/G3 통과 후, INT-02/03/04/09/12, G4 |
| DEV-08 | 인사/교육/실거래 원장·가상 보상/CHI·유지보수/도구 확장 | 데이터 확보 및 시험, INT-05/08/13/14, G4~5; CHI 미측정 표시 유지 |
| DEV-09 | 7일 운영 실증 및 확장 결정 | G5, 실제 관측, 업무 가치/품질/보안·비용·장애·개입 기준 검토 |

모든 DEV 항목은 실행 미착수. 163명·42도구·30화면을 모두 첫 배포에 넣지 않는다. 실제 코드 리뷰는 문제/요구사항, 변경 영향, 테스트, 보안, 운영·롤백, 문서·주석, 작은 PR 단위. 개인 기능 회귀, 권한 부정 시험, 재시작·중복·승인 철회·정정·복구는 필수. 외부 행위는 별도 권한 검증 이후에만 확대.

## 7. 조직 저장소 및 전환 체크리스트(현재 미실행)
1. 창립자가 회사 Organization 생성 및 소유자/2FA/복구 수단 설정, 사용 가능한 명칭 확인. 개인 계정과 회사 소유권 구분. 사용자 직접 공식 인증(비밀번호/토큰을 채팅에 제공하지 않음).
2. 기존 개인 저장소 이전은 기본값이 아니다. 기존 커리온 원본/이설 운영 소유권·PR·브랜치·CI·webhook·PAT·학교 배포 영향을 조사하고 별도 기업 저장소(예: career-on-enterprise) 또는 승인된 이관 방식 비교. 개인 자료·비밀·운영 데이터/증빙은 Git에 올리지 않음. 라이선스/소유권 확인 후 필요한 코드만 재사용. 운영 원본은 유지.
3. 기술 자산만 GitHub. 초기 기업 OS + 필요할 때 런타임 모듈 및 기술 문서, 과도한 저장소 분할 금지. 저장소별 owner/backup, 최소 scope, read-only 기본, 에이전트별 계정 양산 금지. 무료 private 보호 미지원 시 자동 push/merge 금지 또는 실제 운영자만 병합. 테스트를 통과하지 못한 PR 반영 금지. GitHub 외부 쓰기 권한은 초기 비활성.
4. 연결 후 실제 Git 상태 및 기준 commit/lockfile/CI/권한 확인. 사용자 로컬의 미푸시/미커밋 변경을 백업·보존, 원격 기준과 충돌 조정. 실제 운영 DB/증빙은 필요한 읽기 전용 인벤토리만(개인 내용 최소 접근), 백업·복제·복원 시험과 개인 회귀 기준 작성. 학교 서버 기업 사용의 별도 허가가 없으면 로컬 격리 환경만.
5. 정책 및 ADR 검토 후 사용자에게 개발 시작 경계 보고. 사용자가 개발 시작을 명시적으로 지시한 이후에만 DEV-01로 넘어감. 실제 외부 제출·게시·계약·결제·배포는 또 다른 승인.
