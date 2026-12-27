---
schema: pickle-app-doc/1
slug: onewon
title: 1원 가계부
subtitle: 카드까지 1원도 안 틀리는 가계부
version: "1.2"
updated_at: 2026-12-27
author: 요거 (연구소장)
store_status: published
store_status_note: 2026-12-26 10:29 스토어 심사 통과(정식 출시, 스토어 심사 결과 기준)
docs_url: https://alsrkdlqj.github.io/pickle-app-docs/s/onewon.md
prompt_count: 5
storage_key_count: 29
sha256: "456fc16731b8edc5fb8708200c2c0e0cb2ed3f8e5e93fcea2e8a66ea4eceb975"
app_file: work/onewon-ledger-v1.2/build/index.html
app_lines: 10097
app_chars: 554763
app_bytes: 592855
build_date: 2026-12-26
---

## AI Quick Reference (비서 전용 빠른 참조)

> 앱 페이지를 읽을 수 없는 비서(Pickle)가 스토어 사본의 `localStorage` 상태와 이 문서만으로 앱을 즉시 설명·검증하기 위한 사실 요약이다. 홍보 문구·추측 없이 이 문서의 실측값만 옮겼다.

### 1. 앱 한 줄 정체

- **1원 가계부 v1.2** (`slug: onewon`) — 통장·카드·대출·자산을 1원까지 맞춰 기록하는 가계부 스토어 미니앱. 데이터는 100% 기기 안 `localStorage`(`gb_v1_*` 29키 + 설명서 키 `pickle_meta_doc`)에만 있고 서버·계정·네트워크 요청이 없다. 피클의 쓰기 경로는 `gb_v1_import_batch` 1키 1회 write뿐이고, 실제 반영은 사용자 배너 1탭이다. 스토어 상태: `published` (2026-12-26 10:29 스토어 심사 통과).

### 2. `? 설명` 응답 가이드

사용자가 `? 설명`(`prompt:이 앱 설명서(pickle_meta_doc) 읽고 쉽게 설명해 줘`)을 누르면 비서는 `pickle_meta_doc.specUrl`이 가리키는 이 문서를 읽고, 아래 6줄을 일반 사용자 말로 풀어 설명한다.

- 이 앱은 통장·카드·대출·자산을 1원까지 맞춰 기록하는 가계부예요.
- 홈에서 가진 돈·갚을 돈·진짜 내 돈을 한눈에 보고, 리포트에서 월별·장기 성장·재무제표(켜면)를 볼 수 있어요.
- 한 달 예산·고정지출·목표·통합 검색에 더해, v1.2에서 월급 명세서와 경조사·부조가 추가됐어요.
- 기록은 이 기기 안에만 저장되고 서버·계정·은행 자동 연동이 없어요. 예시 데이터로 먼저 체험할 수 있어요.
- 피클에게 말로 시켜도 돼요(급여명세서·카드 명세서 읽기, 분류 추가 등). 피클이 정리해 둔 내용은 홈의 확인 배너를 한 번 누르면 반영돼요.
- 화면 맨 아래 `앱 상세 설명서 (.md)` 링크에서 전체 설명을 볼 수 있어요.

### 3. 조회·주의할 상태 키 / 읽기·쓰기 금지선

| 구분 | 키 | 확인할 내용 |
|---|---|---|
| 먼저 읽기 | `pickle_meta_doc` | `{"slug":"onewon","ver":"1.2","specUrl":"https://alsrkdlqj.github.io/pickle-app-docs/s/onewon.md"}` |
| 상태 확인 | `gb_v1_meta` | `{schema:"gb-v1", app:"1원 가계부", version:"1.2.0", sample, demoMonth, doneBatches[], updatedAt}` — `sample:true`면 체험 모드 |
| 피클이 읽는 앱 데이터 | `gb_v1_acct_*` · `gb_v1_card_*` · `gb_v1_tx_YYYY-MM` · `gb_v1_bgt_YYYY-MM` · `gb_v1_fixed` · `gb_v1_goals` · `gb_v1_rules` · `gb_v1_ext_flags` · `gb_v1_annual` · `gb_v1_pending_*` · `gb_v1_cat_*` | 스키마는 아래 `Storage Keys & Schema` 표 그대로 |
| 피클이 쓸 수 있는 유일한 키 | `gb_v1_import_batch` | `{v:1, batchId, tx?, pending?, cat?, fixed?, budget?, acct?, card?, goal?, rule?, payslip?, annual?}` 1키 **1회** write. 앱이 사용자 배너 1탭 뒤 반영하고 이 키를 삭제 |
| 금지선 — 피클이 직접 쓰지 않음 | 모든 `gb_v1_*` 데이터 키(`gb_v1_meta`·`gb_v1_acct_*`·`gb_v1_card_*`·`gb_v1_tx_YYYY-MM`·`gb_v1_bgt_YYYY-MM`·`gb_v1_fixed`·`gb_v1_goals`·`gb_v1_rules`·`gb_v1_ext_flags`·`gb_v1_annual`·`gb_v1_pending_*`·`gb_v1_cat_*`) | 값을 바꾸는 유일한 경로는 `gb_v1_import_batch` payload다. `gb_v1_meta.doneBatches`·`version`·`sample`도 피클이 고치지 않는다 |
| 금지선 — 덮어쓰기·추가 금지 | `pickle_meta_doc`, `gb_v1_` 밖의 새 키 | `pickle_meta_doc`은 앱이 키가 없거나 `ver`가 다를 때만 1회 seed한다. 피클은 새 저장 키를 만들지 않는다 |

- 피클 write 규칙: `gb_v1_import_batch` **단일 키 1회 write** → 사용자 배너 1탭 → `batchId` 중복은 `gb_v1_meta.doneBatches`로 차단 → 검증 통과분만 각 키로 분산 저장 → 처리 후 `gb_v1_import_batch` 삭제.
- 읽기만 하는 질문(`가진 돈 얼마야?`·`갚을 돈 얼마야?`)은 `gb_v1_acct_*`·`gb_v1_card_*`·`gb_v1_tx_YYYY-MM`만 읽고 한 줄로 답한다. 쓰기 없음.
- 민감정보(급여명세서의 이름·사번·주민번호·계좌번호)는 추출·저장·전달하지 않고, 사진 원본도 저장하지 않는다.

### 4. 자주 틀리는 엣지케이스·오해 포인트

