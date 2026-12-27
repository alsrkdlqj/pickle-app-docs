---
schema: pickle-app-doc/1
slug: onewon
title: 1원 가계부
subtitle: 카드까지 1원도 안 틀리는 가계부
version: "1.3"
updated_at: 2026-12-27
author: 요거 (연구소장)
store_status: published
store_status_note: "v1.3 2026-12-27 16:35:59 스토어 정식 출시(published, 새 클린 앱 718d8ac4-e2ed-4acd-86cc-fecbc1526741 · 기존 v1.2 앱 스토어 내림)"
store_app_id: 718d8ac4-e2ed-4acd-86cc-fecbc1526741
docs_url: https://alsrkdlqj.github.io/pickle-app-docs/s/onewon.md
prompt_count: 6
storage_key_count: 29
sha256: "f506f1a016e2175a3b91fd015d00f1af71d50d2c595d83ba13a93c918965b641"
sha256_note: "출시 클린 빌드(2026-12-27 16:35:59) — 원본 검증본 e27cdd332fc33a51bb42465fbb047735871f24936e648fad2329a6ec4d7ef427에서 2행 주석 1줄만 추가된 클린 빌드, from_received_file 없음"
app_file: work/onewon-ledger-v1.3/build/index.html
# 아래 app_lines·app_chars·app_bytes는 원본 검증본(e27cdd33…) 기준 실측값. 출시 클린 빌드(f506f1a0…)는 2행 주석 1줄 추가 차이뿐이며 클린 빌드 실측 파일은 직접 받지 않아 줄·자·바이트를 재실측하지 않았다.
app_lines: 10993
app_chars: 606916
app_bytes: 647916
build_date: 2026-12-27
---

## AI Quick Reference (비서 전용 빠른 참조)

> 앱 페이지를 읽을 수 없는 비서(Pickle)가 스토어 사본의 `localStorage` 상태와 이 문서만으로 앱을 즉시 설명·검증하기 위한 사실 요약이다. 홍보 문구·추측 없이 이 문서의 실측값만 옮겼다.

### 1. 앱 한 줄 정체

- **1원 가계부 v1.3** (`slug: onewon`) — 통장·카드·대출·자산을 1원까지 맞춰 기록하는 가계부 스토어 미니앱. v1.3은 화면을 4탭(`기록·내역` / `분석·리포트` / `자산·카드` / `예산·고정`)으로 나눈 개편으로, 상단 고정 헤더(월 이동 · `? 설명` · `추가 기능`)와 컴팩트 요약 카드 1장을 4탭 공통으로 둔다. 데이터는 100% 기기 안 `localStorage`(`gb_v1_*` 29키 + 설명서 키 `pickle_meta_doc` = 총 30키, v1.3 새 저장 키 0개)에만 있고 서버·계정·네트워크 요청이 없다. 피클의 쓰기 경로는 `gb_v1_import_batch` 1키 1회 write뿐이고, 실제 반영은 사용자 배너 1탭이다. 스토어 상태: v1.3이 정식 출시본(`published`, 2026-12-27 16:35:59 스토어 심사 통과, 새 클린 앱 `718d8ac4-e2ed-4acd-86cc-fecbc1526741`). v1.2(2026-12-26 10:29 스토어 심사 통과)는 v1.3 무주석 원본의 `from_received_file: true` 플래그로 `store-draft` 갱신이 막혀 기존 앱을 스토어에서 내렸다. 출시 클린 빌드 `sha256`은 `f506f1a016e2175a3b91fd015d00f1af71d50d2c595d83ba13a93c918965b641`(원본 검증본 `e27cdd332fc33a51bb42465fbb047735871f24936e648fad2329a6ec4d7ef427`에서 2행 주석 1줄만 추가 · `from_received_file` 없음).

### 2. `? 설명` 응답 가이드

사용자가 `? 설명`(`prompt:이 앱 설명서(pickle_meta_doc) 읽고 쉽게 설명해 줘` — 상단 고정 헤더)을 누르면 비서는 `pickle_meta_doc.specUrl`이 가리키는 이 문서를 읽고, 아래 6줄을 일반 사용자 말로 풀어 설명한다.

- 이 앱은 통장·카드·대출·자산을 1원까지 맞춰 기록하는 가계부예요.
- 화면은 `기록·내역`·`분석·리포트`·`자산·카드`·`예산·고정` 4개 탭이고, 맨 위에서 달을 옮기며 이번 달 수입·지출·남은 돈을 한 장으로 볼 수 있어요.
- `기록·내역` 탭에서 지출 달력과 빠른 입력으로 내역을 넣고, `분석·리포트` 탭에서 주차별 지출·월별·장기 성장·재무제표(켜면)를 봐요.
- `자산·카드` 탭에서 가진 돈·갚을 돈·진짜 내 돈과 카드 결제예정액을, `예산·고정` 탭에서 한 달 예산·고정지출·목표를 봐요.
- 기록은 이 기기 안에만 저장되고 서버·계정·은행 자동 연동이 없어요. 예시 데이터로 먼저 체험할 수 있어요.
- 피클에게 말로 시켜도 돼요(급여명세서·카드 명세서 읽기, 분류 추가 등). 피클이 정리해 둔 내용은 확인 배너를 한 번 누르면 반영되고, 화면 맨 아래 `앱 상세 설명서 (.md)` 링크에서 전체 설명을 볼 수 있어요.

### 3. 조회·주의할 상태 키 / 읽기·쓰기 금지선

| 구분 | 키 | 확인할 내용 |
|---|---|---|
| 먼저 읽기 | `pickle_meta_doc` | `{"slug":"onewon","ver":"1.3","specUrl":"https://alsrkdlqj.github.io/pickle-app-docs/s/onewon.md"}` — 앱 인라인 스크립트 1회 seed + 스토어 시드(`example-content.json`) 최상위 키(이중 시드) |
| 상태 확인 | `gb_v1_meta` | `{schema:"gb-v1", app:"1원 가계부", version, sample, demoMonth?, doneBatches[]?, updatedAt}` — `sample:true`면 체험 모드. 스토어 시드는 `version:"1.2.0"` 유지(v1.2 시드 무손실 보존), 새 빈 가계부는 `"1.3.0"` — 앱 버전 판별은 `pickle_meta_doc.ver` `"1.3"`으로 한다 |
| 피클이 읽는 앱 데이터 | `gb_v1_acct_*` · `gb_v1_card_*` · `gb_v1_tx_YYYY-MM` · `gb_v1_bgt_YYYY-MM` · `gb_v1_fixed` · `gb_v1_goals` · `gb_v1_rules` · `gb_v1_ext_flags` · `gb_v1_annual` · `gb_v1_pending_*` · `gb_v1_cat_*` | 스키마는 아래 `Storage Keys & Schema` 표 그대로 |
| 피클이 쓸 수 있는 유일한 키 | `gb_v1_import_batch` | `{v:1, batchId, tx?, pending?, cat?, fixed?, budget?, acct?, card?, goal?, rule?, payslip?, annual?}` 1키 **1회** write. 앱이 사용자 배너 1탭 뒤 반영하고 이 키를 삭제 |
| 금지선 — 피클이 직접 쓰지 않음 | 모든 `gb_v1_*` 데이터 키(`gb_v1_meta`·`gb_v1_acct_*`·`gb_v1_card_*`·`gb_v1_tx_YYYY-MM`·`gb_v1_bgt_YYYY-MM`·`gb_v1_fixed`·`gb_v1_goals`·`gb_v1_rules`·`gb_v1_ext_flags`·`gb_v1_annual`·`gb_v1_pending_*`·`gb_v1_cat_*`) | 값을 바꾸는 유일한 경로는 `gb_v1_import_batch` payload다. `gb_v1_meta.doneBatches`·`version`·`sample`도 피클이 고치지 않는다 |
| 금지선 — 덮어쓰기·추가 금지 | `pickle_meta_doc`, `gb_v1_` 밖의 새 키 | `pickle_meta_doc`은 앱이 키가 없거나 `ver`가 다를 때만 1회 seed한다(인라인 스크립트). 피클은 새 저장 키를 만들지 않는다 |

