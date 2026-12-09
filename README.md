<div align="center">
  <img src="assets/banner.svg" alt="Seunghye Seo — 4th-Year Full-Cycle Software Engineer" width="100%" />

  <h1>Hi there, I'm Seunghye Seo 👋</h1>
  <h3>4th-Year Full-Cycle Software Engineer</h3>

  <p>
    <b>커머스 SaaS, 고동시성 선착순 원장, 숏폼 발행 파이프라인, 공공데이터 수집·지표 파이프라인을 만드는 1인 풀사이클 개발자</b><br />
    기획 → DB 설계(MySQL · PostgreSQL) → 백엔드(PHP 8.2 · Node.js) → 프론트엔드(TypeScript · Next.js · React) → 운영·관측까지, 한 사람이 끝까지 책임집니다.
  </p>

  <p>
    <img alt="Projects" src="https://img.shields.io/badge/flagship_projects-3-0F2A3D?style=flat-square" />
    <img alt="Tests" src="https://img.shields.io/badge/tests_4_repos-2%2C070-2E7D32?style=flat-square" />
    <img alt="Vitest" src="https://img.shields.io/badge/unit_·_Vitest-1%2C651-4C9A2A?style=flat-square&logo=vitest&logoColor=white" />
    <img alt="PHPUnit" src="https://img.shields.io/badge/PHPUnit-320-777BB4?style=flat-square&logo=php&logoColor=white" />
    <img alt="E2E and XCTest" src="https://img.shields.io/badge/E2E-43_·_XCTest_56-2EAD33?style=flat-square&logo=playwright&logoColor=white" />
  </p>

  <p>
    <a href="#-flagship-projects">Flagship Projects</a> ·
    <a href="#-full-cycle--한-사람이-끝까지">Full-Cycle</a> ·
    <a href="#-검증-재현">검증</a> ·
    <a href="#-그-외-저장소">Other Repos</a> ·
    <a href="#-tech-stack">Tech Stack</a> ·
    <a href="#-contact">Contact</a>
  </p>
</div>

---

## 💡 무엇을 만드는가

이커머스와 콘텐츠 운영에서 **돈이 새는 지점**을 코드로 막는 일을 합니다. 화면을 예쁘게 만드는 것으로는 증명되지 않는 문제 — 재고 경합, 정산 불일치, 플랫폼 쿼터, 어뷰징 — 를 숫자로 재현하고 테스트로 고정합니다.

| 문제 | 실제로 벌어지는 일 | 제가 만든 답 |
| --- | --- | --- |
| **선착순 재고 경합** | 재고 100건에 1,000건 동시 요청 인입 시 초과 발급 발생 | `SELECT … FOR UPDATE` + 버전 낙관적 락 · 멱등 키, 워커 16개 동시 경합에서도 오버이슈 0건 실측 |
| **정산서 불일치** | "매출은 늘었는데 통장에 들어온 정산금은 줄었다" | 계약 조건 기반 자동 재계산으로 원인별 불일치 금액 증명 (수수료 초과 · 반품비 중복 · 역마진) |
| **숏폼 운영 확장** | 대량 예약 작업 인입 시 대기열 병목 및 지연 발생 | 우선순위 큐 + `SKIP LOCKED` 선점 + DLQ 격리, 플랫폼 쿼터(25건/일) 사전 검증 |
| **이벤트 어뷰징** | 댓글 이벤트에 매크로 · 다계정 동시 유입 | 디바이스 지문 · 버스트 판정으로 1,000건 부하 중 어뷰징 41건 차단, 1회용 HMAC 토큰 |
| **공공데이터 재수집 중복** | 같은 달 실거래가를 다시 받을 때 표기 차이로 행이 늘어 집계가 왜곡 | 정규화 후 `sha256` 거래 해시 + `ON CONFLICT DO UPDATE`, 신규/갱신 카운트 분리 |
| **부분 실패** | 6개 지역·월 배치 중 1개만 실패했을 때 전체 재수집 또는 누락 | 실행/배치를 나눠 `succeeded · partial · failed` 상태와 DLQ로 어느 배치가 빠졌는지 남김 |
| **급매를 급매로 보이게 하는 착시** | 표본 1~2건으로 만든 중위가와 비교해 아무 매물이나 저평가로 표시 | 표본 하한과 근거를 화면에 남기고, 할인율·전세가율·거래량·단지 규모를 점수로 분해 |