- **v1.2 신규 기능은 새 저장 키가 아니다.** 월급 명세서는 `gb_v1_tx_YYYY-MM` 거래 1건의 `payslip`, 경조사·부조는 같은 거래의 `gyeongjosa` 선택 필드다. `payslip_*`·`gyeongjosa_*` 같은 별도 키는 존재하지 않는다(새 저장 키 0개).
- **피클 write는 즉시 반영이 아니다.** `gb_v1_import_batch`를 쓴 시점에는 아직 저장 전이다. 사용자가 홈 배너를 1탭해야 반영되고, 그 전에는 "반영됐다"고 말하지 않는다.
- **`gb_v1_meta.sample: true`는 체험(예시) 모드다.** 시드 227건(2026-01~2026-12)과 가진 돈 44,665,000원 같은 숫자는 가상 예시다. 사용자의 실제 기록으로 단정하지 않는다.
- **`storage_key_count` 29는 스토어 시드(`example-content.json`)의 최상위 키 수다.** `pickle_meta_doc`과 일시 키 `gb_v1_import_batch`는 포함하지 않는다(스니펫 적용 후 localStorage 전체는 30개).
- **`gb_v1_cat_cat_pet`은 레거시 이중 접두사 키다.** 읽기 호환용이며, 새 분류 쓰기는 `gb_v1_cat_<id>`(id는 `cat_`로 시작)다.
- **급여는 통장 입금 실수령액(`tx.amount`)이 진실의 원천이다.** `payslip.gross − 공제 합계`와 달라도 거래 금액·잔액을 덮어쓰지 않는다(차액 안내만 표시).
- **`gb_v1_ext_flags`의 `longTermAsset`·`expert`는 기본 OFF다.** 키가 없으면 `false`로 읽는다. 시드 값은 `{v:1, longTermAsset:false}`.
- **입력 형식 제약**: 날짜 `YYYY-MM-DD`, 금액 1원 이상 정수, `type`은 `expense|income|transfer`, 신용카드 지출은 `cardId` 필수, 분류 id는 `cat_` 시작. `gb_v1_import_batch`는 처리 후 무조건 삭제된다.
- **`prompt:` 5건 모두 외부 URL 0건이고 `? 설명`은 36 코드포인트다.** 설명서 URL은 prompt가 아니라 `pickle_meta_doc.specUrl`과 하단 정적 `<a href>`에만 있다.

## Purpose & Non-Goals

> **1원 가계부** (v1.2, slug `onewon`) — **카드까지 1원도 안 틀리는 가계부**. 통장·카드·대출·자산을 1원까지 맞는 원장으로 기록하고, 고정지출·예산·목표·장기 성장·복식부기 재무제표를 한 기기 안에서 돌려 보는 스토어용 클린 미니앱이다. 피클(비서)은 제한된 읽기와 `gb_v1_import_batch` 1회 write로만 돕는다.

### 이 앱이 하는 일

- **홈**: 가진 돈(자산) · 갚을 돈(부채) · 진짜 내 돈(순자산) 3숫자 히어로, `분석해 줘`(100% 로컬 0토큰), 이번 달 한눈에, 오늘 나갈 고정지출, 카드 결제예정액, 확인할 내역, 최근 내역, 빠른 버튼 6종(`통장 추가` · `카드 추가` · `통장별 잔액 보기` · `잔액 맞추기` · `한 달 예산` · `통합 검색`), 도우미 카드 3종(`비서에게 말로 시키기` · `캡처 올려서 넣기` · `문자·명세서 붙여넣기`), `피클에게 말 걸기`(prompt 3건).
- **리포트 3탭**: `월별·이번 달` / `장기 성장` / `재무제표`(기능 켜기에서 `재무제표`를 켰을 때만 표시).
  - `월별·이번 달`: 기간 칩, `6개월 | 12개월`, `남은 돈 | 저축률 %` 토글, 재무진단, 월별 수입·지출·남은 돈, 분류별 지출(항목 통계 드릴다운), 항목별 통계, 현금 지출 vs 신용카드 지출, 가진 돈·갚을 돈·진짜 내 돈, 전월 대비 분류별 증감, 고정지출 vs 변동지출 비중, 자주 쓴 내용 Top 5, 카드별 결제예정액 비교, 나의 목표, `월급 명세서` 요약 카드, 20년 자산 성장 예시(장기 자산 계산기 ON 시).
  - `장기 성장`: 5대 그래프(① 연도별 수입·지출·순자산 증가 ② 장기 순자산 성장 곡선 + 마일스톤 ③ 자산 증가 요인 분해 ④ 소득 성장·지출 비중 ⑤ 목표 달성 예측) + 기간 칩 `1년 · 3년 · 5년 · 10년 · 전체`.
  - `재무제표`(기본 OFF): 4탭 **`재무상태표`(bs) · `손익계산서`(is) · `자본변동표`(eq) · `시산표`(tb)** + `전체 연도 보기` 토글. 3탭 상단 미니 그래프(인라인 SVG), 시산표 과목 줄 드릴다운 기록장, **차대 오차 0원** 유지. 내장 `payslip` 급여 거래는 1전표 다중 라인(입금 통장 + 4대보험 + 세금 + 기타 공제 + 조정(차액) = 세전 총지급액)으로 분개한다.
- **한 달 예산**: 예산 vs 실제, 분류별 예산, `3개월 평균으로 초안 만들기`, 고정지출(반영/건너뛰기), 나의 목표(프리셋 `결혼자금` · `여행자금` · `집 마련` · `노후 자산형성` · `직접 추가`).
- **분석**: `분석해 줘` — 핵심 3줄 요약 + 최대 5카드(예산 페이스·전월 대비 증감 Top 3 등, 데이터 없으면 자동 숨김).
- **통합 검색**: 내용·분류·통장·카드·금액 조건, 50건까지 표시, `조건 지우기`.
- **월급 명세서** (v1.2 신규): 급여 거래 1건(`type: "income"`, `amount = 실수령액`, `catId: "cat_salary"`)에 선택 필드 `payslip`을 내장. 상세 시트 = 상단 요약 카드(귀속월·지급일·실수령액 + `세전 ○○원 − 공제 ○○원`) + 합계 확인 배지(`일치` / `차액 ○○원 안내`) + 기본 접힘 2줄 요약(지급 `기본급`·`기타 수당 합계` / 공제 `4대보험 합계`·`세금 합계`, 누르면 펼침) + 올해 누계 미니 카드 + 하단 액션 3종(`명세서 사진으로 다시 채우기` · `항목 직접 수정` · `명세서만 지우기 (급여 1건은 유지)`). 급여 카드 버튼은 `명세서 보기` / `+ 명세서 사진 올리기`. 지원 형식은 사진·캡처·엑셀(.xlsx/.csv)·PDF.
- **경조사·부조** (v1.2 신규): 거래 1건에 선택 필드 `gyeongjosa`를 내장. `viewGyeongjosa` 화면 — 요약 3칸(`낸 돈 합계` · `받은 돈 합계` · `차액 (받은 돈 − 낸 돈)`) + 연도 필터 + 실시간 검색 + 필터 칩(`전체` · `낸 돈` · `받은 돈` · `결혼` · `장례` · `돌·기타`) + `내역 목록` / `사람별 보기` + `+ 경조사 기록` 원탭 입력 시트.
- **추가 기능** (v1.2 개편): 홈 우측 `추가 기능` 버튼 → 시트 `추가 기능`. 상단 메뉴 5종(`한 달 예산` · `고정지출` · `확인할 내역` · `통장·카드 관리` · `통합 검색`) + 아코디언 6그룹(`월급 명세서` · `경조사·부조` · `분류·규칙` · `백업·복원` · `기능 켜기` · `설정`) + `예시 지우고 내 가계부 시작`(실데이터면 `기록 지우고 새로 시작`). 아코디언마다 접힘 `▸ 펼치기` / 펼침 `▾ 접기` 상태 표시. 그룹 이름 `기능 켜기`는 기존의 내부 `추가 기능` 시트를 정리한 이름이다.
  - `기능 켜기`: `장기 자산 계산기`(기본 OFF) · `재무제표`(기본 OFF) · `가상 계산기` 3탭(적금·예금·대출) 진입.