- 피클 write 규칙: `gb_v1_import_batch` **단일 키 1회 write** → 사용자 배너 1탭 → `batchId` 중복은 `gb_v1_meta.doneBatches`로 차단 → 검증 통과분만 각 키로 분산 저장 → 처리 후 `gb_v1_import_batch` 삭제.
- 읽기만 하는 질문(`가진 돈 얼마야?`·`갚을 돈 얼마야?`)은 `gb_v1_acct_*`·`gb_v1_card_*`·`gb_v1_tx_YYYY-MM`만 읽고 한 줄로 답한다. 쓰기 없음.
- 민감정보(급여명세서의 이름·사번·주민번호·계좌번호)는 추출·저장·전달하지 않고, 사진 원본도 저장하지 않는다.
- `prompt:` 6건 모두 외부 URL 0건. 설명서 URL(`https://alsrkdlqj.github.io/pickle-app-docs/s/onewon.md`)은 `pickle_meta_doc.specUrl`·`pickle-meta` JSON `docs_url`·하단 정적 `<a href>`에만 있다.

### 4. 자주 틀리는 엣지케이스·오해 포인트

- **v1.3은 화면(4탭) 개편이고 새 저장 키가 아니다.** 앱 데이터 키 계열·스키마는 v1.2와 같다(`gb_v1_*` 29키, 새 저장 키 0개). 탭 선택(`currentView`)·월 이동(`monthCursor`)·지출 달력 펼침(`calOpen`)·주차 선택(`wkSel`)은 메모리 변수에만 두므로 다시 열면 첫 화면(`기록·내역` 탭, 현재 달/체험 월)으로 돌아온다 — `localStorage`에 탭 상태 키는 없다.
- **`pickle_meta_doc`은 이중 시드다.** 앱 인라인 스크립트가 키가 없거나 `ver !== "1.3"`일 때 1회 write하고, 스토어 시드(`example-content.json`)에도 최상위 키로 들어 있다(`{"slug":"onewon","ver":"1.3","specUrl":"https://alsrkdlqj.github.io/pickle-app-docs/s/onewon.md"}`). 두 값은 같다.
- **`gb_v1_meta.version`은 스토어 시드에서 `"1.2.0"` 그대로다.** v1.2 시드 무손실 보존 탓이며 v1.3 시드의 `gb_v1_meta`는 `"1.2.0"`이다(`defaultMeta()`·`clearAllData()`로 새로 시작하는 빈 가계부만 `"1.3.0"`). v1.3 여부는 `pickle_meta_doc.ver: "1.3"`으로 판단한다.
- **`storage_key_count` 29는 `example-content.json` 최상위 30키 중 `pickle_meta_doc` 1키를 뺀 앱 데이터 키 수다.** 스토어 시드 최상위 키 = 30 (`gb_v1_*` 29 + `pickle_meta_doc` 1). 일시 키 `gb_v1_import_batch`는 시드에 없다.
- **v1.2 신규 기능은 새 저장 키가 아니다.** 월급 명세서는 `gb_v1_tx_YYYY-MM` 거래 1건의 `payslip`, 경조사·부조는 같은 거래의 `gyeongjosa` 선택 필드다. `payslip_*`·`gyeongjosa_*` 같은 별도 키는 존재하지 않는다(새 저장 키 0개).
- **피클 write는 즉시 반영이 아니다.** `gb_v1_import_batch`를 쓴 시점에는 아직 저장 전이다. 사용자가 확인 배너를 1탭해야 반영되고, 그 전에는 "반영됐다"고 말하지 않는다.
- **`gb_v1_meta.sample: true`는 체험(예시) 모드다.** 시드 227건(2026-01~2026-12)과 가진 돈 44,665,000원 같은 숫자는 가상 예시다. 사용자의 실제 기록으로 단정하지 않는다.
- **`gb_v1_cat_cat_pet`은 레거시 이중 접두사 키다.** 읽기 호환용이며, 새 분류 쓰기는 `gb_v1_cat_<id>`(id는 `cat_`로 시작)다.
- **급여는 통장 입금 실수령액(`tx.amount`)이 진실의 원천이다.** `payslip.gross − 공제 합계`와 달라도 거래 금액·잔액을 덮어쓰지 않는다(차액 안내만 표시).
- **`gb_v1_ext_flags`의 `longTermAsset`·`expert`는 기본 OFF다.** 키가 없으면 `false`로 읽는다. 시드 값은 `{v:1, longTermAsset:false}`.
- **입력 형식 제약**: 날짜 `YYYY-MM-DD`, 금액 1원 이상 정수, `type`은 `expense|income|transfer`, 신용카드 지출은 `cardId` 필수, 분류 id는 `cat_` 시작. `gb_v1_import_batch`는 처리 후 무조건 삭제된다.
- **`prompt:` 6건 모두 외부 URL 0건이고 최대 82 코드포인트(본문)다.** 정적 4건(`? 설명` 36 + `askList` 3건) + JS 동적 2건. `? 설명`은 상단 고정 헤더에 있고, 설명서 URL은 prompt가 아니라 `pickle_meta_doc.specUrl`·`pickle-meta` JSON `docs_url`·하단 정적 `<a href>`에만 있다.
- **`예산·고정` 탭에는 월 이동이 두 곳이다.** 상단 공통 헤더(`hdrPrev`/`hdrNext`)와 `오늘 나갈 고정지출` 카드 아래(`bgtPrev`/`bgtNext`)에 같은 `< 2026년 12월 >`가 함께 보인다(경미 비블로커). 둘 다 같은 월 커서를 움직여 기능 차이는 없다.
- **외부 URL은 문서 링크 1종뿐이다.** `https://alsrkdlqj.github.io/pickle-app-docs/s/onewon.md`가 `pickle-meta` JSON `docs_url`·`pickle_meta_doc.specUrl`·하단 `<a href>` 3곳에 있고, 그 밖에는 SVG xmlns(`http://www.w3.org/2000/svg`) 1건뿐이다.

## Purpose & Non-Goals

> **1원 가계부** (v1.3, slug `onewon`) — **카드까지 1원도 안 틀리는 가계부**. v1.3은 화면을 4탭(`기록·내역` / `분석·리포트` / `자산·카드` / `예산·고정`)으로 나눠 짧고 빠르게 쓰도록 개편했고, 통장·카드·대출·자산을 1원까지 맞는 원장으로 기록하고, 고정지출·예산·목표·장기 성장·복식부기 재무제표를 한 기기 안에서 돌려 보는 스토어용 클린 미니앱이다. 피클(비서)은 제한된 읽기와 `gb_v1_import_batch` 1회 write로만 돕는다.

### 이 앱이 하는 일