---

## 🚀 Flagship Projects

<table>
<tr>
<td width="50%" valign="top">

<h3><a href="https://github.com/Shye-Seo/commerce-seller-analytics">1. SellerScope</a></h3>

<b>이커머스 정산 대사 &amp; 마진 분석 플랫폼</b><br />
<sub><code>Next.js 14</code> <code>TypeScript</code> <code>PHP 8.2</code> <code>MySQL 8.0</code> <code>Web Worker</code></sub>

<p>마켓이 준 정산서를 <b>계약 조건으로 다시 계산</b>해서, 셀러가 실제로 얼마를 잘못 받았는지 <b>원인별 금액으로 증명</b>합니다.</p>

<p>
• <b>10만 행(12.98MB) 정산서 스트리밍 파싱 612ms</b>, 대사 계산 161ms<br />
• 10만 행 × 13열 = 130만 셀 → <b>390 DOM 노드</b>로 가상화 (약 3,300배 절감)<br />
• <b>재고 1,000 · 워커 프로세스 16개 동시 경합 → 발급 1,000건 · 오버이슈 0건</b><br />
• 쿠폰 원장 <b>10만 행</b> 적재 25.3s, 멱등키 조회 <b>0.29ms</b> — 인덱스 실행계획까지 측정<br />
• <b>가격·마진 탄력성 시뮬레이터</b> — 정가·할인율·ROAS를 5개 마켓에 같은 조건으로 넣고 마진 곡선·손익분기 비교<br />
• <b>정산 이상징후 경보 룰 빌더</b> — 수수료율·정산 지연·쿠폰 부담률 룰을 켜고 끄면 위반 정산 행·입금일·알림톡 본문이 즉시 재계산<br />
• 의존성 0의 <b>XLSX 파서</b>(ZIP + <code>DecompressionStream</code>), 마켓별 규격 CSV · 인쇄용 PDF 소명 리포트<br />
• <b>테스트 640</b> — Vitest 481 · PHPUnit 135 · Playwright E2E 24<br />
• <b>월별 재대사</b> — 월 요약 이력 저장 + 전월 대비 원인별 차액·신규/해소 판정
</p>

<p>
<a href="https://shye-seo.github.io/commerce-seller-analytics/">라이브 데모</a> ·
<a href="https://github.com/Shye-Seo/commerce-seller-analytics">저장소</a> ·
<a href="https://github.com/Shye-Seo/commerce-seller-analytics/blob/main/database/ERD_SPEC.md">ERD 설계서</a> ·
<a href="https://github.com/Shye-Seo/commerce-seller-analytics/blob/main/docs/settlement-reconciliation-spec.md">대사 명세</a>
</p>

</td>
<td width="50%" valign="top">

<h3><a href="https://github.com/Shye-Seo/sns-shortform-automation">2. shortform-engine</a></h3>

<b>숏폼 제작 · 배포 자동화 파이프라인</b><br />
<sub><code>TypeScript</code> <code>Node.js 20</code> <code>PHP 8.2</code> <code>Redis</code> <code>ffmpeg</code> <code>Meta Graph API</code></sub>

<p>영상 1편을 제작하는 단계를 넘어, 다수 테넌트의 대규모 예약 발행을 안정적으로 처리하는 분산 인프라를 구축했습니다.</p>

<p>
• 릴스 댓글 → <b>5초 안에 1회용 딥링크 쿠폰</b> (HMAC-SHA256 서명 · 1회용 · 만료 검증)<br />
• 1,000건 동시 인입 부하 실측: <b>어뷰징 41건 차단 · 발송 500 · 수령 349 · 오버이슈 0건</b><br />
• 분산 렌더 큐: <code>SKIP LOCKED</code> 선점 · Lease 장애 복구 · <b>DLQ 원클릭 재시도 콘솔</b><br />
• Meta 25건/일 · YouTube 1,600 unit 등 <b>플랫폼별 일일 API 쿼터 사전 계산 및 초과 차단</b><br />
• <b>OSMU 크로스채널 변환</b> — 4비트 대본 하나로 릴스 캡션 · 쇼츠 설명 · 블로그/스레드 요약을 동시에 생성 (글자 상한·해시태그 규칙·스레드 500자 분할)<br />
• <b>훅 패턴 성과 시뮬레이터</b> — 같은 주제의 4가지 훅 유형을 카테고리 기준선·길이 감점으로 비교하고, 시뮬레이션 값에는 <code>실측 아님</code>을 표기<br />
• 오디오 더킹 · 단어별 키네틱 자막 · 9:16 안전영역 · FFmpeg 6.0 실렌더 검증<br />
• <b>쿼터 인지 발행 계획</b> — 예산이 없으면 실패가 아니라 다음 창으로 미루고, 슬롯·최소 간격·우선순위를 함께 지킴<br />
• <b>테스트 997</b> — Vitest 812(커버리지 86.2%) · PHPUnit 185
</p>