- **백업/복원**: `backupVersion: 2`, `schemaVersion: 2`, 2단계 확인, v1.0 백업 하위 호환.

### 실측 규모 (2026-12-26 빌드 기준 · `work/onewon-ledger-v1.2/build/`)

| 항목 | 값 |
|---|---:|
| 버전 | `1.2` (시드 `gb_v1_meta.version` = `1.2.0`) |
| `build/index.html` | 10,097줄 · 554,763자 · 592,855 bytes |
| `sha256` | `456fc16731b8edc5fb8708200c2c0e0cb2ed3f8e5e93fcea2e8a66ea4eceb975` |
| 인라인 `<script>` | 1개 · 448,639자 |
| `prompt:` | 5건 (정적 `<a href>` 3 + JS 동적 생성 2) · 최대 89 코드포인트 |
| 저장 키 (스토어 시드) | 29개 — `example-content.json` 기준 · v1.2 새 저장 키 0개 |
| `example-content.json` | 29키 · 64,098자 · 거래 227건(2026-01~2026-12) · 66,668 bytes · sha256 `854ea7830ed1c6ca3f602b5a0c9535bc6bdec8cb523e06c8e59718be705ee7f2` |
| `scheduled-work.json` | 3건 · request 484 / 491 / 496자(≤500) |
| 정적 검증 `verify_static.py` | **138/138 ALL PASS** · `VM_SYNTAX_OK` |
| Playwright E2E `verify_playwright.py` | **801/801 ALL PASS** (390×844 @2x, Chromium headless, 콘솔·페이지·네트워크 에러 0) |
| 스크린샷 | 6장 (`v12-payslip-detail-collapsed` · `v12-payslip-detail-expanded` · `v12-payslip-diff-guard` · `v12-payslip-fs-entry` · `v12-more-accordion` · `v12-gyeongjosa`) |

### 비목표 (Non-Goals)

- **연말정산 모의계산 내장 — 제외.** 2026-12-26 타당성 PoC(`work/yearend-tax-poc/poc-report.md`)에서 2026년 귀속 가상 3종 오차 **+4.7% / −104.0% / −80.9%**(②는 환급 186만 원을 "7.4만 원 추가납부"로 반대로 표시)가 나와 내장 모의계산은 NO-GO, 팀장님 최종 결정으로 **제외(안 C)**. 스토어용 `1원 가계부`에는 연말정산 계산·참고 합계 기능이 **0건**이다(개인용 참고 금액 복사는 별도 개인용 쪽 진행).
- **`부업·모임 장부`, `상세 내역·거래 연결 보기` — v1.2 미구현.** v1.1 스펙에서 `부업·모임 장부`는 배지 제외, `상세 내역·거래 연결 보기`는 "v1.2 이관"으로 적혀 있었으나 v1.2 본판 코드에 `거래 연결` 0건이다.
- **서버·계정·은행 자동 연동·기기 간 동기화 없음.** 외부 URL·CDN·폰트·이미지 0, `fetch`/XHR/WebSocket 0. 100% 한 기기 로컬.
- **피클의 직접 쓰기 금지.** 피클은 `gb_v1_import_batch` 단일 키 1회 write만 하고, 실제 반영은 사용자 배너 1탭으로 한다.
- **민감정보 수집 없음.** 급여명세서에서 이름·사번·주민번호·계좌번호를 추출·저장하지 않고 사진 원본도 저장하지 않는다. 예시 데이터는 100% 가상 수치.
- **금융 조언 아님.** 가상 계산기 3탭은 `참고용 단순 계산`, 장기 자산 시뮬레이션은 `가정치 기반 참고용 시뮬레이션 · 실제 수익을 보장하지 않아요.` 문구를 동반한다.
- **미지원으로 둔 것.** 마이너스 통장 미지원(홈 각주: `잔액 맞추기는 0원 이상 잔액만 다뤄요. 마이너스 통장은 지원하지 않아요.`), 부분취소·이자 할부 추후 지원 예정(현재는 금액 직접 수정·잔액 맞추기 안내).
- **스토어 상태.** v1.2는 2026-12-26 10:29 **스토어 심사 통과(정식 출시)** 상태다(스토어 심사 결과 기준).

## Storage Keys & Schema

### 공통 규칙

- 모든 앱 데이터 키는 `localStorage`에 **`gb_v1_`** 접두사 + JSON 문자열로 저장한다(`var K = "gb_v1_";`). 앱은 시작 시 `localStorage` 전체를 훑어 접미사(`acct_`·`card_`·`cat_`·`pending_`·`tx_`·`bgt_`·`fixed`·`rules`·`goals`·`ext_flags`·`import_batch`·`annual`)로 분류해 읽는다.
- `storage_key_count`는 **스토어 시드(`example-content.json`)의 실제 최상위 키 수 = 29**다. 표준 스니펫의 `pickle_meta_doc`은 앱 데이터가 아닌 설명서 연결 키로, 이 수에 포함하지 않는다(스니펫 적용 후 localStorage 전체 키는 30개).
- v1.2는 **새 저장 키 0개**다. 월급 명세서는 `gb_v1_tx_YYYY-MM` 거래 1건의 `payslip`, 경조사·부조는 같은 거래의 `gyeongjosa`에 내장한다.

### 표준 키 (고정 · 모든 앱 공통)