- **상단 고정 헤더 (4탭 공통)**: 월 이동 `‹ 2026년 12월 ›`(`hdrPrev`/`hdrMonthLabel`/`hdrNext`), `? 설명`(`pickleDocAsk` — `prompt:` 1건), `추가 기능`(`btnMore` → `추가 기능` 시트). 월 이동은 4탭과 지출 달력·주차별 추이·리포트에 함께 적용된다.
- **컴팩트 요약 카드 (4탭 공통)**: 이번 달 `수입` · `지출` · `남은 돈` 3칸(각각 누르면 해당 내역 보기), `0원 일치` 배지(수입 − 지출 = 남은 돈 오차 확인 — 0원이면 `0원 일치`, 아니면 차액 표시), `지출 52% · 남은 돈 48%` 비율 바.
- **탭 바**: `기록·내역`(records) / `분석·리포트`(analysis) / `자산·카드`(assets) / `예산·고정`(budget). sticky, **활성 탭만 그림(Lazy Render)**. 탭 선택·월 이동·달력 펼침·주차 선택 상태는 메모리 변수에만 두고 `localStorage`에 저장하지 않는다(새 저장 키 0개).
  - **`기록·내역`**: 샘플 배너(`예시 지우고 내 가계부 시작`), 피클 확인 배너(`gb_v1_import_batch`), 시작 트랙 카드, **지출 달력**(기본 접힘 · `변동`/`전체` · `펼치기 ▾`/`접기 ▴` · 4단계 CSS 히트맵, 요약 예 `2026년 12월 변동지출 742,000원 · 20일 기록`), **빠른 입력**(`지출`/`수입`/`이체` · 금액 `+1천`/`+5천`/`+1만`/`+5만`/`지우기` · 카테고리 칩 · 결제수단·입금 통장·이체 칸 · 내용·날짜·메모 · `기록하기` · `문자·명세서 복붙` · `상세 입력 ›`), 확인할 내역, 최근 내역, 입력 예시 보기, `피클에게 말 걸기`(prompt 3건), 하단 각주.
  - **`분석·리포트`**: `분석해 줘`, 리포트 3탭(`월별·이번 달` / `장기 성장` / `재무제표` — 기본 OFF라 `재무제표` 탭은 숨김), **주차별 지출 추이**(월~일요일 기준 · `변동만`/`전체` · 주차별 스택 막대 · 주차 선택 상세 · 상위 4개 카테고리 칩 필터 · 범례 2×2), 이번 달 한눈에(분류별 지출 도넛 + 진짜 내 돈 추이), `월별·이번 달`(기간 칩 · `6개월|12개월` · `남은 돈|저축률 %` 토글 · 재무진단 · 월별 수입·지출·남은 돈 · 분류별 지출(항목 통계 드릴다운) · 항목별 통계 · 현금 지출 vs 신용카드 지출 · 가진 돈·갚을 돈·진짜 내 돈 · 전월 대비 분류별 증감 · 고정지출 vs 변동지출 비중 · 자주 쓴 내용 Top 5 · 카드별 결제예정액 비교 · 나의 목표 · `월급 명세서` 요약 카드 · 20년 자산 성장 예시), `장기 성장`(5대 그래프 + 기간 칩 `1년 · 3년 · 5년 · 10년 · 전체`), `재무제표`(4탭 `재무상태표`(bs) · `손익계산서`(is) · `자본변동표`(eq) · `시산표`(tb) + `전체 연도 보기` · 차대 오차 0원).
  - **`자산·카드`**: 3숫자 히어로(`가진 돈`(자산) · `갚을 돈`(부채) · `진짜 내 돈`(순자산) + 전월 대비), `카드 결제예정액`(`자세히` → 카드별 결제예정 · 이미 낸 금액 · 이번 달 낼 카드값 + `지난달 카드 명세서` prompt 1건), `통장 잔액`(`통장별 잔액 보기 ›`), `대출 · 갚을 돈`, `잔액 맞추기 · 통장·카드 관리`(`통장 추가` · `카드 추가` · `잔액 맞추기` · `통장·카드 관리`).
  - **`예산·고정`**: `오늘 나갈 고정지출`(건너뛰기/반영), 월 이동(`< 2026년 12월 >` — 상단 공통 헤더와 중복 노출되는 경미 비블로커), `예산 vs 실제`, `분류별 예산`(추가·수정), `총 예산`, `3개월 평균으로 초안 만들기`, `고정지출`(추가), `나의 목표`(프리셋 `결혼자금` · `여행자금` · `집 마련` · `노후 자산형성` · `직접 추가`).
- **`추가 기능` 시트** (우상단 `추가 기능`): 1줄 소개(`쓰기는 쉽지만, 속은 정통 복식부기 원리라 카드까지 1원도 안 틀려요.`), 상단 메뉴 5종(`한 달 예산` · `고정지출` · `확인할 내역` · `통장·카드 관리` · `통합 검색`), 아코디언 6그룹(`월급 명세서` · `경조사·부조` · `분류·규칙` · `백업·복원` · `기능 켜기` · `설정`, 접힘 `▸ 펼치기` / 펼침 `▾ 접기`), `예시 지우고 내 가계부 시작`(실데이터면 `기록 지우고 새로 시작`), 하단 `앱 상세 설명서 (.md)` 링크.
  - `월급 명세서`: `월급 명세서 보기` · `명세서 사진으로 채우기`(prompt 1건).
  - `경조사·부조`: `경조사·부조 장부`.
  - `분류·규칙`: `수입·지출 분류` · `자동 분류 규칙`.
  - `백업·복원`: `JSON 백업 / 복원`.
  - `기능 켜기`: `기능 켜고 끄기` — `장기 자산 계산기`(기본 OFF) · `재무제표`(기본 OFF) · 가상 계산기 3탭(적금·예금·대출) 진입.
  - `설정`: `시작 방식 다시 고르기`.
- **v1.2 기능 전부 유지**: 월급 명세서(`tx.payslip`) — 급여 거래 1건(`type:"income"`, `amount=실수령액`, `catId:"cat_salary"`)에 선택 필드 `payslip` 내장, 상세 시트(요약 카드 · `일치`/`차액 ○○원 안내` 배지 · 기본 접힘 2줄 요약 · 올해 누계 · 액션 3종 `명세서 사진으로 다시 채우기`·`항목 직접 수정`·`명세서만 지우기 (급여 1건은 유지)`), 지원 형식 사진·캡처·엑셀(.xlsx/.csv)·PDF. 경조사·부조(`tx.gyeongjosa`) — 요약 3칸 · 연도 필터 · 검색 · 필터 칩 · `내역 목록`/`사람별 보기` · `+ 경조사 기록`. 가상 계산기 3탭, 장기 자산 계산기, 통장 입출금 내역서, 재무진단, 20년 자산 성장 예시, 백업/복원(`backupVersion: 2`, `schemaVersion: 2`, 2단계 확인, v1.0 백업 하위 호환).
- **분석**: `분석해 줘` — 핵심 3줄 요약 + 최대 5카드(예산 페이스·전월 대비 증감 Top 3 등, 데이터 없으면 자동 숨김, 100% 로컬 0토큰).
- **통합 검색**: 내용·분류·통장·카드·금액 조건, 50건까지 표시, `조건 지우기`.

### 실측 규모 (2026-12-27 v1.3 빌드 기준)

