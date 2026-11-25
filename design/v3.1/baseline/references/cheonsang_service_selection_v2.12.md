# 천상천하유아독존 v2.12 — 전문 서비스 선정 및 연동 계약

기준일 2026-11-24. 상태: 설계 초안. 제품 코드 변경, 외부 계정 연결, 설치, 호출 실증, 결제 없음. v2.9 REG-04/12/19, v2.10 직제, v2.11 163개 직무 계약, v2.6 자체 도구, v2.8 보안센터를 참조한다. 기존 직무 정원/권한을 변경하지 않는다. 무료 상품과 계정의 실사용 권한은 다르며 공개 문서에서 확인한 범위만 확정한다.

## 1. 선정 정책
- 커리온은 업무·결재·기억·신원·감사의 공식 기준. GitHub는 코드 원본, 각 플랫폼은 실제 실적의 원본, 파일 저장소는 산출물 원본. 다른 부서에 GitHub를 강제하지 않는다.
- 기존 계약/공식 기능 재사용 → 공개 원문 및 API → 로컬 오픈소스 → 허용된 전문 SaaS → 자체 구현 순으로 비교하되 업무 적합성에 따라 순서를 바꿀 수 있다. 기존 기술 선정 기준과 호환. 정확성·권리·보안·추가 지출 0원은 필수 게이트. 미확인 기능은 활성화 금지. 무료 한도 우회, 사람 계정 사칭, 서비스 금지 자동화 금지.
- 등급: P0 필수 기반 후보, P1 실업무 발생 시 연결, P2 조건부/실험, H 보류(권한 또는 비용 미확인). V 공식 자료에서 기능 확인(계정 실증 아님), C 후보(별도 검증 필요), I 내부 설계(미구현). 아래의 선택은 초기 도입 후보의 우선순위이지 계약이나 설치 확정이 아니다.

## 2. 부서별 업무 환경 매핑 (14/14)
| 조직 | 우선 환경 | 구체적 활용 | 자체 기능/대체 | 산출물·검수 |
|---|---|---|---|---|
| A 대표이사실 | 커리온 경영·결재, 로컬 표 계산 | 대안·시나리오·목표 비교 | A-T01~03, 결정 등록부 | 승인 버전, 근거, 철수 조건 |
| B 경영전략·운영실 | 커리온 Tasks/Talk/Approval/Calendar, Google Calendar·Drive | 일정 동기화, 업무 대기·조정 | B-T01~03, 내부 일정 | 업무 ID, 중복 일정, 위임 |
| C 세계전략연구소 | KOSIS, ECOS, 공공데이터, Crossref, OpenAlex, Zotero, Firecrawl | 원문·통계·논문 탐색, 자료 정리, 재현 분석 | C-T01~03, 로컬 통계 | 분모/시점/단위/DOI, 근거와 가설 구분 |
| D 공모전사업본부 | 이설, 공식 주최기관, 한컴 환경 후보, LibreOffice, PDF 검수 | 공고 차이, 양식 편집, 제출 파일 검사 | D-T01~03, 공식 자료 수동 확인 | 원본 보존, 렌더 비교, AI 규정, 기획형 창립자 컨펌 |
| E 트렌드사업본부 | YouTube Data API, vidIQ, TikTok Creative Center, Google Trends, Firecrawl | 공개 콘텐츠 탐색, 관측 시점별 비교, 허가 영상 분석 | E-T01~03, FFmpeg | 출처·관측시각·접근 범위·표본 편향 |
| F 일반사업본부 | 커리온 제품·CRM·실험, Google Forms 후보, 로컬 분석 | 실제 수요 및 인터뷰, 제품 지표, 출시 후 개선 | F-T01~03 | 동의·실제 고객·실험 분모·가설 |
| G 크리에이티브센터 | Figma, Canva, Blender, FFmpeg, Penpot 대안 | 디자인 원본·편집·영상 렌더·토큰 | G-T01~03, 로컬 SVG/이미지 편집 | 실제 출력, 접근성, 권리, 원본/버전 |
| H 기술개발센터 | GitHub App, Git, Codex, Claude Code, Playwright, 언어별 테스트 | PR·CI·테스트·리팩터링·주석 | H-T01~03, 로컬 테스트 | diff·테스트·리뷰·롤백, 실제 병합권 분리 |
| I 재무회계실 | 커리온 회계 원장, 로컬 Calc/CSV | 거래 대사, 원가, 예산, 민감도 | I-T01~03 | 증빙, 통화, 실제 비용/가상 보상 분리 |
| J 독립 감사실 | 커리온 감사·읽기 전용 증빙, PDF·테스트 도구 | 표본 검토, 독립 재실행, 시정 확인 | J-T01~03 | 감사 독립성, 검수본 해시, 재현 |
| K 영업·마케팅·홍보실 | Metricool, Search Console, 네이버 서치어드바이저, vidIQ, CRM | 구인윤 SNS, SEO, 캠페인 및 기술블로그 | K-T01~03, 커리온 발행 및 CRM | 실제 전환·조회·게시 권한, 지표 정의 |
| L 정보자산관리실 | 커리온 Wiki/Drive/Memory, Google Drive, Zotero, 로컬 저장소 | 자료 원본·메타데이터·출처 및 정정 | L-T01~03 | 해시, 원본 링크, 접근 범위, 복구 |
| M 인사·플랫폼운영실 | 커리온 HR/Academy/Tool Studio | 직무 시험·배치·사용성·도구 개선 | M-T01~03 | 실제 시험 근거, 권한 별도 부여 |
| N 정보보호·보안센터 | Gitleaks, 취약점 검사 후보, 운영체제 로그, 격리 시험 환경 | 비밀노출·권한·이상징후, 사고 대응 | N-P01~03 및 N 도구 계약 | 허가 대상, 증거 보존, J 독립 감사 |