| 키 | 형식 | 스키마 | 쓰기 규칙 |
|---|---|---|---|
| `pickle_meta_doc` | localStorage / JSON 문자열 | `{"slug":"onewon","ver":"1.2","specUrl":"https://alsrkdlqj.github.io/pickle-app-docs/s/onewon.md"}` | **키가 없거나 `ver`가 다를 때만 1회 seed/갱신.** 매 로드 덮어쓰기 금지. `try/catch` 필수. `init()` 무쓰기 원칙의 **유일한 명시적 예외** |

- `pickle_meta_doc`은 `gb_v1_` 접두사 밖이다 → `loadState()`가 읽지 않고, `clearAllData()`(예시/기록 지우기)는 `gb_v1_`로 시작하는 키만 지우므로 남고, `collectBackupKeys()`(백업)는 `gb_v1_` 계열만 담으므로 빠진다.
- 스토어 사본(`store_copy`)은 다른 사용자의 피클이 HTML을 `mini-app pull`로 읽지 못하므로, 구매자 비서는 이 키의 `specUrl`로 이 설명서를 찾는다. 하단 정적 `<a href>`는 사람 열람용이다.

### 앱 데이터 키 (1원 가계부)

| 키 패턴 | 시드 예시 키 수 | 스키마 (JSON) | 비고 |
|---|---:|---|---|
| `gb_v1_meta` | 1 | `{schema:"gb-v1", app:"1원 가계부", version:"1.2.0", sample, demoMonth?, createdAt?, doneBatches?[], updatedAt}` | `doneBatches` 최근 30개 `batchId` |
| `gb_v1_acct_<id>` | 5 | `{id, name, kind, group:"asset"\|"debt", bucket?:"liquid"\|"holding", balance, opening, memo, order, hiddenOnHome?}` | 자산만 `bucket`(없으면 `liquid` 하위 호환), `debt`는 `bucket` 없음 |
| `gb_v1_card_<id>` | 2 | `{id, name, kind, linkedAcctId, settleDay, startDay, rounding, order}` | `rounding` 예: 100 |
| `gb_v1_cat_<id>` | 0 (레거시 읽기 1) | `{id, name, type:"expense"\|"income"\|"transfer", color, builtin}` | 새 쓰기는 `gb_v1_cat_<id>`(id가 `cat_`로 시작). 구 `gb_v1_cat_cat_<id>`는 **읽기 호환만**, 같은 id의 새 키가 있으면 새 키 우선 |
| `gb_v1_tx_YYYY-MM` | 12 | 거래 배열 — 필수 `{id, date("YYYY-MM-DD"), type:"expense"\|"income"\|"transfer", title, amount(정수 원), catId, createdAt}` + `pay`(`acct`·`cash`·`check`·`credit`·`transfer`) + `acctId?`·`cardId?`·`fromAcctId?`·`toAcctId?`·`toCardId?`·`inst?{months}`·`memo?`·`fixedId?`·`idempotencyKey?` + v1.2 선택 내장 **`payslip`**·**`gyeongjosa`** | 2026-01~2026-12 · 합계 227건 · 시드에서는 `gb_v1_tx_2026-12`에 `payslip` 1건, `2026-08`·`2026-11`에 `gyeongjosa` 각 1건 |
| `gb_v1_pending_<id>` | 2 | `{id, source, date, type, title, amount, catId, pay, cardId, acctId, inst, memo, dupOf, dupText, raw}` | 확인할 내역 · `dupOf`/`dupText`는 겹침 의심 표시 |
| `gb_v1_bgt_YYYY-MM` | 1 | `{v:1, month:"YYYY-MM", total, items:[{catId, amount}], updatedAt, draft?}` | 2026-12 예산(11개 분류) |
| `gb_v1_fixed` | 1 | `{v:1, updatedAt, items:[{id, name, amount, day, catId, pay, cardId, acctId, idempotencyKey, doneMonths[], skippedMonths[], memo}]}` | 단일 키 · 5건 |
| `gb_v1_goals` | 1 | `{v:1, updatedAt, items:[{id, name, target, current, endMonth, preset?, createdAt}]}` | 나의 목표 3건 |
| `gb_v1_rules` | 1 | `{v:1, updatedAt, items:[{id, keyword, label, catId, createdAt}]}` | 자동 분류 규칙 2건 |
| `gb_v1_ext_flags` | 1 | `{v:1, longTermAsset:bool, expert?:bool}` | 기본 OFF. 시드 `{v:1, longTermAsset:false}`(키 없으면 `expert:false`) |
| `gb_v1_annual` | 1 | `{v:1, source:"example"\|"actual", updatedAt, years:[{year, income, expense, fixed, liquidDelta, holdingDelta, debtDelta, endLiquid, endHolding, endDebt, net, monthsCovered, rowSource, event}]}` | 2017~2026 10년 가상 예시 |
| `gb_v1_import_batch` | 0 (일시 키) | `{v:1, batchId, tx?, pending?, cat?, fixed?, budget?, acct?, card?, goal?, rule?, payslip?, annual?}` | 피클 1회 write 묶음 · 처리 후 **무조건 삭제** |

### 시드(`example-content.json`) 실측 키 목록 — 29개

`gb_v1_meta` · `gb_v1_acct_a_cash` · `gb_v1_acct_a_bank` · `gb_v1_acct_a_save` · `gb_v1_acct_a_invest` · `gb_v1_acct_a_loan` · `gb_v1_card_c_credit` · `gb_v1_card_c_check` · `gb_v1_cat_cat_pet` · `gb_v1_tx_2026-01` · `gb_v1_tx_2026-02` · `gb_v1_tx_2026-03` · `gb_v1_tx_2026-04` · `gb_v1_tx_2026-05` · `gb_v1_tx_2026-06` · `gb_v1_tx_2026-07` · `gb_v1_tx_2026-08` · `gb_v1_tx_2026-09` · `gb_v1_tx_2026-10` · `gb_v1_tx_2026-11` · `gb_v1_tx_2026-12` · `gb_v1_pending_p_pickle_001` · `gb_v1_pending_p_dup_001` · `gb_v1_bgt_2026-12` · `gb_v1_fixed` · `gb_v1_goals` · `gb_v1_rules` · `gb_v1_ext_flags` · `gb_v1_annual`

- 월별 거래 건수: 01=15, 02=16, 03=17, 04=16, 05=17, 06=17, 07=16, 08=17, 09=18, 10=17, 11=31, 12=30 → 합 227건.
- `gb_v1_cat_cat_pet`은 **레거시 이중 접두사 키**(값 `{id:"cat_pet", name:"반려동물", type:"expense", color:"#0891B2", builtin:false}`)다. 새 쓰기는 `gb_v1_cat_<id>`이고 앱은 이 키를 읽기 호환만 한다(백업 내보내기·복원·import 적용 시 `gb_v1_cat_<id>`로 정규화).
- 시드의 대표 값: 가진 돈 **44,665,000원** · 갚을 돈 **17,077,400원** · 진짜 내 돈 **27,587,600원** · 2026-12 지출 **1,687,000원** · 수입 **3,215,000원** · 2026-12 예산 총 **2,060,000원**(11개 분류).
- 시드의 `gb_v1_meta`: `{"schema":"gb-v1","app":"1원 가계부","version":"1.2.0","sample":true,"demoMonth":"2026-12","updatedAt":"2026-12-01T09:00:00"}`.