| 항목 | 값 |
|---|---:|
| 버전 | `1.3` (문서·`pickle_meta_doc.ver` = `1.3` · 스토어 시드 `gb_v1_meta.version` = `1.2.0` 유지) |
| 스토어 앱 ID | `718d8ac4-e2ed-4acd-86cc-fecbc1526741` (v1.3 클린 앱 · 기존 v1.2 앱 `4138a456-…`는 스토어 내림) |
| 스토어 출시 | `published` · 2026-12-27 16:35:59 스토어 정식 출시 (v1.2 최초 출시 2026-12-26 10:29는 이력으로 유지) |
| `build/index.html` (원본 검증본 `e27cdd33…`) | 10,993줄 · 606,916자 · 647,916 bytes — 원본 검증본 기준 실측값. 출시 클린 빌드(`f506f1a0…`)는 2행 주석 1줄 추가 차이뿐이고 클린 빌드 실측 파일은 미수령 |
| `sha256` (출시 클린 빌드) | `f506f1a016e2175a3b91fd015d00f1af71d50d2c595d83ba13a93c918965b641` — 원본 검증본 `e27cdd332fc33a51bb42465fbb047735871f24936e648fad2329a6ec4d7ef427`에서 2행 주석 1줄만 추가(`from_received_file` 없음) |
| 인라인 `<script>` | 3개 — 본체 477,398자 + `pickle-meta` JSON 591자 + `pickle_meta_doc` seed 455자 (외부 `<script src>` 0) |
| `prompt:` | 6건 (정적 4 — `? 설명` 1 + `askList` 3, JS 동적 2) · 본문 최대 82 · `prompt:` 포함 최대 89 코드포인트 |
| 저장 키 | `gb_v1_*` 29개 + 표준 키 `pickle_meta_doc` 1개 = `example-content.json` 최상위 30키 · v1.3 새 저장 키 0개 |
| `example-content.json` | 30키 · 64,231자 · 66,801 bytes · 31줄 · sha256 `8d21e86849ecb1150b89dc9395dea3389fd5e992d33e6aa6151a0b8735ae0d56` · 거래 227건(2026-01~2026-12) |
| `scheduled-work.json` | v1.2 실측 3건 (request 484 / 491 / 496자 ≤500) — v1.3 제공 자료에는 미동봉, 변경 보고 없음 |
| 정적 검증 | **157/157 ALL PASS** (제작 측 보고 기준) |
| Playwright E2E | **918/918 ALL PASS** (제작 측 보고 · 390×844 / 360×740 · 라이트·다크) |
| 최종 보안·회귀 검증 | **PASS** (2026-12-27 · `prompt:` 6건 외부 URL 0건·최대 82자, 위험 패턴 0, PII/토큰 0, 스크린샷 6장 검수) |
| 스크린샷 | 6장 (`v13-tab-records` · `v13-tab-records-cal-open` · `v13-tab-analysis` · `v13-tab-assets` · `v13-tab-budget` · `v13-more-sheet`) |

### 비목표 (Non-Goals)

- **연말정산 모의계산 내장 — 제외.** 2026-12-26 타당성 PoC(`work/yearend-tax-poc/poc-report.md`)에서 2026년 귀속 가상 3종 오차 **+4.7% / −104.0% / −80.9%**(②는 환급 186만 원을 "7.4만 원 추가납부"로 반대로 표시)가 나와 내장 모의계산은 NO-GO, 팀장님 최종 결정으로 **제외(안 C)**. 스토어용 `1원 가계부`에는 연말정산 계산·참고 합계 기능이 **0건**이다(개인용 참고 금액 복사는 별도 개인용 쪽 진행).
- **`부업·모임 장부`, `상세 내역·거래 연결 보기` — v1.2 미구현, v1.3도 미구현.** v1.1 스펙에서 `부업·모임 장부`는 배지 제외, `상세 내역·거래 연결 보기`는 "v1.2 이관"으로 적혀 있었으나 v1.2·v1.3 코드에 `거래 연결` 0건이다.
- **서버·계정·은행 자동 연동·기기 간 동기화 없음.** v1.3도 `fetch`/XHR/WebSocket 0, 외부 CDN·폰트·이미지 0. 외부 URL은 설명서 링크 `https://alsrkdlqj.github.io/pickle-app-docs/s/onewon.md` 하나뿐(`pickle-meta` JSON `docs_url`·`pickle_meta_doc.specUrl`·하단 `<a href>` 3곳)이며 그 밖에는 SVG xmlns 상수 1건뿐이다. 100% 한 기기 로컬.
- **피클의 직접 쓰기 금지.** 피클은 `gb_v1_import_batch` 단일 키 1회 write만 하고, 실제 반영은 사용자 배너 1탭으로 한다.
- **민감정보 수집 없음.** 급여명세서에서 이름·사번·주민번호·계좌번호를 추출·저장하지 않고 사진 원본도 저장하지 않는다. 예시 데이터는 100% 가상 수치.
- **금융 조언 아님.** 가상 계산기 3탭은 `참고용 단순 계산`, 장기 자산 시뮬레이션은 `가정치 기반 참고용 시뮬레이션 · 실제 수익을 보장하지 않아요.` 문구를 동반한다.
- **미지원으로 둔 것.** 마이너스 통장 미지원(`기록·내역` 탭 하단 각주: `잔액 맞추기는 0원 이상 잔액만 다뤄요. 마이너스 통장은 지원하지 않아요.`), 부분취소·이자 할부 추후 지원 예정(현재는 금액 직접 수정·잔액 맞추기 안내).
- **스토어 상태.** v1.3이 2026-12-27 16:35:59 스토어 심사 통과(정식 출시)된 현재 출시본(`published`, 새 클린 앱 `718d8ac4-e2ed-4acd-86cc-fecbc1526741`)이다. v1.2(2026-12-26 10:29 스토어 심사 통과)는 v1.3 무주석 원본의 `from_received_file: true` 플래그로 `store-draft` 갱신이 막혀 기존 앱을 스토어에서 내렸고, v1.2의 2026-12-26 10:29 출시 이력은 그대로 남는다. `manifest.json`의 `status: published`·`app_sha256: f506f1a0…b641`은 v1.3 클린 앱 기준이다.

## Storage Keys & Schema

### 공통 규칙

- 모든 앱 데이터 키는 `localStorage`에 **`gb_v1_`** 접두사 + JSON 문자열로 저장한다(`var K = "gb_v1_";`). 앱은 시작 시 `localStorage` 전체를 훑어 접미사(`acct_`·`card_`·`cat_`·`pending_`·`tx_`·`bgt_`·`fixed`·`rules`·`goals`·`ext_flags`·`import_batch`·`annual`)로 분류해 읽는다.
- `storage_key_count`는 **스토어 시드(`example-content.json`) 최상위 키 30개 중 표준 키 `pickle_meta_doc` 1개를 뺀 앱 데이터 키 수 = 29**다. v1.3 `example-content.json`은 `gb_v1_*` 29키 + `pickle_meta_doc` 1키 = 최상위 **30키**다.
- v1.3은 **새 저장 키 0개**다. 4탭·월 이동·지출 달력·주차별 추이·빠른 입력 상태는 모두 메모리 변수에만 둔다. v1.2의 월급 명세서(`tx.payslip`)·경조사·부조(`tx.gyeongjosa`) 내장 필드도 그대로다.

### 표준 키 (고정 · 모든 앱 공통)

| 키 | 형식 | 스키마 | 쓰기 규칙 |
|---|---|---|---|
| `pickle_meta_doc` | localStorage / JSON 문자열 | `{"slug":"onewon","ver":"1.3","specUrl":"https://alsrkdlqj.github.io/pickle-app-docs/s/onewon.md"}` | **키가 없거나 `ver`가 다를 때만 1회 seed/갱신.** 매 로드 덮어쓰기 금지. `try/catch` 필수. v1.3 앱 인라인 스크립트(`ver:"1.3"`)에 포함되며, 스토어 시드(`example-content.json`)에도 같은 값이 최상위 키로 들어 있다(이중 시드). `init()` 무쓰기 원칙의 **유일한 명시적 예외** |