<p>
<a href="https://shye-seo.github.io/sns-shortform-automation/">라이브 데모</a> ·
<a href="https://github.com/Shye-Seo/sns-shortform-automation">저장소</a> ·
<a href="https://github.com/Shye-Seo/sns-shortform-automation/blob/main/docs/distributed-video-pipeline-spec.md">파이프라인 명세</a>
</p>

</td>
</tr>
<tr>
<td colspan="2" valign="top">

<h3><a href="https://github.com/Shye-Seo/prop-data-hub">3. prop-data-hub</a></h3>

<b>공공데이터 수집 파이프라인 · 부동산 급매 레이더 · 행동 이벤트 분석 모노레포</b><br />
<sub><code>TypeScript</code> <code>Node.js 20</code> <code>Fastify</code> <code>React 18</code> <code>Vite</code> <code>PostgreSQL 16</code> <code>pnpm workspace</code></sub>

<p>국토교통부 아파트 매매·전월세 실거래가와 한국은행 ECOS 지표를 수집·정규화해 PostgreSQL에 적재하고, 같은 저장소의 REST API와 React 대시보드가 그 값을 지표로 보여 줍니다. 부산 16개 구·군에서는 <b>350세대 이상 단지만 골라 매매 급매를 모으는 레이더</b>로 동작하고, 사용자 행동 이벤트도 같은 스키마로 수집해 퍼널까지 계산합니다.</p>

<p>
• <b>350세대+ 매매 급매 레이더</b> — 부산 16개 구·군, 최근 중위가 대비 <b>-8% 이하</b>만 수집. 점수는 할인율 45 · 전세가율 20 · 거래량 15 · 단지 규모 20, 표본 3건 미만 단지·면적은 제외<br />
• <b>맞춤 알림 규칙 빌더</b> — 구·세대수·평형·할인율·점수 조건을 저장하면(<code>alert_rules</code>) 매칭 건수와 카카오 알림톡·웹훅 payload를 미리보기로 확인<br />
• <b>전세가율·이상치 리스크</b> — 전월세 커넥터 + 월별 전세가율 뷰(<code>v_jeonse_ratio_monthly</code>), 수정 z-score·급락 스코어링<br />
• <b>이벤트 정의를 한 곳에</b> — <b>19종 이벤트 · 5단계 퍼널</b>을 <code>packages/shared</code>에 정의해 프론트 트래커·API·DB 집계가 같은 zod 스키마를 사용하고, 데모 하단 인스펙터에서 화면 조작마다 수집 → 스키마 검증 → 배치 버퍼 → 적재 → 퍼널 집계 5단계와 payload를 그대로 노출<br />
• <b>해시 기반 멱등 업서트</b> — 정규화 후 <code>sha256</code> 거래 해시 + <code>ON CONFLICT DO UPDATE</code>, <code>RETURNING (xmax = 0)</code>으로 신규/갱신 분리<br />
• <b>부분 실패를 숨기지 않는 실행 이력</b> — 실행/배치 2계층, <code>succeeded · partial · failed</code>, DLQ 재처리, 기준일(<code>as_of_date</code>)과 수집 시각 분리<br />
• <b>PostgreSQL 16</b> — 14테이블 · BRIN/BTREE/GIN 인덱스 · 월 파티션 · 중위가 머티리얼라이즈드 뷰 2종 · 순서 보정 퍼널 함수<br />
• <b>실시간 호가 레이더·인기 판정·5대 타겟 추천</b> — 네이버·당근 호가를 관측해 시세 대비 할인·직전 인하를 계산하고, 입지·거래량·가격 흐름 3축으로 급매를 걸러 반려견·아이·혼자·신혼·장기 관점별 순위를 냄<br />
• <b>REST API + OpenAPI 3.0</b> — 데모에서 오퍼레이션별 Mock 실행과 스키마·관계 요약까지 확인, 인메모리/PostgreSQL 스토어를 같은 인터페이스로<br />
• <b>테스트 377</b> — 단위·통합 358 (shared 204 · api 49 · collector 55 · web 50) · Playwright E2E 19, DDL과 업서트는 PostgreSQL 16 호환 엔진(PGlite)에서 실제 실행
</p>