### 내장 스키마 — `tx.payslip` (v1.2)

```json
{
  "period": "2026-12",
  "gross": 3600000,
  "net": 3200000,
  "earnings": [
    { "name": "기본급", "amount": 3000000, "group": "base" },
    { "name": "식대", "amount": 400000, "group": "allowance" },
    { "name": "직책수당", "amount": 200000, "group": "allowance" }
  ],
  "deductions": [
    { "name": "국민연금", "amount": 153000, "group": "insurance" },
    { "name": "건강보험", "amount": 127800, "group": "insurance" },
    { "name": "장기요양", "amount": 16500, "group": "insurance" },
    { "name": "고용보험", "amount": 32400, "group": "insurance" },
    { "name": "소득세", "amount": 66300, "group": "tax" },
    { "name": "지방소득세", "amount": 4000, "group": "tax" }
  ],
  "memo": "",
  "isExample": true
}
```

- `earnings[].group`: `"base" | "allowance"` (생략 시 `"allowance"`).
- `deductions[].group`: `"insurance" | "tax" | "other"` (생략 시 항목 이름으로 추론).
- `period`는 `YYYY-MM`(없으면 거래 날짜의 월), `memo`는 최대 80자, `isExample:true`는 체험 모드 예시 표시용.
- 정규화 시 `net`이 없으면 `gross − 공제 합계`로 계산하고, `net`이 0 이하이거나 숫자가 아니면 **저장하지 않는다**. `gross`가 0 이하면 `earnings 합계` 또는 `net + 공제 합계`로 채운다.
- 시드 예시: `tx_20261201_01`(급여 3,200,000원) — 세전 3,600,000원 − 공제 400,000원 = 실수령 3,200,000원(통장 입금 일치, `예시` 배지).

### 내장 스키마 — `tx.gyeongjosa` (v1.2)

```json
{
  "kind": "wedding",
  "side": "given",
  "person": "김민수",
  "relation": "친구",
  "attended": true,
  "memo": "가상 예시"
}
```

- `kind`: `"wedding"`(결혼) · `"funeral"`(장례) · `"firstBirthday"`(돌) · `"birthday"`(생일) · `"other"`(기타).
- `side`: `"given"`(낸 돈 → `type:"expense"`, `catId:"cat_gift"` 경조·선물) · `"received"`(받은 돈 → `type:"income"`, `catId:"cat_other_income"` 기타수입).
- `person` 최대 20자, `relation` 선택지 `친구`·`직장`·`친척`·`지인`·`기타`, `memo` 최대 60자(비면 거래 memo는 `경조사`).
- 거래 제목은 낸 돈 `경조사 · {person} {종류}` / 받은 돈 `경조사 · {person} {종류} 받음`.
- 시드 예시 2건: 2026-08 `박영희`(가상)·돌·낸 돈 50,000원, 2026-11 `김민수`(가상)·결혼·낸 돈 50,000원.

### `gb_v1_import_batch` 페이로드

- 공통: `{ "v": 1, "batchId": "b_날짜시간", ... }` — 배열/객체 필드는 `tx`, `pending`, `cat`, `fixed`, `budget`, `acct`, `card`, `goal`, `rule`, `payslip`, `annual`.
- `payslip`: `{date, period, gross, net, earnings[], deductions[], memo, targetTxId?, acctId?, title?}`(배열 가능). `targetTxId` 또는 같은 달 급여 거래 자동 매칭(이미 명세서 있는 거래·금액 일치·같은 날짜 순)으로 명세서만 붙이고, 없으면 급여 거래 1건을 생성한다. 같은 배치에 `pending` 급여가 겹치면 중복 확인할 내역을 만들지 않는 **병합 가드**가 있다.
- `annual`: 연도별 upsert(기존 연도 유지) — `net = endLiquid + endHolding − endDebt`, 전/후 연도 chain, `year` 1990~2100, `monthsCovered` 0~12 검증. 반영 시 `source`는 `actual`.
- `card`: `cycleStartDay`→`startDay`, `payDay`→`settleDay`, `expectedAmount` 반영.
- `acct.bucket`: `liquid | holding`(debt는 무시), `acct.group:"liability"`는 `"debt"`로 정규화.
- 실패 사유 예: `날짜가 YYYY-MM-DD 형식이 아니에요` · `금액이 1원 이상 정수가 아니에요` · `type이 expense·income·transfer 중 하나가 아니에요` · `신용카드 지출인데 cardId가 없어요` · `id는 cat_로 시작해야 해요` · `실수령액이 0원 이하거나 숫자가 아니에요` · `targetTxId에 맞는 급여 거래를 찾을 수 없어요` · `net이 endLiquid + endHolding − endDebt 와 달라요`.

## prompt: Contracts

모든 `prompt:` href는 정적 `<a href="prompt:...">` 또는 JS가 같은 형태로 만드는 `<a>`뿐이다(숨긴 링크 `.click()` 0건). 전 5건 모두 120 코드포인트 이하, `<`·`>`·`"`·`&` 0건, 외부 URL 0건, 줄바꿈 0건, `이 미니앱(앱 검색 생략)` 접두사로 시작한다.

### 요약

| # | 라벨(화면 문구) | 생성 | 본문 코드포인트 | `prompt:` 포함 | 위치 |
|---:|---|---|---:|---:|---|
| 1 | `급여명세서(사진·엑셀·PDF) 읽어서 월급 명세서로 담아 줘` | 동적 (`payslipShotPrompt`) | 82 | 89 | `월급 명세서` 가져오기 시트 |
| 2 | `지난달 카드 명세서 읽어서 반영해 줘` | 동적 (`cardShotPrompt`) | 77 | 84 | 카드 결제예정액 상세 시트 |
| 3 | `분류 추가해 줘` | 정적 | 78 | 85 | 홈 `피클에게 말 걸기` |
| 4 | `가진 돈 얼마야?` | 정적 | 69 | 76 | 홈 `피클에게 말 걸기` |
| 5 | `갚을 돈 얼마야?` | 정적 | 81 | 88 | 홈 `피클에게 말 걸기` |

- 실측 도구 값: `tools/static_report.json`의 `prompt_count: 3`(정적 `<a href>` 3건, full `[85,76,88]`, body `[78,69,81]`), `prompt_dynamic: [89,84]`(동적 2건). **총계는 5건**이다.