- `pickle_meta_doc`은 `gb_v1_` 접두사 밖이다 → `loadState()`가 읽지 않고, `clearAllData()`(예시/기록 지우기)는 `gb_v1_`로 시작하는 키만 지우므로 남고, `collectBackupKeys()`(백업)는 `gb_v1_` 계열만 담으므로 빠진다.
- **이중 시드**: 앱 인라인 스크립트 + `example-content.json` 최상위 키. 스토어 사본의 초기 `localStorage`에 이 키가 함께 시드돼 구매자 비서가 `state get`으로 바로 읽는다.
- 스토어 사본(`store_copy`)은 다른 사용자의 피클이 HTML을 `mini-app pull`로 읽지 못하므로, 구매자 비서는 이 키의 `specUrl`로 이 설명서를 찾는다. 하단 정적 `<a href>`는 사람 열람용이다.

### 앱 데이터 키 (1원 가계부)

| 키 패턴 | 시드 예시 키 수 | 스키마 (JSON) | 비고 |
|---|---:|---|---|
| `gb_v1_meta` | 1 | `{schema:"gb-v1", app:"1원 가계부", version, sample, demoMonth?, createdAt?, doneBatches?[], updatedAt}` | `doneBatches` 최근 30개 `batchId`. 스토어 시드 예시는 `version:"1.2.0"` 유지(v1.2 시드 무손실 보존), 새 빈 가계부(`defaultMeta()`)는 `"1.3.0"` |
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

### 시드(`example-content.json`) 실측 키 목록 — `gb_v1_*` 29개 (+ `pickle_meta_doc` = 최상위 30개)

`gb_v1_meta` · `gb_v1_acct_a_cash` · `gb_v1_acct_a_bank` · `gb_v1_acct_a_save` · `gb_v1_acct_a_invest` · `gb_v1_acct_a_loan` · `gb_v1_card_c_credit` · `gb_v1_card_c_check` · `gb_v1_cat_cat_pet` · `gb_v1_tx_2026-01` · `gb_v1_tx_2026-02` · `gb_v1_tx_2026-03` · `gb_v1_tx_2026-04` · `gb_v1_tx_2026-05` · `gb_v1_tx_2026-06` · `gb_v1_tx_2026-07` · `gb_v1_tx_2026-08` · `gb_v1_tx_2026-09` · `gb_v1_tx_2026-10` · `gb_v1_tx_2026-11` · `gb_v1_tx_2026-12` · `gb_v1_pending_p_pickle_001` · `gb_v1_pending_p_dup_001` · `gb_v1_bgt_2026-12` · `gb_v1_fixed` · `gb_v1_goals` · `gb_v1_rules` · `gb_v1_ext_flags` · `gb_v1_annual` · `pickle_meta_doc`(`{"slug":"onewon","ver":"1.3","specUrl":"https://alsrkdlqj.github.io/pickle-app-docs/s/onewon.md"}`)

- `example-content.json` 실측: 최상위 30키 · 64,231자 · 66,801 bytes · 31줄 · sha256 `8d21e86849ecb1150b89dc9395dea3389fd5e992d33e6aa6151a0b8735ae0d56`.
- 월별 거래 건수: 01=15, 02=16, 03=17, 04=16, 05=17, 06=17, 07=16, 08=17, 09=18, 10=17, 11=31, 12=30 → 합 227건.
- `gb_v1_cat_cat_pet`은 **레거시 이중 접두사 키**(값 `{id:"cat_pet", name:"반려동물", type:"expense", color:"#0891B2", builtin:false}`)다. 새 쓰기는 `gb_v1_cat_<id>`이고 앱은 이 키를 읽기 호환만 한다(백업 내보내기·복원·import 적용 시 `gb_v1_cat_<id>`로 정규화).
- 시드의 대표 값: 가진 돈 **44,665,000원** · 갚을 돈 **17,077,400원**(전세 대출 16,400,000 + 카드 결제예정 677,400) · 진짜 내 돈 **27,587,600원** · 2026-12 지출 **1,687,000원** · 수입 **3,215,000원** · 2026-12 예산 총 **2,060,000원**(11개 분류).
- 시드의 `gb_v1_meta`: `{"schema":"gb-v1","app":"1원 가계부","version":"1.2.0","sample":true,"demoMonth":"2026-12","updatedAt":"2026-12-01T09:00:00"}`(v1.2 시드 무손실 보존 — `version`은 `"1.2.0"` 유지).
- 시드의 `pickle_meta_doc`: `{"slug":"onewon","ver":"1.3","specUrl":"https://alsrkdlqj.github.io/pickle-app-docs/s/onewon.md"}`(앱 인라인 seed와 같은 값).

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

모든 `prompt:` href는 정적 `<a href="prompt:...">` 또는 JS가 같은 형태로 만드는 `<a>`뿐이다(숨긴 링크 `.click()` 0건). v1.3 앱 본체 `prompt:`는 **총 6건**(정적 4 + JS 동적 2)으로, 표준 스니펫의 `? 설명` 1건이 앱 본체 상단 고정 헤더에 인라인으로 들어 있다. 전 6건 모두 120 코드포인트 이하, `<`·`>`·`"`·`&` 0건, 외부 URL 0건, 줄바꿈 0건이다. `? 설명`을 뺀 5건은 `이 미니앱(앱 검색 생략)` 접두사로 시작한다.

### 요약

| # | 라벨(화면 문구) | 생성 | 본문 코드포인트 | `prompt:` 포함 | 위치 |
|---:|---|---|---:|---:|---|
| 1 | `? 설명` | 정적 (인라인 스니펫) | 36 | 43 | 상단 고정 헤더(4탭 공통) |
| 2 | `급여명세서(사진·엑셀·PDF) 읽어서 월급 명세서로 담아 줘` | 동적 (`payslipShotPrompt`) | 82 | 89 | `추가 기능 → 월급 명세서 → 명세서 사진으로 채우기` · 급여 카드 |
| 3 | `지난달 카드 명세서 읽어서 반영해 줘` | 동적 (`cardShotPrompt`) | 77 | 84 | `자산·카드 → 카드 결제예정액 → 자세히` 시트 |
| 4 | `분류 추가해 줘` | 정적 | 78 | 85 | `기록·내역` 탭 `피클에게 말 걸기` |
| 5 | `가진 돈 얼마야?` | 정적 | 69 | 76 | `기록·내역` 탭 `피클에게 말 걸기` |
| 6 | `갚을 돈 얼마야?` | 정적 | 81 | 88 | `기록·내역` 탭 `피클에게 말 걸기` |

- 실측 요약: 정적 4건 full `[43, 85, 76, 88]` / body `[36, 78, 69, 81]`, JS 동적 2건 full `[89, 84]` / body `[82, 77]`. **총계 6건**, 최대 `prompt:` 포함 89 코드포인트(본문 82).

### 1. `? 설명` — 정적 (인라인 스니펫 · 상단 고정 헤더)

- 위치: 상단 고정 헤더(`<a class="pickle-doc-ask" id="pickleDocAsk">? 설명</a>`), 4탭 공통.
- 원문: `prompt:이 앱 설명서(pickle_meta_doc) 읽고 쉽게 설명해 줘` (본문 36 · `prompt:` 포함 43)
- 읽기: `localStorage`의 `pickle_meta_doc` → `specUrl`이 가리키는 이 문서. 쓰기: 없음. 하이퍼링크 없음(외부 URL 0).
- 기대 동작: 이 문서를 읽고 위 `AI Quick Reference §2`의 6줄을 일반 사용자 말로 설명한다(개발 용어 0%). `pickle_meta_doc`이 없으면 같은 스니펫의 `<script type="application/json" id="pickle-meta">` 3줄 요약을 대신 읽는다.

### 2. `급여명세서(사진·엑셀·PDF) 읽어서 월급 명세서로 담아 줘` — 동적 `payslipShotPrompt`