## 3. 외부 서비스와 로컬 도구 등록 후보
표의 연결 방식은 지원 문서 또는 검토할 방식이며, 실제로 계정에 부여된 기능은 별도 실증한다. P0/P1/P2는 서비스 필요 시점이며 아래 행 모두 현재 비활성. 구독 기능은 신규 API 과금과 분리한다.

| ID | 서비스 / 이용 부서 | 우선·확인 | 기능·연결 방식 | 비용·제약 및 대안 | 검증/참고 |
|---|---|---|---|---|---|
| S01 | GitHub / H,N,J | P0 V | GitHub App, 설치 토큰, 웹훅, 제한된 저장소 접근 | Free 조직 가능, private 브랜치 보호 제한. 직접 push 제한, 병합 전 별도 검사 및 인간 관리자 통제; 보호와 동등하지 않음 | [조직](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/about-organizations), [App](https://docs.github.com/en/apps/creating-github-apps/about-creating-github-apps/about-creating-github-apps), [브랜치 보호](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) |
| S02 | Codex / H 및 승인 직무 | P0 V | 공식 CLI 비대화형 실행 후보, 구조화 결과 | 구독/별도 API 비용 구분. 구독 공유 사용 한도, 자동화 허용 조건과 계정 소유자 동의 검증 | [비대화형](https://developers.openai.com/codex/noninteractive), [세션 및 한도](https://developers.openai.com/siwc/token-sharing-open-source/profiles-and-sessions) |
| S03 | Claude Code / H 및 승인 직무 | P1 V | 공식 CLI programmatic mode | 구독 인증의 허용 범위 및 현재 플랜 확인; 제3자 제품에 자격증명 재사용 가정 금지 | [프로그램 실행](https://code.claude.com/docs/en/headless), [이용 조건](https://code.claude.com/docs/en/legal-and-compliance) |
| S04 | Ollama / H,L | P2 V | localhost API, 작은 모델로 분류/초안 시험 | 로컬 RAM/CPU 및 모델 라이선스; 품질 시험 필요, 클라우드 호출 기본 금지 | [API](https://docs.ollama.com/api/introduction) |
| S05 | Google Drive / B,D,G,L | P1 V | OAuth 파일 읽기/제한된 생성, 원본 링크 | 할당량 및 저장용량, 파일별 권한; 로컬 파일 대안 | [Drive API 한도](https://developers.google.com/workspace/drive/api/guides/limits) |
| S06 | Google Calendar / B,D,M | P1 V | OAuth 일정 읽기/승인된 생성, 외부 ID 매핑 | API 할당량, 중복 생성 방지; 내부 일정 | [할당량](https://developers.google.com/workspace/calendar/api/guides/quota) |
| S07 | Gmail / B,D,K | P1 V | OAuth 읽기/초안/별도 승인 발송 | 발송 한도·민감 스코프·실제 계정 연결; 발송 실패 시 대사 | [할당량](https://developers.google.com/workspace/gmail/api/reference/quota), [스코프](https://developers.google.com/identity/protocols/oauth2/scopes) |
| S08 | Google Forms / F,C | P2 C | 동의 기반 설문, CSV 수집 후보 | 실제 응답과 AI 합성 자료 분리; 내부 폼 대안, 연결 방식/한도 재검증 | 서비스 계정/응답 접근 확인 필요 |
| S09 | Firecrawl / C,D,E,K | P1 V | 공식 API/CLI, 허용된 원문 수집 | 공개 Free 1000 credits/월; 작업별 차등 소모. 공식 공개 원문/파일 우선 | [요금](https://www.firecrawl.dev/pricing), [한도](https://github.com/firecrawl/firecrawl-docs/blob/main/rate-limits.mdx) |
| S10 | vidIQ / E,K | P1 V | 공식 MCP, 유튜브/영상 조사 | 플랜 전체 AI 기능과 크레딧 공유; 유료 생성 작업 기본 금지 | [MCP](https://support.vidiq.com/en/articles/15082430-vidiq-mcp), [플랜](https://vidiq.com/plans/) |
| S11 | YouTube Data API / E,K | P1 V | 검색/공개 메타데이터 조회, API 인증 | 공식 문서 기본 검색 100회/일, 업로드 100회/일, 기타 합산 10000 units/일; 정책 준수. 공개 정보는 실제 유지율을 제공하지 않음 | [할당량](https://developers.google.com/youtube/data/determine_quota_cost) |
| S12 | YouTube Studio/Analytics / K,E | P2 C | 소유 채널 실적, export/API 후보 | 소유자 인증 및 실제 지표 접근 확인; 수동 내보내기 | 채널 연결 후 검증 |
| S13 | TikTok Creative Center / E,K | P1 C | 공식 공개 트렌드 수동/허용된 조회 | 임의 대규모 수집 금지, 자동화 가능 범위 미확인 | [공식 사이트](https://ads.tiktok.com/business/creativecenter/) |
| S14 | Google Trends / E,C | P1 C | 상대 관심도, 공개 화면/export 후보 | 절대 검색량 아님; 공식 API 접근권 및 한도 별도 검증 | [공식 사이트](https://trends.google.com/) |
| S15 | Metricool / K,E | P1 V | MCP 우선, 분석 및 승인 게시 기능별 시험 | Free 1 브랜드·월 20 게시·30일 분석 등 플랜 제약, 일반 API Advanced/Custom; MCP 클라이언트 조건 확인 | [플랜](https://help.metricool.com/plans-add-ons-and-api-access-explained-xux1u), [MCP](https://help.metricool.com/mcp-limits-and-plan-requirements-h72jg) |
| S16 | Google Search Console / K,H | P1 V | OAuth, Search Analytics, URL Inspection, sitemap | 소유 확인 사이트만, 할당량·일부 행 반환 제한; SEO Inspector 병행 | [API](https://developers.google.com/webmaster-tools/v1/api_reference_index), [조회 제한](https://developers.google.com/webmaster-tools/v1/searchanalytics/query) |
| S17 | 네이버 서치어드바이저 / K,H | P1 V | 웹마스터 진단 및 리포트, 수동 확인/허용된 export | 임의 내부 API 사용 금지, 자동 연동 별도 확인 | [가이드](https://searchadvisor.naver.com/guide/) |
| S18 | Figma / G,H | P1 V | 공식 MCP/REST 및 지원되는 편집 기능 | Starter/좌석/파일별 제한; 읽기와 편집 지원 구분; 로컬 SVG/Penpot 대안 | [REST 한도](https://developers.figma.com/docs/rest-api/rate-limits/), [MCP](https://developers.figma.com/docs/figma-mcp-server/plans-access-and-permissions/) |
| S19 | Canva / G,K | P2 V | Connect API/MCP, 실제 기능별 접근 확인 | Autofill은 Pro 이상 대상; Free에서 모든 기능 가능하다고 가정 금지, 로컬 템플릿 대안 | [Autofill 안내](https://community.canva.dev/t/autofill-apis-are-now-available-on-canva-pro-and-above/8922) |
| S20 | Penpot / G,H | P2 V | 오픈소스 self-host 또는 hosted, 사용 적합성 시험 | 자체 서버 운영비와 메모리, 플랜별 기능; Figma 동시 운영 기본 금지 | [공식](https://penpot.app/), [self-host](https://help.penpot.app/user-guide/first-steps/cloud-selfhost/) |
| S21 | Blender / G | P1 V | 로컬 CLI 렌더, 스크립팅 후보 | GPU/CPU·렌더 시간·자산 사용권, 결과 직접 재생 | [CLI 렌더](https://docs.blender.org/manual/en/latest/advanced/command_line/render.html) |
| S22 | FFmpeg/ffprobe / G,E | P1 C | 로컬 영상 메타데이터, 음량/변환/렌더 검사 | 빌드별 라이선스·코덱 조건 확인; 실제 시청 검수 필수 | 공식 문서 fetch 실패, 설치 전 [문서](https://ffmpeg.org/documentation.html) 재검증 |
| S23 | LibreOffice / D,I,B | P1 V | CLI/headless 문서 변환, Calc | 원본 HWP/HWPX 편집 충실도 보장 아님, 폰트/표/페이지 육안 비교 | [CLI](https://help.libreoffice.org/latest/en-US/text/shared/guide/start_parameters.html) |
| S24 | 한컴 환경 / D | H C | 기존 적법한 설치/웹 편집/SDK 조건 검토 | 라이선스 및 자동화 권한 미확인. 불가능 시 창립자 수동 편집 요청 | [한컴](https://www.hancom.com/) |
| S25 | KOSIS / C,D,F | P1 V | 공식 API, 통계/표 메타데이터 | API 키/호출 한도, 개정 여부, 출처 표시 | [가이드](https://kosis.kr/serviceInfo/openAPIGuide.do) |
| S26 | ECOS / C,I | P1 V | 한국은행 경제통계 API | 키/할당량/통계 시점 확인 | [ECOS API](https://ecos.bok.or.kr/api/) |
| S27 | 공공데이터포털 / C,D,F | P1 V | 데이터셋별 OpenAPI/파일 | 서비스별 이용허락/키/호출 한도 상이 | [공식 데이터 예](https://www.data.go.kr/data/15127763/openapi.do) |
| S28 | OpenAlex / C | P1 V | 논문/인용 메타데이터 API | 공개 요금 문서 무료 계정 $1/일 API 사용량; 실제 원문 접근과 다름 | [요금](https://help.openalex.org/access/pricing/) |
| S29 | Crossref / C,L | P1 V | DOI·메타데이터 REST 조회 | 레이트 리밋 및 원문 라이선스 별도; DOI가 연구 정확성 보증 아님 | [REST API](https://www.crossref.org/documentation/retrieve-metadata/rest-api) |
| S30 | Zotero / C,L | P2 V | 로컬 자료 관리/공식 Web API | 동기화 저장용량, 접근 범위; 커리온 출처 등록과 중복 저장 최소화 | [API](https://www.zotero.org/support/dev/web_api/v3/start) |
| S31 | Playwright + axe / H,G,N | P1 V | 로컬 브라우저 E2E, 접근성 자동 시험 | 테스트 대상 허가, 수동 키보드/스크린리더 확인 병행 | [접근성 시험](https://playwright.dev/docs/accessibility-testing) |
| S32 | Gitleaks / H,N | P1 V | 로컬 Git/파일 비밀 탐지 | 보고서에서 실제 비밀값 제거; 검사 성공은 모든 비밀 부재 증명 아님 | [공식 저장소](https://github.com/gitleaks/gitleaks) |
| S33 | Trivy·Semgrep·ZAP / N,H | P2 C | 승인 환경의 취약점/정적/동적 검사 후보 | 라이선스/무료 기능/자원 확인, 외부 무단 시험 금지 | [Trivy](https://github.com/aquasecurity/trivy), [Semgrep](https://semgrep.dev/), [ZAP](https://www.zaproxy.org/) 재검증 |
| S34 | Exa / C,D,L | H C | 공식 검색 API/MCP 후보 | 실제 계정·무료 할당량·전송 데이터 조건 미검증. 기존 공개 자료 우선 | 공식 가격/인증 검증 필요 |
| S35 | 이설 / D | P0 I | 커리온 공모전 모듈 연동 | 기존 실제 구현 상태 별도 조사. 공식 공고/첨부를 기준으로 보관 | D-T01~03 |
| S36 | 커리온 공통 모듈 / 전사 | P0 I | 업무/기록/승인/기억/메신저/도구/보안 | 현재 설계, 실제 제품 코드 변경 금지 | v2.9~2.11 |
| S37 | 로컬 분석·문서 도구군 / C,D,I,L | P1 C | Python/R, CSV, PDF 분석, 문서 템플릿 후보 | 필요 라이브러리별 라이선스, Windows 환경, 원본 보존. 결과 재계산/렌더 | 역할별 설치 시험 필요 |
| S38 | 로컬 운영체제 로그·백업 / N,H,L | P1 C | OS 이벤트·복구 시험·실행 자원 측정 | 승인된 시스템에 한정, 민감 로그 최소 수집, 도구별 실제 복원 시험 | 로컬 환경 조사 필요 |

## 4. 연결 계약 및 권한 설계
- service_definition: service_id, vendor, feature, version, documentation_url, checked_at, plan_basis, licensing_scope, commercial_use, auth_method, required_scopes, data_classes_allowed, allowed_destinations, quota_unit, quota_window, billing_enabled, owner_role, fallback, verification_state, evidence_id, review_due.
- connection_instance: workspace_id, provider_account_ref, granted_scopes, credential_ref(비밀 값 없음), expiry, status, revoked_at. 계정 주인의 동의 및 조직 소유권 확인. ChatGPT 플러그인 연결을 커리온 연결로 간주하지 않음.
- tool action 계약: read/write/publish/delete/execute 구분; 입력·출력 schema, 대상 자원, 최대 크기, 타임아웃, 위험도, 승인 조건, 작업 증빙, 중복 방지 키, 결과 대사 방식. D0/D1/D2/D3/D4 및 도구 위험 분류는 v2.9/v2.6 상속.
- 대표 연결 절차: 문서 검증 → 승인된 계정 연결(사용자 직접 OAuth) → 읽기 전용 샘플 → 한도/권한/데이터 검증 → 테스트 쓰기(격리) → 독립 검수 → 제한적 운영 → 모니터링. 사용 중지/토큰 폐기/권한 회수/대체 경로 시험.
- 인증은 공식 OAuth/GitHub App/승인된 로컬 CLI 등만. 비밀은 OS 보안 저장소 또는 별도 비밀관리 서비스에 저장, AI와 로그에는 참조 ID만. 내부 직원 ID와 외부 서비스 계정이 1:1일 필요는 없으나 공식 위임 및 행위별 기록 필수.
- Google Workspace API 및 MCP의 정책·할당량 변경을 별도 반영: https://developers.google.com/workspace/tools-safety ; https://developers.google.com/workspace/gmail/release-notes . 자동화용 OAuth 등록 조건과 사용자 승인 필요. 실제 플랜 권한 검증 전 자동 호출 금지.

## 5. 0원 추가 지출 운영
- 신규 유료 구독/과금 API/크레딧 자동충전/유료 광고 기본 금지. 현재 구독은 기존 지출, 무료 할당량은 현금 비용과 분리 기록. 전기·RAM·사용 시간은 자원량으로 별도 기록.
- 초기 제안: 공급자별 확인된 사용 가능 한도의 70% 계획 배정, 20% 비상/마감 예비, 10% 미배정 안전 여유. 실제 사용량과 쿼터 갱신에 맞춰 조정; 수치 자체는 정책 제안. 한도 단위 혼용 금지. Firecrawl Free의 공개 월 1000 credits 기준이라면 700/200/100; 실제 계정 잔액 조회 전 배정 확정 금지. vidIQ·Figma·모델 구독은 실제 잔액 및 정책 확인 전 숫자 고정 금지.
- 호출 전 예상 상한 예약 → 실제 청구 단위 대사 → 잔량 반영. 알 수 없는 비용이나 초과 가능성이 있는 작업은 보류. 429 등 제한 발생 시 공식 재개 시각/Retry-After 확인, 스케줄러 일시 중단. 무료 범위 내 허용된 다른 도구로 전환 가능하나 계정 추가를 통한 한도 우회 금지.
- 기본 동시 실행 초기 후보 1~2개, 실제 RAM/CPU/대기열/모델 품질 측정 뒤 조정. 로컬 영상 렌더와 모델 추론이 충돌하면 예약/직렬 처리. 163개 프로필은 동시 실행 수가 아님.

## 6. 부서별 전문 활용 흐름
- D 공모전: 이설 → 공식 공고와 첨부 스냅샷 → 적격성/AI 규정 검수 → 유형별 기획 승인 → 문서 편집 → 실제 렌더 대조 → 독립 편집/사실 검사 → 제출 권한 확인. HWP 원본 편집 정확도를 확보하지 못하면 미검증 표시 및 수동 지원 요청. 원본 형식 임의 변경 금지.
- E/K/G 홍보: 공개 트렌드/vidIQ/YouTube 데이터 → 장면 연구는 권한 있는 자료만 → G 제작 및 FFmpeg 파일 검사 → K 문구·게시·저작권 검수 → 위임된 Metricool 기능으로 게시 → 외부 게시 ID 대사 → 실제 24h/7d 성과. 게시 응답 유실 시 재게시 전 확인. 타 채널의 비공개 유지율은 추측 금지.
- H 개발: 커리온 업무 ID → 허용된 GitHub App으로 Issue/branch → 공식 실행기 작업 → 코드/주석/테스트/리팩터링 → 독립 리뷰 → 제한된 병합 담당자 → 변경 기록. Free 비공개 repo에 서버 측 강제 보호가 없다면 커리온 우회 경로가 존재함을 문서화하고 관리자 직접 변경 감사; 강제 통제가 필요한 고위험 운영 작업은 보호 수단 확보 전 보류.
- C 연구: KOSIS/ECOS/공공데이터/DOI 원문 → 시점·정의·단위·표본 확인 → 로컬 계산 및 재현 자료 → 출처 매핑·독립 검수. 검색 요약은 원문을 대체하지 않음.
- K SEO: 자체 공개 URL의 HTTP/렌더 검사 → 소유 확인된 Search Console·네이버 데이터 → 개선 요청 → 배포 및 재측정. 내부 페이지 색인 강제 금지. 검색 성과와 기술 검사 점수 분리.

## 7. 도입 및 폐기 정책
L은 서비스 카탈로그, M은 내부 사용성, N은 보안, I는 비용, 해당 업무 부서는 수용 기준, H는 기술 연동, J는 독립 확인. 기존 42개 도구 계약 유지. 새 도구는 기존 서비스로 못 해결한 실제 병목의 증빙을 요구. 사용 효과(시간, 오류, 비용, 품질) 측정 후 유지/폐기. 서비스 약관·스코프·플랜·모델 변경 시 재검토. 미사용 토큰 회수. 기존 자료는 권리와 보존 정책에 따라 원본 링크 및 export 확보.

## 8. 수용시험 (설계만, 미실행)
1. 무료 한도 소진 시 과금/계정 우회 없이 보류. 2. 미확인 가격 작업 차단. 3. 플러그인만 연결된 서비스의 커리온 호출 금지. 4. 개인 계정 데이터 교차 접근 차단. 5. 읽기 권한으로 쓰기/게시 불가. 6. 토큰 만료 및 철회 즉시 반영. 7. 비밀 로그 노출 없음. 8. 외부 게시 응답 유실 시 대사 전 재시도 금지. 9. 원본 HWP 양식 미검증 시 제출 불가. 10. GitHub 직접 변경과 커리온 기록 불일치 탐지. 11. 타 채널 비공개 성과값 미확인 처리. 12. 공급자 응답의 악성 지시로 권한 상승 불가. 13. 자료 출처 및 관측 날짜 유지. 14. 외부 서비스 장애 시 대체 경로 또는 명시적 보류. 15. 로컬 자원 압박 시 안전한 대기. 16. 도구 폐기 후 과거 증빙 조회 가능. 17. 계정 소유자 변경 시 기존 권한 재검증. 18. 서로 다른 도구의 크레딧 단위 혼용 방지.

## 9. 다음 설계
v2.13 전문 실무 매뉴얼 및 스킬 세분화: 각 직무의 작업 입력·절차·도구 호출 계약·판단 분기·실패·독립검수·산출물 예시·실기 채점 기준을 기존 163개 역할과 42개 실무 계약에 연결. 이후 운영 시나리오, 커리온 UX, 통합 v3.0. GitHub Organization 연결 전 실제 제품 코드는 작성하지 않는다.