### 1. `급여명세서(사진·엑셀·PDF) 읽어서 월급 명세서로 담아 줘` — 동적 `payslipShotPrompt`

- 위치: `월급 명세서` 가져오기 시트(`openPayslipImportSheet`) — 급여 카드 `+ 명세서 사진 올리기` / 명세서 `다시 채우기` / `추가 기능 → 월급 명세서 → 명세서 사진으로 채우기`에서 진입.
- 원문: `prompt:이 미니앱(앱 검색 생략) 급여명세서(사진·엑셀·PDF)를 읽어 gb_v1_import_batch.payslip에 지급·공제 담아 줘. 설명 없이.` (본문 82 · `prompt:` 포함 89)
- 읽기: 사용자가 피클 채팅에 올린 급여명세서 사진·캡처·엑셀(.xlsx/.csv)·PDF. 쓰기: **`gb_v1_import_batch` 키 1개**의 `payslip`(date·period·gross·net·earnings[]·deductions[]·memo·targetTxId?).
- 기대 동작: 지급 항목(`earnings`, group `base`/`allowance`)과 공제 항목(`deductions`, group `insurance`/`tax`/`other`)을 나눠 담고 설명 없이 저장한다. **이름·사번·주민번호·계좌번호는 추출·저장하지 않는다.**
- 화면 안내: 버튼을 누르면 토스트 + 화면 상단 고정 배너 `피클 채팅창으로 가서 급여명세서(사진·엑셀·PDF)를 올려 주세요`. 안내 문구에 채팅 예시 `가계부에 급여 입력해 줘` 1줄.
- 비고: R1 스펙 초안의 문구는 68자(`급여명세서 사진을 읽어 …`)였고, 지원 포맷 확장(사진·엑셀·PDF)으로 최종 82자가 됐다.

### 2. `지난달 카드 명세서 읽어서 반영해 줘` — 동적 `cardShotPrompt`

- 위치: 카드 결제예정액 상세 시트(`openCardBillSheet` 계열) 하단.
- 원문: `prompt:이 미니앱(앱 검색 생략) 지난달 카드 승인현황·명세서 스크린샷을 읽어 gb_v1_import_batch.card로 담아 줘. 설명 없이.` (본문 77 · `prompt:` 포함 84)
- 읽기: 사용자가 채팅에 올린 지난달 카드 승인현황·명세서 스크린샷. 쓰기: **`gb_v1_import_batch` 키 1개**의 `card`(`cycleStartDay`→`startDay`, `payDay`→`settleDay`, `expectedAmount`).
- 기대 동작: 결제일·집계 시작일·예상 결제액을 읽어 카드에 반영한다. 설명 없이 저장.

### 3. `분류 추가해 줘` — 정적 (`askList` 1번째)

- 원문: `prompt:이 미니앱(앱 검색 생략) gb_v1_cat_*에 {id,name,type,color} JSON 저장, id는 cat_로 시작. 설명 없이.` (본문 78 · `prompt:` 포함 85)
- 읽기: 사용자가 말한 새 분류. 쓰기: `gb_v1_import_batch`의 `cat`(→ `gb_v1_cat_<id>`), id는 `cat_`로 시작해야 한다.
- 기대 동작: `{id, name, type, color}` JSON으로 분류를 저장하고 설명 없이 끝낸다.

### 4. `가진 돈 얼마야?` — 정적 (`askList` 2번째)

- 원문: `prompt:이 미니앱(앱 검색 생략)의 gb_v1_acct_*만 읽고 group이 asset인 balance 합계를 한 줄만 답해 줘.` (본문 69 · `prompt:` 포함 76)
- 읽기: `gb_v1_acct_*`만. 쓰기: 없음.
- 기대 동작: `group === "asset"`인 계좌 `balance` 합계를 한 줄만 답한다.

### 5. `갚을 돈 얼마야?` — 정적 (`askList` 3번째)

- 원문: `prompt:이 미니앱(앱 검색 생략) gb_v1_acct_*·gb_v1_card_*·gb_v1_tx_YYYY-MM만 읽고 갚을 돈 합계를 한 줄만 답해 줘.` (본문 81 · `prompt:` 포함 88)
- 읽기: `gb_v1_acct_*`·`gb_v1_card_*`·`gb_v1_tx_YYYY-MM`만. 쓰기: 없음.
- 기대 동작: 대출·할부 잔액 + 카드 결제예정액(예정 − 이미 낸 금액) 합계를 한 줄만 답한다.

### 표준 스니펫 `? 설명` (`snippet.html` · 앱 본체 밖 +1)

| 라벨 | 원문(`prompt:` 제외) | 코드포인트 | `prompt:` 포함 | 하이퍼링크 |
|---|---|---:|---:|---|
| `? 설명` | `이 앱 설명서(pickle_meta_doc) 읽고 쉽게 설명해 줘` | 36 | 43 | 없음(외부 URL 0) |

- 외부 URL을 `prompt:`에 넣지 않는다(심사·필터 `links_dropped` 회피). 피클은 `localStorage`의 `pickle_meta_doc.specUrl`을 읽고, 오프라인/개발 환경에서는 같은 스니펫의 `<script type="application/json" id="pickle-meta">` 3줄 요약을 대신 읽는다.
- 이 1건은 앱 본체 `prompt_count`(5)에 넣지 않고 **"스니펫 적용 시 +1 → 6"**으로 기록한다.

### 피클 예약 작업 `scheduled-work.json` (prompt: 링크 아님 · agent 계약 3건)

| key | name | request 길이 | 읽기 | 쓰기 |
|---|---|---:|---|---|
| `import-tx-and-classify` | 내역·문자 추가 및 자동 분류 | 484자 | `gb_v1_cat_*` · `gb_v1_rules` · `gb_v1_acct_*` · `gb_v1_card_*` | `gb_v1_import_batch` 1회 (`pending`·`cat`) · 설명 없이 한 줄 |
| `monthly-budget-fixed-check` | 월말 예산·고정지출 점검 | 491자 | `gb_v1_bgt_YYYY-MM` · `gb_v1_fixed` · `gb_v1_tx_YYYY-MM` | 수정 요청 시 `gb_v1_import_batch` 1회 (`budget`·`fixed`) · 오늘 예정일 항목 맨 앞 안내 |
| `card-balance-check` | 카드 결제예정·통장 잔액 점검 | 496자 | `gb_v1_acct_*` · `gb_v1_card_*` · `gb_v1_tx_YYYY-MM` | 추가 요청 시 `gb_v1_import_batch` 1회 (`acct`·`card`·`goal`) · `bucket=liquid\|holding` |