- 위치: `월급 명세서` 가져오기 시트(`openPayslipImportSheet`) — 급여 카드 `+ 명세서 사진 올리기` / 명세서 `명세서 사진으로 다시 채우기` / `추가 기능 → 월급 명세서 → 명세서 사진으로 채우기` / 빠른 입력 `수입`의 `급여 명세서로 자동 분리 →`에서 진입.
- 원문: `prompt:이 미니앱(앱 검색 생략) 급여명세서(사진·엑셀·PDF)를 읽어 gb_v1_import_batch.payslip에 지급·공제 담아 줘. 설명 없이.` (본문 82 · `prompt:` 포함 89)
- 읽기: 사용자가 피클 채팅에 올린 급여명세서 사진·캡처·엑셀(.xlsx/.csv)·PDF. 쓰기: **`gb_v1_import_batch` 키 1개**의 `payslip`(date·period·gross·net·earnings[]·deductions[]·memo·targetTxId?).
- 기대 동작: 지급 항목(`earnings`, group `base`/`allowance`)과 공제 항목(`deductions`, group `insurance`/`tax`/`other`)을 나눠 담고 설명 없이 저장한다. **이름·사번·주민번호·계좌번호는 추출·저장하지 않는다.**
- 화면 안내: 버튼을 누르면 토스트 + 화면 상단 고정 배너 `피클 채팅창으로 가서 급여명세서(사진·엑셀·PDF)를 올려 주세요`. 안내 문구에 채팅 예시 `가계부에 급여 입력해 줘` 1줄.
- 비고: R1 스펙 초안의 문구는 68자(`급여명세서 사진을 읽어 …`)였고, 지원 포맷 확장(사진·엑셀·PDF)으로 최종 82자가 됐다.

### 3. `지난달 카드 명세서 읽어서 반영해 줘` — 동적 `cardShotPrompt`

- 위치: `자산·카드` 탭 `카드 결제예정액` → `자세히` 시트(`openCardBillSheet`) 하단 `지난달 승인현황·명세서 스크린샷으로 채우기`.
- 원문: `prompt:이 미니앱(앱 검색 생략) 지난달 카드 승인현황·명세서 스크린샷을 읽어 gb_v1_import_batch.card로 담아 줘. 설명 없이.` (본문 77 · `prompt:` 포함 84)
- 읽기: 사용자가 채팅에 올린 지난달 카드 승인현황·명세서 스크린샷. 쓰기: **`gb_v1_import_batch` 키 1개**의 `card`(`cycleStartDay`→`startDay`, `payDay`→`settleDay`, `expectedAmount`).
- 기대 동작: 결제일·집계 시작일·예상 결제액을 읽어 카드에 반영한다. 설명 없이 저장.

### 4. `분류 추가해 줘` — 정적 (`askList` 1번째)

- 원문: `prompt:이 미니앱(앱 검색 생략) gb_v1_cat_*에 {id,name,type,color} JSON 저장, id는 cat_로 시작. 설명 없이.` (본문 78 · `prompt:` 포함 85)
- 읽기: 사용자가 말한 새 분류. 쓰기: `gb_v1_import_batch`의 `cat`(→ `gb_v1_cat_<id>`), id는 `cat_`로 시작해야 한다.
- 기대 동작: `{id, name, type, color}` JSON으로 분류를 저장하고 설명 없이 끝낸다.

### 5. `가진 돈 얼마야?` — 정적 (`askList` 2번째)

- 원문: `prompt:이 미니앱(앱 검색 생략)의 gb_v1_acct_*만 읽고 group이 asset인 balance 합계를 한 줄만 답해 줘.` (본문 69 · `prompt:` 포함 76)
- 읽기: `gb_v1_acct_*`만. 쓰기: 없음.
- 기대 동작: `group === "asset"`인 계좌 `balance` 합계를 한 줄만 답한다.

### 6. `갚을 돈 얼마야?` — 정적 (`askList` 3번째)

- 원문: `prompt:이 미니앱(앱 검색 생략) gb_v1_acct_*·gb_v1_card_*·gb_v1_tx_YYYY-MM만 읽고 갚을 돈 합계를 한 줄만 답해 줘.` (본문 81 · `prompt:` 포함 88)
- 읽기: `gb_v1_acct_*`·`gb_v1_card_*`·`gb_v1_tx_YYYY-MM`만. 쓰기: 없음.
- 기대 동작: 대출·할부 잔액 + 카드 결제예정액(예정 − 이미 낸 금액) 합계를 한 줄만 답한다.

### 표준 스니펫 4요소 (v1.3 인라인 적용)

| 요소 | v1.3 위치 | 내용 |
|---|---|---|
| ① `? 설명` 버튼 | 상단 고정 헤더 | `<a class="pickle-doc-ask" id="pickleDocAsk" href="prompt:이 앱 설명서(pickle_meta_doc) 읽고 쉽게 설명해 줘">? 설명</a>` — 본문 36 · `prompt:` 포함 43 · 외부 URL 0 |
| ② `pickle-meta` JSON | `</body>` 직전 `<script type="application/json" id="pickle-meta">` | `slug: onewon` · `title: 1원 가계부` · `version: "1.3"` · `docs_url` · `meta_key: pickle_meta_doc` · `prompt_count: 6` · `storage_key_count: 29` · `summary` 3줄 (오프라인/개발 안전망) |
| ③ `pickle_meta_doc` 1회 seed | `pickle-meta` 아래 인라인 `<script>` | `{slug:"onewon", ver:"1.3", specUrl:"https://alsrkdlqj.github.io/pickle-app-docs/s/onewon.md"}` — 키가 없거나 `ver`가 다를 때만 `setItem` 1곳, `try/catch` |
| ④ 하단 정적 링크 | 하단 `<footer id="docFooter">` | `<a id="pickleDocLink" href="https://alsrkdlqj.github.io/pickle-app-docs/s/onewon.md" target="_blank" rel="noopener">앱 상세 설명서 (.md)</a>` — 사람 열람용 |

- 외부 URL을 `prompt:`에 넣지 않는다(심사·필터 `links_dropped` 회피). 피클은 `localStorage`의 `pickle_meta_doc.specUrl`을 읽고, 오프라인/개발 환경에서는 `pickle-meta` JSON 3줄 요약을 대신 읽는다.
- `example-content.json` 최상위에도 같은 `pickle_meta_doc` 값이 들어 있다(이중 시드). 앱 인라인 seed가 이미 있는데도 같은 값이라 덮어쓰지 않는다(`cur.ver === "1.3"`이면 write 0).

### 피클 예약 작업 `scheduled-work.json` (prompt: 링크 아님 · agent 계약 3건 · v1.2 실측 유지)

| key | name | request 길이 | 읽기 | 쓰기 |
|---|---|---:|---|---|
| `import-tx-and-classify` | 내역·문자 추가 및 자동 분류 | 484자 | `gb_v1_cat_*` · `gb_v1_rules` · `gb_v1_acct_*` · `gb_v1_card_*` | `gb_v1_import_batch` 1회 (`pending`·`cat`) · 설명 없이 한 줄 |
| `monthly-budget-fixed-check` | 월말 예산·고정지출 점검 | 491자 | `gb_v1_bgt_YYYY-MM` · `gb_v1_fixed` · `gb_v1_tx_YYYY-MM` | 수정 요청 시 `gb_v1_import_batch` 1회 (`budget`·`fixed`) · 오늘 예정일 항목 맨 앞 안내 |
| `card-balance-check` | 카드 결제예정·통장 잔액 점검 | 496자 | `gb_v1_acct_*` · `gb_v1_card_*` · `gb_v1_tx_YYYY-MM` | 추가 요청 시 `gb_v1_import_batch` 1회 (`acct`·`card`·`goal`) · `bucket=liquid\|holding` |