<p>
<a href="https://shye-seo.github.io/prop-data-hub/">라이브 데모</a> ·
<a href="https://github.com/Shye-Seo/prop-data-hub">저장소</a> ·
<a href="https://github.com/Shye-Seo/prop-data-hub/blob/main/ARCHITECTURE.md">아키텍처 문서</a> ·
<a href="https://github.com/Shye-Seo/prop-data-hub/blob/main/infra/postgres/init.sql">PostgreSQL 스키마</a>
</p>

</td>
</tr>
</table>

---

## 🧩 Full-Cycle — 한 사람이 끝까지

세 프로젝트는 **기획서부터 운영 콘솔까지** 혼자 만든 1인 풀사이클 산출물입니다. 면접에서 가장 많이 확인하는 계층을 증거와 함께 정리했습니다.

| 계층 | 무엇을 했나 | 어디서 확인하나 |
| --- | --- | --- |
| **기획 · 요구 정의** | 정산 계약 규격, 이상 징후 판정표, 청구 가능/불가 분리 정책, 숏폼 5초 예산 설계, 급매 레이더 점수 배점과 표본 하한 | [대사 명세](https://github.com/Shye-Seo/commerce-seller-analytics/blob/main/docs/settlement-reconciliation-spec.md) · [파이프라인 명세](https://github.com/Shye-Seo/sns-shortform-automation/blob/main/docs/distributed-video-pipeline-spec.md) · [레이더·타겟 추천](https://github.com/Shye-Seo/prop-data-hub#주요-기능) |
| **DB 설계** | MySQL 8.0 **12테이블**, ERD, 복합 인덱스 선택 근거, 실행 계획 측정, 멱등 유니크 키 · PostgreSQL 16 **14테이블**, BRIN/GIN, 월 파티션, 머티리얼라이즈드 뷰 2종·퍼널 함수 | [ERD_SPEC.md](https://github.com/Shye-Seo/commerce-seller-analytics/blob/main/database/ERD_SPEC.md) · [init.sql](https://github.com/Shye-Seo/prop-data-hub/blob/main/infra/postgres/init.sql) |
| **백엔드** | PHP 8.2 OOP 도메인 · PDO 리포지토리, `SELECT … FOR UPDATE` + 낙관적 락, 해시체인 감사 로그, SENS 알림톡(HMAC 서명), Meta 웹훅 HMAC 검증 · Fastify + zod 수집 API, 급매 레이더·알림 규칙 API, 재시도·백오프·DLQ | [backend/](https://github.com/Shye-Seo/commerce-seller-analytics/tree/main/backend) · [apps/api](https://github.com/Shye-Seo/prop-data-hub/tree/main/apps/api) |
| **프론트엔드** | Next.js 14 App Router · TypeScript strict · Tailwind, Web Worker 파싱, rAF 스로틀 가상화, 실시간 콘솔 · 급매 레이더 조건 패널과 이벤트 인스펙터 | [src/](https://github.com/Shye-Seo/commerce-seller-analytics/tree/main/src) · [apps/web](https://github.com/Shye-Seo/prop-data-hub/tree/main/apps/web) |
| **운영 · 관측** | 해시체인 감사 로그 무결성 검증, Prometheus 메트릭, 스튜디오 콘솔, DLQ 재시도, 레이트리밋, 파이프라인 품질 뷰(보정·해제·기준일 불일치) | [shortform-engine src/](https://github.com/Shye-Seo/sns-shortform-automation/tree/main/src) · [pipeline 화면](https://github.com/Shye-Seo/prop-data-hub/blob/main/apps/web/src/pages/Pipeline.tsx) |

> **정직하게 남긴 경계** — Meta DM · SENS 실제 발송, 마켓 Open API 실호출, Redis 실서버, 공공데이터포털·ECOS 라이브 호출은 자격 증명이 없어 **어댑터 · 서명 벡터 · 응답 픽스처 · 실패 분류까지**를 검증 범위로 두고 README에 명시했습니다. AWS 배포와 Docker 이미지 빌드도 하지 않았고(템플릿·구성만 작성), 그 사실을 문서에 적었습니다. MySQL이 필요한 PHPUnit 25건은 DB가 없으면 건너뛰고, 그 사실도 숨기지 않습니다. 검증한 것과 못 한 것을 구분해 적는 것이 이 포트폴리오의 규칙입니다.

---

## 🧪 검증 재현

숫자는 README에 적힌 그대로 다시 나옵니다. Node 20 · PHP 8.2 기준입니다.

```bash
# 1호: 정산 대사 · 선착순 쿠폰 원장 · 가격 탄력성 · 경보 룰
git clone https://github.com/Shye-Seo/commerce-seller-analytics && cd commerce-seller-analytics
npm ci && npm test                                   # Vitest 481
npx playwright install && npm run test:e2e           # Playwright E2E 24
cd backend && composer install && vendor/bin/phpunit # PHPUnit 135
php bin/flash-drop-simulate.php --stock=1000 --workers=16 --per-worker=120   # 오버이슈 검증 (로컬 MySQL 8.0 필요)

# 2호: 숏폼 자동화 파이프라인 · OSMU · 훅 패턴
git clone https://github.com/Shye-Seo/sns-shortform-automation && cd sns-shortform-automation
npm ci && npm run verify                             # typecheck + lint + Vitest 812
cd backend && composer install && vendor/bin/phpunit # PHPUnit 185 (MySQL 없으면 25건 스킵)

# 3호: 공공데이터 수집 · 급매 레이더 · 행동 이벤트 모노레포
git clone https://github.com/Shye-Seo/prop-data-hub && cd prop-data-hub
pnpm install && pnpm -r test                         # Vitest 358 (shared 204 · api 49 · collector 55 · web 50)
pnpm test:e2e                                        # Playwright 19 (프로덕션 빌드)
pnpm --filter @prop/collector once                   # 수집 → 정규화 → 적재 1회 실행(샘플 응답)
```

마지막 확인: 2026-12-09 (1호 Vitest 481 · PHPUnit 135 / 2호 Vitest 812 · PHPUnit 185 / 3호 Vitest 358). E2E와 iOS 테스트는 각 저장소의 마지막 기록을 따릅니다.

---

## 🧭 그 외 저장소

| 저장소 | 내용 |
| --- | --- |
| [voice-guard-ios](https://github.com/Shye-Seo/voice-guard-ios) | 주변 대화의 감정 격양(성량 급등 · 피치 상승 · 에너지 급변)을 온디바이스로 감지해 프리롤부터 자동 녹음하는 iOS 앱. SwiftUI · 2-Stage VAD · 앱 잠금/파일 암호화 · 코어 XCTest 45 + DSP 시나리오 11 |
| [quoguri-blog](https://github.com/Shye-Seo/quoguri-blog) | Astro 7 정적 블로그 — 애드센스·쿠팡 파트너스 카드, SEO·RSS·사이트맵, GitHub Actions → GitHub Pages 배포 |
| [paws-cycle-diet](https://github.com/Shye-Seo/paws-cycle-diet) | 50종 도트펫과 함께 쓰는 생리주기·다이어트 웹앱. 빌드 도구 없는 바닐라 JS, 모바일 세이프 에어리어 대응, 홈 화면에 추가(PWA) |
| [Python_game31](https://github.com/Shye-Seo/Python_game31) | 웹에서 바로 실행되는 미니게임 4종 — 배스킨라빈스31 필승 AI · 숫자야구 · 반응속도 · 짝맞추기 |

---

## 🛠 Tech Stack

**Frontend**
<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript_5.9-3178C6?style=flat-square&logo=typescript&logoColor=white" />
<img alt="Next.js" src="https://img.shields.io/badge/Next.js_14-000000?style=flat-square&logo=nextdotjs&logoColor=white" />
<img alt="React" src="https://img.shields.io/badge/React_18-61DAFB?style=flat-square&logo=react&logoColor=black" />
<img alt="Vite" src="https://img.shields.io/badge/Vite_5-646CFF?style=flat-square&logo=vite&logoColor=white" />
<img alt="Tailwind" src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" />

**Backend**
<img alt="PHP" src="https://img.shields.io/badge/PHP_8.2-777BB4?style=flat-square&logo=php&logoColor=white" />
<img alt="Node" src="https://img.shields.io/badge/Node.js_20-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white" />
<img alt="Fastify" src="https://img.shields.io/badge/Fastify_·_zod-000000?style=flat-square&logo=fastify&logoColor=white" />
<img alt="pnpm" src="https://img.shields.io/badge/pnpm_workspace-F69220?style=flat-square&logo=pnpm&logoColor=white" />
<img alt="Composer" src="https://img.shields.io/badge/Composer-885630?style=flat-square&logo=composer&logoColor=white" />
<img alt="REST" src="https://img.shields.io/badge/REST_·_Webhook-0F2A3D?style=flat-square" />

**Data**
<img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL_16-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
<img alt="MySQL" src="https://img.shields.io/badge/MySQL_8.0_InnoDB-4479A1?style=flat-square&logo=mysql&logoColor=white" />
<img alt="Redis" src="https://img.shields.io/badge/Redis_queue_adapter-DC382D?style=flat-square&logo=redis&logoColor=white" />
<img alt="PDO" src="https://img.shields.io/badge/PDO_·_Prepared_Statements-8892BF?style=flat-square&logo=php&logoColor=white" />

**Test & Quality**
<img alt="Vitest" src="https://img.shields.io/badge/Vitest-4C9A2A?style=flat-square&logo=vitest&logoColor=white" />
<img alt="PHPUnit" src="https://img.shields.io/badge/PHPUnit-777BB4?style=flat-square&logo=php&logoColor=white" />
<img alt="Playwright" src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" />
<img alt="XCTest" src="https://img.shields.io/badge/XCTest-F05138?style=flat-square&logo=swift&logoColor=white" />
<img alt="ESLint" src="https://img.shields.io/badge/ESLint_·_tsc_strict-4B32C3?style=flat-square&logo=eslint&logoColor=white" />

**Ops · Observability**
<img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" />
<img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
<img alt="Prometheus" src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" />
<img alt="FFmpeg" src="https://img.shields.io/badge/FFmpeg_6.0-007808?style=flat-square&logo=ffmpeg&logoColor=white" />

---

## 📊 GitHub Stats

<div align="center">
  <img alt="Engineering footprint" src="assets/footprint-2070.svg" width="100%" />
<br /><br />
  <img alt="GitHub contributions" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Shye-Seo&amp;theme=github_dark" width="100%" />
<br />
  <img height="180" alt="Most commit language" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Shye-Seo&amp;theme=github_dark" />
  <img height="180" alt="Repos per language" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=Shye-Seo&amp;theme=github_dark" />
</div>

위 왼쪽 카드는 이 저장소에 커밋된 정적 SVG이고, 아래 세 카드는 GitHub 활동 그래프입니다. 세 프로젝트의 실력 증거는 위 **검증 재현** 명령으로 직접 확인하실 수 있습니다.

---

## 📫 Contact

<div align="center">

<a href="mailto:seounghye95@naver.com"><img alt="Email" src="https://img.shields.io/badge/Email-seounghye95@naver.com-03C75A?style=flat-square&logo=naver&logoColor=white" /></a>
<a href="https://github.com/Shye-Seo"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-Shye--Seo-181717?style=flat-square&logo=github&logoColor=white" /></a>
<a href="https://blog.naver.com/shye_s"><img alt="Blog" src="https://img.shields.io/badge/Blog-blog.naver.com%2Fshye__s-03C75A?style=flat-square&logo=naver&logoColor=white" /></a>

<sub>커머스 SaaS·프로덕트 개발 4년 차 · 정보처리기사 · 부산</sub>

<sub>© 2026 서승혜. All rights reserved. 저장소의 코드·문서·화면 구성의 무단 복제·배포·상업적 이용을 허용하지 않습니다.</sub>

</div>