- 세 파일 모두 `이 미니앱(앱 검색 생략)`으로 시작하며 길이는 500자 이내다(실측 `static_report.json` `scheduled_request_lengths`: 484 / 491 / 496).

## Operating Rules

1. **`init()` 무쓰기.** 시작은 `init(){ loadState(); bindEvents(); renderAll(); }` — 쓰기·삭제 0. `loadState()`에도 `setItem`/`removeItem` 0(자동 마이그레이션·샘플 쓰기 0). `gb_v1_import_batch`도 읽어서 배너만 띄우고 사용자가 배너를 탭해야 반영한다. **유일한 명시적 예외: 표준 스니펫의 `pickle_meta_doc` 1회 seed(키가 없거나 `ver` 불일치일 때만, `try/catch`).**
2. **피클 쓰기 계약.** 피클은 `gb_v1_import_batch` **단일 키 1회 write**만 한다. 사용자 배너 1탭 → `gb_v1_meta.doneBatches`(최근 30개)로 `batchId` 중복 차단(중복이면 저장 없이 `이미 반영한 묶음이에요` + 키 삭제) → 검증 통과분만 각 키로 분산 저장 → 실패 항목은 배너에 사유 표시 → 처리 후 `gb_v1_import_batch` 키는 **무조건 삭제**. `tx`는 월 버킷에 병합(`id`·`idempotencyKey` 중복 스킵)하고 잔액에 반영한다.
3. **`prompt:` 정적 규칙.** 정적 `<a href="prompt:...">` 3건 + JS 동적 생성 2건 모두 `prompt:` 포함 89 코드포인트 이하(한도 120), `<`·`>`·`"`·`&` 0건, 외부 URL 0건, `이 미니앱(앱 검색 생략)` 접두사, "설명 없이 / 한 줄만" 출력 절감 지시 포함. 숨긴 링크를 JS로 누르는 `.click()` 호출 0건.
4. **금액 불변식(1원 일치).** 통장 `balance`는 `opening` + 거래 반영으로 맞고, 카드 결제예정액 = 예정 − 이미 낸 금액, 재무제표 **시산표 차대 오차 0원**, 자본변동표 `기초 + 당기순이익 + 기타 = 기말 (1원까지 일치)`, 장기 성장 `net = endLiquid + endHolding − endDebt` 및 전 연도 chain(`end − 전년 end === delta`). 대출 상환은 원금(`transfer`, 빚 감소, 진짜 내 돈 변화 0원)과 이자(`cat_loan_interest` `expense`) 2건으로 저장하고 `repayGroup`으로 묶는다.
5. **월급 명세서.** 통장 실수령액(`tx.amount`)이 **진실의 원천**이다. `gross − 공제 합계 ≠ net`이어도 잔액·거래 금액을 덮어쓰지 않고, 저장 차단은 `net <= 0` 또는 NaN일 때만 한다. 차액이 있으면 차분한 노란 안내 상자(`명세서 실수령(…)과 통장 입금(…)이 ○○원 달라요. … 잔액은 통장 입금액 기준으로 맞췄어요.`)와 `[차액 메모하기]` / `[그대로 저장]` 버튼을 띄운다. 홈·리포트 기본 숫자는 실수령 기준, 세전·공제는 상세 시트·리포트 보조 보기에서만 노출한다. 내부·개발 용어(`payslip`·`JSON`·`gb_v1_`)는 화면에 노출하지 않는다(prompt href 안에만). 민감정보(이름·사번·주민번호·계좌번호) 추출·저장 금지, 사진 원본 미저장.
6. **경조사·부조.** 낸 돈은 `expense`(분류 `경조·선물` `cat_gift`), 받은 돈은 `income`(분류 `기타수입` `cat_other_income`) 거래 1건으로 저장한다. 별도 원장 없이 일반 내역 1건이므로 통장 잔액·리포트·재무제표에 자동으로 1원 일치한다.
7. **샘플(체험) 모드.** 시드는 `gb_v1_meta.sample:true` · `demoMonth:"2026-12"`. 예시를 편집하면 `touchUser()`로 내 기록으로 전환된다. `예시 지우고 내 가계부 시작`은 `gb_v1_*` 키 전체 삭제 후 `gb_v1_meta`(sample:false)만 남긴다 — `pickle_meta_doc`은 `gb_v1_` 밖이라 남는다.
8. **백업/복원.** `{app:"1원 가계부", type:"onewon-ledger-backup", backupVersion:2, schemaVersion:2, exportedAt, keys:{"gb_v1_…": "<JSON 문자열>"}}`. `gb_v1_import_batch` 제외 · `pickle_meta_doc` 제외(`gb_v1_` 밖). v1.0(`backupVersion` 없음 · `schemaVersion:1`) 하위 호환. 레거시 `gb_v1_cat_cat_*` → `gb_v1_cat_*` 정규화는 **내보내기·복원·import 적용(모두 사용자 동작) 시에만** 한다. 제한: 300,000자 · 80자 키 · 200,000자 값, `__proto__`/`constructor`/`prototype` 차단, `gb_v1_` 외 키 차단, 2단계 확인.
9. **기능 플래그.** `gb_v1_ext_flags`의 `longTermAsset` · `expert`는 기본 OFF. 켰을 때만 리포트의 장기 자산 계산기 카드·`재무제표` 탭(4탭)·`재무제표에서 보기` 버튼이 보인다. 끄면 기록은 그대로 남는다.
10. **정적 가드.** 외부 URL/CDN/폰트/이미지 0(SVG xmlns 상수 1건만 허용), `innerHTML`/`outerHTML`/`insertAdjacentHTML`/`document.write` 0, `fetch`/XHR/WebSocket 0, `alert`/`confirm`/`prompt` 직접 호출 0, `preserveAspectRatio="none"` 0, 개인정보(PII) 패턴 0, 금지어 0.
11. **빌드·문서 동기화.** `verify_static.py` 138/138 · `verify_playwright.py` 801/801 · Chromium V8 `new Function` 컴파일 OK · Node `vm.Script` `VM_SYNTAX_OK`. `build/index.html`이 바뀌면 이 문서 frontmatter의 `sha256`·`prompt_count`·`storage_key_count`·`updated_at`과 `manifest.json` 항목(`sha256` = 이 문서의 해시, `app_sha256`, `updated_at`)을 함께 갱신한다.
12. **스니펫 적용 시 변경점.** 표준 스니펫(`snippet.html`)을 앱에 넣으면 ① `pickle_meta_doc` 키 1개(`gb_v1_` 밖, 없거나 ver 불일치 시 1회 seed) ② `? 설명` `prompt:` 1개(5→6건, 36 코드포인트) ③ 하단 정적 `<a href="https://alsrkdlqj.github.io/pickle-app-docs/s/onewon.md">앱 상세 설명서 (.md)</a>` 외부 URL 1개가 추가된다. 앱의 "외부 URL 0건" 정적 검사는 이 문서 URL 1건을 예외로 허용해야 한다. `pickle_meta_doc` seed는 `init()` 무쓰기 원칙의 유일한 명시적 예외다.
13. **미실시(검증 한계).** 실제 피클 앱 웹뷰(실기기)·스토어 `--example-content-file`/`--scheduled-work-file` 실제 주입·스토어 심사·스토어 사본 `pickle_meta_doc` 시드 노출은 미확인이다(헤드리스 Chromium E2E까지 완료).