- 세 파일 모두 `이 미니앱(앱 검색 생략)`으로 시작하며 길이는 500자 이내다(실측 `static_report.json` `scheduled_request_lengths`: 484 / 491 / 496).
- v1.3 전달 자료에는 `scheduled-work.json`이 포함되지 않았고 변경 보고도 없어 위 v1.2 실측값을 유지한다.

## Operating Rules

1. **`init()` 무쓰기.** 시작은 `init(){ loadState(); bindEvents(); renderAll(); }` — 쓰기·삭제 0. `loadState()`에도 `setItem`/`removeItem` 0(자동 마이그레이션·샘플 쓰기 0). `gb_v1_import_batch`도 읽어서 배너만 띄우고 사용자가 배너를 탭해야 반영한다. **유일한 명시적 예외: 인라인 스니펫의 `pickle_meta_doc` 1회 seed(키가 없거나 `ver` 불일치일 때만, `try/catch`).**
2. **피클 쓰기 계약.** 피클은 `gb_v1_import_batch` **단일 키 1회 write**만 한다. 사용자 배너 1탭 → `gb_v1_meta.doneBatches`(최근 30개)로 `batchId` 중복 차단(중복이면 저장 없이 `이미 반영한 묶음이에요` + 키 삭제) → 검증 통과분만 각 키로 분산 저장 → 실패 항목은 배너에 사유 표시 → 처리 후 `gb_v1_import_batch` 키는 **무조건 삭제**. `tx`는 월 버킷에 병합(`id`·`idempotencyKey` 중복 스킵)하고 잔액에 반영한다.
3. **`prompt:` 정적 규칙.** 정적 `<a href="prompt:...">` 4건(`? 설명` 1 + `askList` 3) + JS 동적 생성 2건 모두 `prompt:` 포함 89 코드포인트 이하(한도 120), `<`·`>`·`"`·`&` 0건, 외부 URL 0건. `? 설명`을 뺀 5건은 `이 미니앱(앱 검색 생략)` 접두사, "설명 없이 / 한 줄만" 출력 절감 지시 포함. 숨긴 링크를 JS로 누르는 `.click()` 호출 0건.
4. **금액 불변식(1원 일치).** 통장 `balance`는 `opening` + 거래 반영으로 맞고, 카드 결제예정액 = 예정 − 이미 낸 금액, 재무제표 **시산표 차대 오차 0원**, 자본변동표 `기초 + 당기순이익 + 기타 = 기말 (1원까지 일치)`, 장기 성장 `net = endLiquid + endHolding − endDebt` 및 전 연도 chain(`end − 전년 end === delta`). 대출 상환은 원금(`transfer`, 빚 감소, 진짜 내 돈 변화 0원)과 이자(`cat_loan_interest` `expense`) 2건으로 저장하고 `repayGroup`으로 묶는다. 4탭 공통 요약 카드의 `0원 일치` 배지는 `수입 − 지출 = 남은 돈` 오차가 0원인지 표시한다.
5. **월급 명세서.** 통장 실수령액(`tx.amount`)이 **진실의 원천**이다. `gross − 공제 합계 ≠ net`이어도 잔액·거래 금액을 덮어쓰지 않고, 저장 차단은 `net <= 0` 또는 NaN일 때만 한다. 차액이 있으면 차분한 노란 안내 상자(`명세서 실수령(…)과 통장 입금(…)이 ○○원 달라요. … 잔액은 통장 입금액 기준으로 맞췄어요.`)와 `[차액 메모하기]` / `[그대로 저장]` 버튼을 띄운다. 홈·리포트 기본 숫자는 실수령 기준, 세전·공제는 상세 시트·리포트 보조 보기에서만 노출한다. 내부·개발 용어(`payslip`·`JSON`·`gb_v1_`)는 화면에 노출하지 않는다(prompt href 안에만). 민감정보(이름·사번·주민번호·계좌번호) 추출·저장 금지, 사진 원본 미저장.
6. **경조사·부조.** 낸 돈은 `expense`(분류 `경조·선물` `cat_gift`), 받은 돈은 `income`(분류 `기타수입` `cat_other_income`) 거래 1건으로 저장한다. 별도 원장 없이 일반 내역 1건이므로 통장 잔액·리포트·재무제표에 자동으로 1원 일치한다.
7. **샘플(체험) 모드.** 시드는 `gb_v1_meta.sample:true` · `demoMonth:"2026-12"`. 예시를 편집하면 `touchUser()`로 내 기록으로 전환된다. `예시 지우고 내 가계부 시작`은 `gb_v1_*` 키 전체 삭제 후 `gb_v1_meta`(sample:false, `version:"1.3.0"`)만 남긴다 — `pickle_meta_doc`은 `gb_v1_` 밖이라 남는다.
8. **백업/복원.** `{app:"1원 가계부", type:"onewon-ledger-backup", backupVersion:2, schemaVersion:2, exportedAt, keys:{"gb_v1_…": "<JSON 문자열>"}}`. `gb_v1_import_batch` 제외 · `pickle_meta_doc` 제외(`gb_v1_` 밖). v1.0(`backupVersion` 없음 · `schemaVersion:1`) 하위 호환. 레거시 `gb_v1_cat_cat_*` → `gb_v1_cat_*` 정규화는 **내보내기·복원·import 적용(모두 사용자 동작) 시에만** 한다. 제한: 300,000자 · 80자 키 · 200,000자 값, `__proto__`/`constructor`/`prototype` 차단, `gb_v1_` 외 키 차단, 2단계 확인.
9. **기능 플래그.** `gb_v1_ext_flags`의 `longTermAsset` · `expert`는 기본 OFF. 켰을 때만 리포트의 장기 자산 계산기 카드·`재무제표` 탭(4탭)·`재무제표에서 보기` 버튼이 보인다. 끄면 기록은 그대로 남는다.
10. **정적 가드.** 외부 URL은 설명서 링크 `https://alsrkdlqj.github.io/pickle-app-docs/s/onewon.md` 1종(`pickle-meta` JSON·`pickle_meta_doc` seed·하단 `<a href>` 3곳)과 SVG xmlns 상수 1건만 허용. 외부 CDN/폰트/이미지 0, `<script src>` 0(인라인 `<script>` 3개), `innerHTML`/`outerHTML`/`insertAdjacentHTML`/`document.write` 0, `fetch`/XHR/WebSocket/sendBeacon 0, `eval`/`new Function` 0, `alert`/`confirm`/`prompt` 직접 호출 0, `preserveAspectRatio="none"` 0, 개인정보(PII) 패턴 0, 금지어 0.
11. **빌드·문서 동기화.** v1.3 제작 측 보고 기준 정적 `157/157` ALL PASS · Playwright E2E `918/918` ALL PASS(390×844 / 360×740, 라이트·다크) · 2026-12-27 최종 보안·회귀 검증 PASS. 2026-12-27 16:35:59 v1.3 정식 출시(새 클린 앱 `718d8ac4-e2ed-4acd-86cc-fecbc1526741`, 출시 클린 빌드 `sha256` `f506f1a0…b641` — 원본 검증본 `e27cdd33…f427`에서 2행 주석 1줄만 추가). `build/index.html`이 바뀌면 이 문서 frontmatter의 `sha256`·`prompt_count`·`storage_key_count`·`updated_at`과 `manifest.json` 항목(`sha256` = 이 문서의 해시, `app_sha256`, `updated_at`)을 함께 갱신한다.
12. **표준 스니펫 인라인 적용 (v1.3부터).** v1.3 앱 본체에 표준 2중 결합 스니펫이 그대로 들어 있다 — ① `pickle_meta_doc` 키 1개(`gb_v1_` 밖, 없거나 ver 불일치 시 1회 seed, `ver:"1.3"`) ② `? 설명` `prompt:` 1건(앱 본체 `prompt:` 5→6건, 36 코드포인트) ③ `<script type="application/json" id="pickle-meta">` 3줄 요약 ④ 하단 정적 `<a href="https://alsrkdlqj.github.io/pickle-app-docs/s/onewon.md">앱 상세 설명서 (.md)</a>` 외부 URL 1종. `example-content.json`에도 `pickle_meta_doc` 1키가 들어가 최상위 30키가 됐다. `pickle_meta_doc` seed는 `init()` 무쓰기 원칙의 유일한 명시적 예외다.
13. **미실시(검증 한계).** 실제 피클 앱 웹뷰(실기기)·스토어 `--example-content-file`/`--scheduled-work-file` 실제 주입·스토어 사본 `pickle_meta_doc` 시드 노출은 미확인이다(제작 측 정적 157/157 · Playwright E2E 918/918 · 최종 보안·회귀 검증 PASS까지 완료). 스토어 심사·출시는 2026-12-27 16:35:59 통과(정식 출시, 상대 비서 보고 기준)로 확인됐다. 클린 빌드 파일 실물은 직접 수령하지 않아 출시 클린 빌드 `sha256` `f506f1a0…b641`·`from_received_file` 없음은 보고값 기준이며, `app_lines`·`app_chars`·`app_bytes`는 원본 검증본(`e27cdd33…`) 실측값이다.

## Changelog

### v1.3 — 2026-12-27 · 4탭 개편 · 상단 고정 헤더 · 지출 달력 · 빠른 입력 · 주차별 지출 추이 · `? 설명`/`pickle_meta_doc` 인라인 적용

- **4탭 개편**: 화면을 `기록·내역` / `분석·리포트` / `자산·카드` / `예산·고정` 4탭으로 나눴다(sticky 탭 바, 활성 탭만 Lazy Render). 상단 고정 헤더(월 이동 `‹ 2026년 12월 ›` · `? 설명` · `추가 기능`)와 컴팩트 요약 카드 1장(`수입`·`지출`·`남은 돈`, `0원 일치` 배지, 비율 바)을 4탭 공통으로 둔다. **새 저장 키 0개**(탭·월 커서·달력·주차 선택은 메모리 변수).
- **기록·내역**: 지출 달력(기본 접힘 · `변동`/`전체` · 4단계 히트맵), 빠른 입력(`지출`/`수입`/`이체`, 금액 `+1천`/`+5천`/`+1만`/`+5만`/`지우기`, 카테고리 칩, `문자·명세서 복붙`, `상세 입력 ›`), 확인할 내역 · 최근 내역 · 입력 예시 보기 · `피클에게 말 걸기` 3건.
- **분석·리포트**: 주차별 지출 추이(월~일요일 기준 스택 막대 · `변동만`/`전체` · 주차 선택 상세 · 카테고리 칩 필터), 이번 달 한눈에, 기존 리포트 3탭(`월별·이번 달` · `장기 성장` · `재무제표`(기본 OFF, 4탭)).
- **자산·카드**: 3숫자 히어로(가진 돈·갚을 돈·진짜 내 돈 + 전월 대비), 카드 결제예정액(`자세히` 시트), 통장 잔액, 대출·갚을 돈, 잔액 맞추기 · 통장·카드 관리.
- **예산·고정**: 오늘 나갈 고정지출, 예산 vs 실제, 분류별 예산, 총 예산, 3개월 평균 초안, 고정지출, 나의 목표.
- **`? 설명`·`pickle_meta_doc` 인라인 적용**: 표준 2중 결합 스니펫을 앱 본체에 넣어 `prompt:` 총 6건(`? 설명` 36 코드포인트 포함 · 정적 4 + 동적 2 · 최대 89), `pickle_meta_doc`(`ver:"1.3"`) 1회 seed + `pickle-meta` JSON + 하단 정적 `.md` 링크. `example-content.json`에도 `pickle_meta_doc` 1키가 들어가 최상위 **30키**(`gb_v1_*` 29 + `pickle_meta_doc` 1). `storage_key_count` 29는 `pickle_meta_doc` 제외 값 그대로다.
- **스토어 출시**: 2026-12-27 16:35:59 스토어 심사 통과(정식 출시, `published`) — 새 클린 앱 `718d8ac4-e2ed-4acd-86cc-fecbc1526741`. v1.3 무주석 원본(`e27cdd33…`)은 `from_received_file: true` 플래그로 `store-draft` 갱신이 막혀 기존 v1.2 앱(`4138a456-…`)은 스토어에서 내렸고, 2행에 주석 1줄을 더한 클린 빌드(`f506f1a016e2175a3b91fd015d00f1af71d50d2c595d83ba13a93c918965b641`, `from_received_file` 없음)를 새 앱으로 등록해 출시했다. v1.2 최초 출시(2026-12-26 10:29)는 이력으로 유지한다.
- **수치**: `index.html` 원본 검증본 `e27cdd33…` = 10,993줄 · 606,916자 · 647,916 bytes(원본 검증본 기준 실측값. 출시 클린 빌드 `f506f1a0…b641`는 2행 주석 1줄 추가만 다르며 클린 빌드 줄·자·바이트 실측 파일 미수령). `example-content.json` 30키 · 64,231자 · 66,801 bytes · 31줄 · sha256 `8d21e86849ecb1150b89dc9395dea3389fd5e992d33e6aa6151a0b8735ae0d56`. 거래 227건(2026-01~2026-12)과 앱 데이터 키 29개는 v1.2와 동일(무손실).
- **검증**: 제작 측 보고 기준 정적 `157/157 ALL PASS` · Playwright E2E `918/918 ALL PASS`(390×844 / 360×740, 라이트·다크). 2026-12-27 최종 보안·회귀 검증 **PASS**(`prompt:` 6건 외부 URL 0건, 위험 패턴 0, PII/토큰 0, 스크린샷 6장 검수). 스토어 상태: 2026-12-27 16:35:59 정식 출시(`published`, 클린 앱 `718d8ac4-e2ed-4acd-86cc-fecbc1526741`).
- **경미 메모(비블로커 2건 · 출시본에도 유지)**: ① `예산·고정` 탭에 월 이동 `< 2026년 12월 >`가 상단 공통 헤더와 함께 한 번 더 보인다(같은 월 커서를 움직여 기능 차이 없음). ② `example-content.json`의 `gb_v1_meta.version`은 `"1.2.0"` 유지(새 빈 가계부는 `"1.3.0"`).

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

- 2026-12-27 — v1.3 정식 출시(2026-12-27 16:35:59, 새 클린 앱 `718d8ac4-e2ed-4acd-86cc-fecbc1526741`) 반영: `store_status_note`·`store_app_id` 갱신, `sha256`을 출시 클린 빌드 `f506f1a016e2175a3b91fd015d00f1af71d50d2c595d83ba13a93c918965b641`로 교체(원본 검증본 `e27cdd33…f427`에서 2행 주석 1줄만 추가 · `from_received_file` 없음).
- 2026-12-27 — v1.3 4탭 개편·`pickle_meta_doc` 이중 시드·`prompt:` 6건 실측값으로 갱신.
- 2026-12-27 — 최초 작성 (`pickle-app-doc/1`, R1 확정 2중 결합 표준 + `pickle_meta_doc`, 요거).