## Changelog

### v1.2 — 2026-12-26 · 월급 명세서 · 경조사·부조 · 추가 기능 메뉴 정리

- **월급 명세서**: 기존 급여 거래 1건(`type:"income"`, `amount=실수령액`, `catId:"cat_salary"`)에 선택 필드 `payslip` 내장(**새 저장 키 0개**). `gb_v1_import_batch.payslip` 병치 + `card`·`pending` 중복 방지 병합 가드 + `targetTxId`/같은 달 급여 자동 매칭. 상세 시트(요약 카드 · `일치`/`차액 ○○원 안내` 배지 · 기본 접힘 2줄 요약 · 올해 누계 · 액션 3종), 급여 카드 버튼 `명세서 보기` / `+ 명세서 사진 올리기`, 진입점은 홈·검색 급여 카드 + 리포트 `월급 명세서` + 추가 기능 → `월급 명세서`. 재무제표 ON 시 1전표 다중 라인 분개(차대 0원 유지). 지원 포맷 사진·캡처·엑셀(.xlsx/.csv)·PDF. 체험 모드 예시 1건(세전 3,600,000 − 공제 400,000 = 3,200,000, `예시` 배지), 실제 모드는 빈 안내 카드 + 1탭 예시 보기(세전 3,500,000 − 공제 480,000 = 3,020,000). `prompt:` 1건 추가(총 5건).
- **경조사·부조 장부**: 기존 거래 1건에 선택 필드 `gyeongjosa`(`kind`·`side`·`person`·`relation`·`attended`·`memo`) 내장(**새 저장 키 0개**). 요약 3칸 · 연도 필터 · 검색 · 필터 칩 6종 · `내역 목록`/`사람별 보기` · `+ 경조사 기록` 원탭 입력. 체험 모드 예시 2건(김민수·결혼·낸 돈 50,000원 / 박영희·돌·낸 돈 50,000원).
- **추가 기능 메뉴**: 홈 우측 `더보기` 버튼과 메뉴 시트 제목을 `추가 기능`으로 변경, 기존 내부 `추가 기능` 시트는 `기능 켜기`로 정리. 모든 아코디언 그룹(`월급 명세서`·`경조사·부조`·`분류·규칙`·`백업·복원`·`기능 켜기`·`설정`)에 접힘 `▸ 펼치기` / 펼침 `▾ 접기` 상태 표시.
- **수치**: `build/index.html` 10,097줄 · 554,763자 · 592,855 bytes · sha256 `456fc16731b8edc5fb8708200c2c0e0cb2ed3f8e5e93fcea2e8a66ea4eceb975`. `example-content.json` 29키 · 64,098자(v1.1 29키 · 62,809자에서 거래 227건 유지, `payslip` 1건·`gyeongjosa` 2건 추가). `prompt:` 3→5건, 최대 85→89 코드포인트.
- **검증**: 정적 `138/138` ALL PASS · Playwright E2E `801/801` ALL PASS(기존 689 + 신규 112) · 스크린샷 6장 · 2026-12-26 **최종 검수 GO** → 2026-12-26 10:29 스토어 심사 통과(정식 출시, 스토어 심사 결과 기준).

### v1.1 — 2026-12-25 · 본판(R1~R4) + 장기 성장(R5) + R6 + R7 · R7.1 · R8

- **본판**: `분석해 줘`(로컬 0토큰 핵심 3줄+5카드), 리포트·그래프 강화, `한 달 예산`·고정지출·꿈 통장·분류 규칙, 통합 검색, 통장·카드 추가, `잔액 맞추기` 2택(`처음 잔액만 고치기` / `기타 수입·지출로 맞추기`), `gb_v1_ext_flags` 기본 OFF(장기 자산 계산기), `gb_v1_import_batch` 단일 키 1회 write 처리기, 백업/복원 `backupVersion: 2`, `gb_v1_cat_cat_*` 정규화.
- **R5 장기 성장**: `gb_v1_annual` 단일 키(2017~2026 10년 가상 예시), `gb_v1_acct_*` `bucket: liquid|holding`, 리포트 2탭(`월별·이번 달` | `장기 성장`), 장기 성장 5대 그래프 + 목표 달성 예측.
- **R6 마감**: 월별 `6개월|12개월`·`남은 돈|저축률 %` 토글, 고정지출 일괄 반영, 접기/펼치기 UX, 단위 통일, `더보기` 앱 소개 1줄(`쓰기는 쉽지만, 속은 정통 복식부기 원리라 카드까지 1원도 안 틀려요.`), `scheduled-work.json` 2번 491자.
- **R7 피날레 13종**: `재무제표`(당시 `전문가 분석`) 토글, 현금 vs 신용카드 지출 비중, 카드 명세서 `prompt:` 1건 추가(84 코드포인트), 통장 입출금 내역서, 재무진단, 온보딩 투트랙(`가볍게 시작`/`제대로 시작`), 가상 계산기 3탭(적금·예금·대출), 홈 3숫자 드릴다운, 대출 상환 원금·이자 분리, 대출 잔액 추이, 장기 성장 카드 5 확장, 지출 항목 통계 드릴다운.
- **R7.1**: `전문가 분석` → `재무제표` 4탭(재무상태표·손익계산서·자본변동표·시산표) 공식 명칭 개편, `전체 연도 보기` 토글, 4탭 상태는 메모리 변수만(새 저장 키 0개).
- **R8 6종**: `나의 목표` 복수 목표 카드(프리셋 4+직접 추가), 재무제표 3탭 미니 그래프, 통장 입출금 내역서 v2, 장부 관리 탭 UX, 항목별 통계(`YYYY년 월별 흐름`), 가상 예시 선탑재 + 원탭 초기화.
- **v1.1 검증**: 정적 `147/147` · Playwright `678/678` ALL PASS. (v1.2 빌드의 `verify_static.py` 138항목 ≠ v1.1 147항목 — v1.2 검증 스크립트 기준.)

### 이 문서

- 2026-12-27 — 최초 작성 (`pickle-app-doc/1`, R1 확정 2중 결합 표준 + `pickle_meta_doc`, 요거).
