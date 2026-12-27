---
slug: trip-maker
title: "출장·병원·모임 비서"
subtitle: "먼 곳에 다녀오시나 봐요?"
app_slug: trip-maker
app_version: "1.0"
doc_version: "1.0"
schema_version: pickle-app-doc/1
version: "1.0"
updated_at: 2026-12-27
docs_url: https://alsrkdlqj.github.io/pickle-app-docs/s/trip-maker.md
meta_key: pickle_meta_doc
storage_keys: [pickle_meta_doc, trip_sample_chk_up_train, trip_sample_chk_subway, trip_sample_chk_meeting, trip_sample_chk_lunch, trip_sample_chk_return_go, trip_sample_chk_dinner, trip_sample_chk_down_train, trip_sample_route, trip_template_spec_v1]
store_app_id: dd4ba4d4-de4a-4e7b-b69e-dfab27d9732c
app_sha256: 7d1eab93dfc84526b713653d352c81b702d235b462a86dd8f8d81b2e27a27c26
app_sha256_note: "출시 클린 빌드(2026-12-27 16:19:01 KST) — 수신 원본 e166ef412a04aa9574f547cbf5bc10feda088c1dd350989f36f031152955ded6의 2행에 <!-- trip-maker v1.0 clean build (2026-12-27) --> 주석 1줄만 추가"
app_bytes: 80232
storage_key_count: 9
prompt_count: 6
status: "published"
store_status: published
store_status_note: "v1.0 2026-12-27 16:19:01 KST 스토어 정식 출시(published, 클린 앱 dd4ba4d4-de4a-4e7b-b69e-dfab27d9732c · 80,232 B · 수신 원본 e166ef41에 2행 주석 1줄 추가)"
---

## AI Quick Reference (비서 전용 빠른 참조)

> 앱 페이지를 읽을 수 없는 비서(Pickle)가 스토어 사본의 `localStorage` 상태와 이 문서만으로 앱을 즉시 설명·검증하기 위한 사실 요약이다. 홍보 문구·추측 없이 실측값만 옮겼다.

### 1. 앱 한 줄 정체

- 출장·병원·모임 비서 v1.0 (`slug: trip-maker`) — "먼 곳에 다녀오시나 봐요?"라는 부제 아래, 출장·병원·모임 같은 하루 동선을 요약·가는길·식사·일정·오는길 5탭 예시(가상)로 보여 주고, 맨 위 버튼 한 번으로 내 일정에 맞는 전용 동선 미니앱을 새로 뽑아 쓰는 기본 폼. 서버·계정·네트워크 없음, 앱 데이터 키 9개(`trip_sample_chk_*` 7 + `trip_sample_route` + `trip_template_spec_v1`)와 추가 식사 키(`trip_sample_meals_v1`, `trip_sample_meal_<id>`, 첫 추가 때 생성). 이 앱은 읽기 전용 템플릿이라 피클이 쓰는 키가 없다(새 동선 앱은 별도 신규 미니앱으로 만든다). 스토어 상태: v1.0 정식 출시(`published`, 2026-12-27 16:19:01 KST `mini_app_store_approved` · 클린 앱 `dd4ba4d4-de4a-4e7b-b69e-dfab27d9732c` · 80,232 B · `app_sha256` `7d1eab93dfc84526b713653d352c81b702d235b462a86dd8f8d81b2e27a27c26`). 출시본은 클린 빌드 새 앱 `dd4ba4d4-…`이며, 기존 초안 앱 ID `8b031e4a-f411-4da7-9c82-f0debe6410b9`는 출시본이 아니다. 클린 빌드는 수신 원본 `e166ef41…` 2행에 `<!-- trip-maker v1.0 clean build (2026-12-27) -->` 주석 1줄만 추가한 것이다.

### 2. `? 설명` 응답 가이드

사용자가 `? 설명`(`prompt:이 앱 설명서(pickle_meta_doc) 읽고 쉽게 설명해 줘`)을 누르면 비서는 `pickle_meta_doc.specUrl`이 가리키는 이 문서를 읽고, 아래 6~7줄을 일반 사용자 말로 풀어 설명한다(개발자 용어 0%, 1버블 5~7줄).

- 이 앱은 출장·병원·모임처럼 먼 곳에 다녀오는 날의 하루 동선을 시간대별로 정리해서 보여 주는 기본 틀이에요.
- 맨 위 '이 폼으로 내 동선 만들어 줘' 버튼을 누르면 채팅창으로 넘어가고, 비서가 이미 아는 정보는 먼저 채우고 모르는 것만 짧게 물어봐요.
- 확인을 받으면 이 앱을 고치지 않고, 내 일정에 맞는 전용 동선 앱을 새로 하나 만들어 드려요.
- 화면은 요약·가는길·식사·일정·오는길 다섯 탭이에요. 필요 없는 탭은 빼고 만들 수 있어요.
- 아래 '예시 화면'은 서울역 ↔ 판교 테크노밸리의 가상 예시예요. 눌러 보면 쓰는 법이 보이고, 실제 내 정보와는 상관없어요.
- 체크한 것과 고른 시각대는 이 기기에만 저장되고, 계정이나 밖으로 보내는 정보는 없어요.
- 자세한 내용은 아래 '앱 상세 설명서 (.md)'를 열어 보세요.

### 3. 조회·주의할 상태 키 / 읽기·쓰기 금지선

| 구분 | 키 | 확인할 내용 |
| --- | --- | --- |
| 먼저 읽기 | `pickle_meta_doc` | `{"slug":"trip-maker","ver":"1.0","specUrl":"https://alsrkdlqj.github.io/pickle-app-docs/s/trip-maker.md"}` |
| 템플릿 규격(핵심) | `trip_template_spec_v1` | JSON 문자열(9,600자 안팎). 4단계 인터뷰 워크플로우, 5탭 기본값·탭 제거 규칙, 교통수단 규격(지하철/자가용/버스/편도), 식사 추가 규칙, `TRIP_DATA` 스키마, 자정 넘김 정렬 규칙, 예시 데이터 |
| 완료 체크(예시 화면) | `trip_sample_chk_up_train`·`subway`·`meeting`·`lunch`·`return_go`·`dinner`·`down_train` | `"1"` \| `"0"` (7개) |
| 오는길 선택 시각대 | `trip_sample_route` | `r_early` \| `r_std` \| `r_last` |
| 사용자 추가 식사 | `trip_sample_meals_v1` + `trip_sample_meal_<id>` | 인덱스 JSON 배열 + 항목 `{"id":"m_...","meal":"카페·간식","name":"","memo":"15:00","done":false}` |
| 현재 탭(저장값 아님) | sessionStorage `trip_sample_tab` | `summary` \| `going` \| `meal` \| `schedule` \| `return` |
| 금지선 — 피클이 직접 쓰지 않음 | 위 `trip_sample_*` 키 전부 | 값을 바꾸는 건 앱을 쓰는 사람의 탭·클릭뿐이다. 피클은 읽기만 한다 |
| 금지선 — 덮어쓰기·추가 금지 | `pickle_meta_doc`, 정의되지 않은 새 키 | `pickle_meta_doc`은 앱이 키가 없거나 `ver`이 다를 때만 1회 seed한다 |
| 새로 만들 동선 앱의 키 | `trip_{tripId}_{cardKey}` · `trip_{tripId}_selected_route` · sessionStorage `trip_{tripId}_tab` | 새 앱은 이 폼의 `trip_sample_*` 키와 섞지 않는다 |

- 이 앱에는 피클의 write 경로가 없다(import batch 없음). 새 동선 앱 제작은 이 앱의 저장값을 바꾸는 게 아니라 **별도 신규 미니앱 생성**이다.
- 민감정보(전화번호·이메일·주민번호·계좌·실명·실제 연락처)는 예시·문서 어디에도 넣지 않는다.
- 외부 URL은 공식 설명서 URL 1곳뿐(정적 링크·`pickle-meta.docs_url`·JS 상수 `DOC.specUrl`). `prompt:` 안에 외부 URL 0건.
- 스토어 시드(`example-content.json`)가 `pickle_meta_doc`을 함께 시드하므로 사본에서도 `mini-app state get`으로 바로 읽힌다.

### 4. 자주 틀리는 엣지케이스·오해 포인트

- 탭 순서·id: `요약`(summary, 첫 기본 탭) · `가는길`(going) · `식사`(meal) · `일정`(schedule) · `오는길`(return). `요약`의 타임라인 행을 누르면 그 항목의 탭으로 이동한다.
- `요약` 타임라인은 7행(상행 열차 06:40 · 지하철 09:20 · 메인 일정 10:40 · 점심 12:00 · 복귀 이동 15:30 · 저녁 17:40 · 하행 열차 19:10)이고, 추가한 식사는 시간순으로 1행씩 더해진다. 진행률 분모 = 7 + 추가 식사 수.
- 현재 시각이 일정 구간(start~end)에 들면 그 행에 `지금` 배지가 붙는다(겹치면 늦게 시작한 항목 우선). `지금 시간 탭으로` 버튼은 지금/다음 일정의 탭으로 이동하고 토스트로 알린다.
- `가는길`·`오는길`의 전체 경유역 `metro-strip`은 `경유역` 토글(`details`)로 기본 접혀 있다. 한 줄 요약 `서울역 → 사당·강남 환승 → 판교` / `판교 → 강남·사당 환승 → 서울역`이 먼저 보이고, 펼치면 16개역(서울역~판교, 양끝 dim 2 포함 총 18칸)이 보인다. **접혀 있어도 경유역 데이터는 절대 생략하지 않는다.**
- `오는길` 경로 비교표 행(16:40 · 17:20 · 18:00)을 누르면 하행 노선도 탑승 시각, 도착 시각, KTX 여유 시간, 마지노선 경고가 즉시 바뀌고 `trip_sample_route`에 저장돼 새로 열어도 유지된다. `r_last`(18:00, 18:41 도착)는 여유 약 25분이라 경고가 뜬다.
- `↺ 체크 초기화`는 완료 체크(7개 + 추가 식사 `done`)만 되돌리고 **추가한 식사 카드는 남긴다**. 추가 식사 삭제는 카드의 `삭제` → `정말 삭제할까요?`(2탭 인라인 확인)로만 한다.
- 추가 식사 가드: 끼니 미선택·중복(같은 끼니+같은 이름+같은 메모)은 인라인 안내로 막는다. `alert`/`confirm`/`prompt()` 다이얼로그는 쓰지 않는다.
- `? 설명`은 표준 스니펫으로 별도 1건. `prompt_count: 6`은 앱 본체 기준이며 스니펫 적용 시 +1(36 코드포인트)이 된다.
- `storage_key_count: 9` = `example-content.json`의 top-level 키 9개(`pickle_meta_doc` 제외). `trip_sample_meals_v1`·`trip_sample_meal_<id>`는 시드 0개(첫 추가 때 생성).
- `init()`에서 쓰는 건 `pickle_meta_doc` 1회 seed뿐(키가 없거나 `ver`이 다를 때). 이미 `ver: "1.0"`이면 재로드 때 0회. 나머지 앱 데이터 키는 `init()`에서 쓰기 0건.
- 오는길 버튼 라벨: `지연 · 다시 계산`(일정이 밀렸을 때 막차까지 하행 재계산) · `하차 알림 걸어 줘`(`채팅 알림으로 예약돼요` 표시). 가는길 `지연·도착 확인`과 이름이 다르다.
- `예시 화면`의 서울역↔판교 테크노밸리, KTX 101/102 (예시), ○○빌딩, A~D 식당은 전부 가상 예시이며 실제 정보가 아니다.
- 자정 넘김 하행 시간표(예: `24:30`, 익일 `00:10`)는 분 단위(24:30 = 1470분)로 환산해 정렬한다.
- 이 앱은 2026-12-27 16:19:01 KST 스토어 정식 출시(`published`)됐다 — 클린 앱 `dd4ba4d4-de4a-4e7b-b69e-dfab27d9732c`. 기존 초안 앱 ID `8b031e4a-f411-4da7-9c82-f0debe6410b9`는 쓰지 않는다.

## Purpose & Non-Goals

> 한 줄: 출장·병원·모임 비서 (v1.0) — 먼 곳에 다녀오시나 봐요? 출장·병원·모임 같은 하루 동선을 요약·가는길·식사·일정·오는길 5탭 예시로 보여 주고, 버튼 한 번으로 내 일정에 맞는 전용 동선 미니앱을 새로 뽑아 쓰는 공개 스토어용 기본 폼.

### 이 앱이 하는 일

- **히어로**: 제목 `출장·병원·모임 비서`, 부제 `먼 곳에 다녀오시나 봐요?`, 보조 1줄(`출장·병원·모임 어디든, 하루 동선을 한곳에 정리해요`), 우측 `? 설명` 칩, 메인 버튼 `이 폼으로 내 동선 만들어 줘` + 4단계 안내 1줄.
- **`예시 화면` 미리보기(5탭)**: `요약`(타임라인·`지금` 배지·`지금 시간 탭으로`·완료 체크·진행률·`↺ 체크 초기화`) / `가는길`(상행 교통 카드 + 출발→환승→도착 요약 + `경유역` 토글 metro-strip + `지연·도착 확인`) / `식사`(점심·저녁 기본 카드 + `+ 식사 추가` 인라인 폼 + `추천받기`) / `일정`(메인 회의 카드 + `일정 변경 요청`) / `오는길`(시각대별 경로 비교표 + 하행 노선도·마지노선 + `지연 · 다시 계산` + `하차 알림 걸어 줘`).
- **하단 `<details>`**: `개발 명세서 · 직접 복사할 제작 프롬프트` — 1탭 복사 버튼(`navigator.clipboard` + fallback) + `앱 상세 설명서 (.md)` 정적 링크.
- **저장값 `trip_template_spec_v1`**(JSON 문자열): 구매자 비서가 `mini-app state get`으로 읽는 4단계 워크플로우·탭 규칙·교통수단(지하철/자가용/버스/편도)·식사 규칙·`TRIP_DATA` 스키마·예시 데이터.

### 실측 규모 (2026-12-27 기준 · `mini-apps/trip-maker/index.html`)

| 항목 | 값 |
| --- | --- |
| 버전 | `1.0` |
| 스토어 앱 ID | `dd4ba4d4-de4a-4e7b-b69e-dfab27d9732c` (클린 빌드 새 앱 · 기존 초안 `8b031e4a-f411-4da7-9c82-f0debe6410b9` 아님) |
| 스토어 출시 | `published` · 2026-12-27 16:19:01 KST `mini_app_store_approved` (첫 출시) |
| `index.html` (출시 클린 빌드) | `80,232 B` — 클린 빌드 실측 파일은 직접 받지 않아 줄·자 수는 미실측 (초안 빌드 `059c4f7d…` 실측은 1,739줄 · 71,950자 · 80,270 bytes) |
| `sha256`(index.html, 출시 클린 빌드) | `7d1eab93dfc84526b713653d352c81b702d235b462a86dd8f8d81b2e27a27c26` — 수신 원본 `e166ef412a04aa9574f547cbf5bc10feda088c1dd350989f36f031152955ded6` 2행에 `<!-- trip-maker v1.0 clean build (2026-12-27) -->` 주석 1줄만 추가 |
| `prompt:` | 6건 (정적 6 + JS 동적 0) — 앱 본체 기준 · 최대 104 코드포인트(`prompt:` 포함). 표준 스니펫 `? 설명` 별도 1건(43) → 적용 시 총 7건 |
| 저장 키 (스토어 시드) | 9개 — `example-content.json` top-level 10키 중 `pickle_meta_doc` 제외. 추가 식사 키 2종은 시드 0개 |
| 예약 작업 | `scheduled_work.json` 1건(`make-trip-app`, agent) — request 374자 (≤500) |
| 외부 URL | 공식 설명서 URL 1곳(정적 링크·`pickle-meta.docs_url`·JS 상수) · 외부 CDN·폰트·`fetch` 0 |
| 검증 | 정적 `138/138` PASS · Playwright E2E `171/171` PASS · 스크린샷 7장(`work/trip-maker-shots/`) |

### 비목표 (Non-Goals)

- 서버·계정·자동 동기화 없음. 외부 CDN·폰트·이미지·네트워크 요청 0, 외부 URL은 공식 설명서 1곳뿐.
- 개인 식별 정보·실제 출장 일정·실제 식당/행사·연락처를 넣지 않는다. 예시는 전부 가상(`서울역 ↔ 판교 테크노밸리`, `KTX 101/102 (예시)`, `A~D 식당 (예시)`).
- 기존 개인용 `출장 동선 기본 폼`(`mini-apps/trip-template/index.html`)과 별개이며 수정·삭제하지 않는다.
- 새 동선 앱은 이 폼 앱을 덮어쓰지 않고 별도 신규 미니앱으로 만든다(끝나면 그 새 앱만 정리 안내, 원본 폼 유지).
- 5탭은 고정 강제가 아니다. 사용자가 빼자고 한 탭은 새 앱에서 제거한다(이 앱의 예시 화면은 5탭 그대로 보여 줌).
- 피클의 직접 쓰기 경로 없음. 이 앱의 저장값은 앱을 쓰는 사람의 탭·클릭으로만 바뀐다.

---

## Storage Keys & Schema

### 공통 규칙

- 이 앱의 앱 데이터 키는 `trip_sample_` 접두사이고, 표준 키 `pickle_meta_doc`과 템플릿 규격 `trip_template_spec_v1`이 함께 있다.
- 저장 키 개수(`storage_key_count`)는 스토어 시드(`example-content.json`)의 실제 top-level 키 수(9)에서 표준 키 `pickle_meta_doc`을 뺀 값이다.
- 탭 상태만 `sessionStorage`(기기·탭 한정)이고 나머지는 `localStorage`입니다.

### 표준 키 (고정 · 모든 앱 공통)

| 키 | 형식 | 스키마 | 쓰기 규칙 |
| --- | --- | --- | --- |
| `pickle_meta_doc` | localStorage / JSON 문자열 | `{"slug":"trip-maker","ver":"1.0","specUrl":"https://alsrkdlqj.github.io/pickle-app-docs/s/trip-maker.md"}` | 키가 없거나 `ver`이 `"1.0"`과 다를 때만 1회 seed/갱신. 매 로드 덮어쓰기 금지. `try/catch` 필수. `init()` 무쓰기 원칙의 유일한 명시적 예외 |

### 앱 데이터 키 (출장·병원·모임 비서)

| 키 패턴 | 예시 키 수 | 스키마 (JSON) | 비고 |
| --- | --- | --- | --- |
| `trip_sample_chk_<key>` | 7 | `"1"` \| `"0"` — key: `up_train`, `subway`, `meeting`, `lunch`, `return_go`, `dinner`, `down_train` | 요약 타임라인·각 탭 카드의 완료 체크가 같은 키를 공유 |
| `trip_sample_route` | 1 | `r_early` \| `r_std` \| `r_last` | 오는길 경로 비교표 선택 |
| `trip_sample_meals_v1` | 0 (첫 추가 때 생성) | `["m_...", ...]` 추가 식사 id 인덱스 | 사용자 추가 식사 |
| `trip_sample_meal_<id>` | 0 (첫 추가 때 생성) | `{"id":"m_...","meal":"카페·간식","name":"","memo":"15:00 · 잠깐 쉬기","done":false}` | 항목별 분리 키 |
| `trip_template_spec_v1` | 1 | JSON 문자열(9,578자) — 4단계 워크플로우·탭 규칙·교통수단·식사 규칙·`TRIP_DATA` 스키마·예시 데이터 | 구매자 비서가 `mini-app state get`으로 읽는다 |
| sessionStorage `trip_sample_tab` | — | `summary` \| `going` \| `meal` \| `schedule` \| `return` | 저장값 아님 · 마지막으로 연 탭 |

### 시드(`example-content.json`) 실측 키 목록 — 10개 (앱 데이터 9 + 표준 1)

- `pickle_meta_doc` — `{"slug":"trip-maker","ver":"1.0","specUrl":"https://alsrkdlqj.github.io/pickle-app-docs/s/trip-maker.md"}`
- `trip_sample_chk_up_train` — `"1"` (예시 화면이 쓰던 중이도록 2개 완료로 시드)
- `trip_sample_chk_subway` — `"1"`
- `trip_sample_chk_meeting` — `"0"`
- `trip_sample_chk_lunch` — `"0"`
- `trip_sample_chk_return_go` — `"0"`
- `trip_sample_chk_dinner` — `"0"`
- `trip_sample_chk_down_train` — `"0"`
- `trip_sample_route` — `"r_std"`
- `trip_template_spec_v1` — JSON 문자열(9,578자)

### 생성할 새 동선 앱의 키 규칙 (`trip_{tripId}_{cardKey}`)

- 완료 체크: `trip_{tripId}_{cardKey}` = `"1"` | `"0"` (예: `trip_2027-03-05-pangyo_up_train`)
- 선택한 복귀 시각대: `trip_{tripId}_selected_route` (`r_early` | `r_std` | `r_last` …)
- 현재 탭: sessionStorage `trip_{tripId}_tab` (저장값 아님)
- 추가 식사: `trip_{tripId}_meals_v1` 인덱스 + `trip_{tripId}_meal_<id>` 항목
- 탭을 빼면(N개) 뺀 탭의 체크 키는 만들지 않는다.

### `TRIP_DATA` 스키마 (새 앱)

```json
{
  "tripId": "2027-03-05-pangyo",
  "date": "2027.03.05 (금)",
  "title": "서울역 ↔ 판교 테크노밸리 출장",
  "subtitle": "가상 예시",
  "mode": "rail_subway | car | bus",
  "dayIndex": 1,
  "tickets": [{"label": "상행", "main": "06:40 → 09:12", "seat": "KTX 101"}],
  "tabs": ["summary", "going", "meal", "schedule", "return"],
  "timeline": [{"key": "up_train", "time": "06:40", "start": "06:40", "end": "09:12", "title": "상행 열차 출발", "sub": "KTX 101 (예시) · 서울역 09:12 도착", "go": "going"}],
  "cards": [{
    "key": "up_train", "tab": "going", "tag": "상행 교통", "tagType": "pill-line",
    "time": "06:40 → 09:12", "title": "KTX 101 · 서울역 09:12 도착",
    "summaryLine": "서울역 → 사당·강남 환승 → 판교",
    "metro": [{"name": "서울역", "state": "active", "sub": "탑승"}, {"name": "사당", "state": "transfer", "sub": "2호선 환승"}],
    "steps": [{"main": "서울역 4호선 사당 방면 탑승", "sub": "7정거장 · 사당역 환승", "dot": "line"}],
    "foods": [{"name": "A 국밥집", "loc": "도보 4분", "menu": ["11:30~21:00", "브레이크타임 없음", "혼밥 편함"]}],
    "timetable": [{"routeId": "r_early", "col1": "16:40", "col2": "신분당선 → 2호선 → 4호선", "col3": "서울역 17:21 도착"}],
    "variants": {"r_early": {"tag": "복귀 · 여유", "time": "17:21 도착", "title": "판교 → 서울역", "metro": [], "steps": [], "warn": ""}},
    "warn": "마지노선: 판교역 18:00 탑승이 마지노선이에요.",
    "links": [{"label": "카카오맵 길찾기", "url": "https://..."}],
    "car": {"route": "주요 도로·IC·휴게소", "eta": "약 2시간 10분", "traffic": "퇴근 시간대 정체 주의", "parking": "○○빌딩 지하 2층 · 30분 1,000원", "links": [{"label": "카카오내비(https)", "url": "https://..."}]}
  }]
}
```

- `mode: "car"`면 `metro` 대신 `car`(예상 경로·정체·주차·길찾기 `https:` 링크)를 채운다. `tabs`에서 뺀 탭은 배열에서 제외하고 탭 바를 `repeat(N, minmax(0,1fr))`로 균등 배치한다.

---

## prompt: Contracts

모든 `prompt:` href는 정적 `<a href="prompt:...">` 만 사용한다(동적 0건, 외부 URL 0건, `<`·`>`·`"`·`&` 0건, 줄바꿈 0건).

### 요약

| # | 위치·라벨 | 생성 | 본문 코드포인트 | `prompt:` 포함 | 하는 일 |
| --- | --- | --- | --- | --- | --- |
| 1 | 히어로 `? 설명` (표준 스니펫) | 정적 | 36 | 43 | 설명서 응대(앱 본체 `prompt_count` 제외, 스니펫 +1) |
| 2 | 히어로 `이 폼으로 내 동선 만들어 줘` | 정적 | 97 | 104 | 4단계 인터뷰 → 확인 → 별도 새 미니앱 제작 |
| 3 | 가는길 `지연·도착 확인` | 정적 | 60 | 67 | 상행 열차 지연·서울역 도착 시간 확인 |
| 4 | 식사 `추천받기` | 정적 | 75 | 82 | 예시 안내 + 새 일정 앱 제작 후 추천받을 끼니·입맛 메모 |
| 5 | 일정 `일정 변경 요청` | 정적 | 63 | 70 | 회의 시간·장소 변경을 일정 카드에 반영 |
| 6 | 오는길 `지연 · 다시 계산` | 정적 | 60 | 67 | 일정 지연 시 지금 시각 기준 막차까지 하행 재계산 |
| 7 | 오는길 `하차 알림 걸어 줘` | 정적 | 47 | 54 | 서울역 도착 전 하차 알림을 채팅 알림으로 예약 |

- 최대 104 코드포인트(`prompt:` 포함, ≤120) · `<`·`>`·`"`·`&` 0건 · 외부 URL 0건 · 줄바꿈 0건.
- `prompt_count: 6` = #2~#7(앱 본체). #1 표준 스니펫은 별도 1건.

### 계약 상세

#### 1. `이 폼으로 내 동선 만들어 줘` — 정적 (`#makeMineBtn`)

- 위치: 히어로 메인 버튼. 탭하면 토스트 `채팅창으로 넘어가면 출장 날짜·장소만 알려 주세요`를 띄우고 `prompt:` 시트로 넘어간다.
- 원문: `이 미니앱(출장·병원·모임 비서)의 규격(trip_template_spec_v1)을 읽고, 내 출장 동선을 별도 새 미니앱으로 만들어 줘. 출장 날짜·장소는 먼저 물어봐 줘.`
- 읽기: `trip_template_spec_v1`, `pickle_meta_doc` / 쓰기: 이 앱의 저장값은 쓰지 않는다(새 미니앱을 만든다).
- 기대 동작(4단계 워크플로우):
  1. **시작** — 사용자가 이 버튼(또는 위임 작업·`scheduled_work` 요청)을 누른다.
  2. **아는 것 자동 확보** — 대화·캘린더·연결된 메일/예약(열려 있는 범위만)·메모에서 이미 아는 출장 정보(날짜, 출발·도착지, 상행·하행 편, 메인 일정 장소·시간, 평소 식사 취향, 선호 지도 앱)를 먼저 모은다.
  3. **모르는 것만 짧게 질문** — 빈칸 전체를 숙제처럼 묻지 말고 아직 빠진 항목만 한 번에 묶어 묻는다. **필수 4개(날짜·출발지/목적지·행사 시각·교통수단)** + 천천히 걷기/환승 여유/하차 알림 필요 여부만 질문. 식사 종류·취향 세부 변경은 앱 생성 후 `식사` 탭 버튼(`+ 식사 추가`·`추천받기`)으로.
  4. **확인 후 새 앱 제작** — 조사 결과(실제 열차·지하철 전체 경유역·탑승 방면·출구·도보 시간·식당 후보·마지노선)와 탭 구성을 짧은 요약으로 보여 주고 **`"이 내용으로 출장 동선 앱 만들까요?"`** 확인을 받는다. OK(`"그래 만들자"` 등)하면 기본 폼을 덮어쓰지 않고 **별도 신규 미니앱**으로 만든다(끝나면 그 앱만 정리·삭제 안내, 원본 폼 유지).
- 자동화 안내: 전날(날씨·복장·예매 체크) / 당일(출발·하차 1~2정거장 전 채팅 알림 예약 + `지연 · 다시 계산`) / 종료 후(영수증·정산 한 줄 체크 + `"이 동선 앱 정리(삭제)할까요?"` 먼저 물어보기).

#### 2. `? 설명` — 표준 스니펫 (고정 · `snippet.html`)

- 원문: `prompt:이 앱 설명서(pickle_meta_doc) 읽고 쉽게 설명해 줘` (본문 36 · 포함 43)
- 기대 동작: `pickle_meta_doc.specUrl` 문서를 읽고 일반 사용자 말로 5~7줄(정체·쓰는 법·저장·안심·설명서 안내)로 답한다(개발자 용어 0%).

#### 3. `지연·도착 확인` — 정적 (`#delayCheckBtn`, 가는길)

- 원문: `이 앱(출장·병원·모임 비서) 상행 열차 KTX 101(예시)의 지연 여부와 서울역 도착 시간을 확인해 줘.`
- 기대 동작: 실제 상행 편의 지연·도착 시각을 확인해 알려 주고, 바뀌면 오전 이동 시각을 다시 짚어 준다.

#### 4. `추천받기` — 정적 (`#mealSuggestBtn`, 식사)

- 원문: `이 앱(출장·병원·모임 비서) 식사 탭은 예시야. 내 일정 앱을 만든 뒤에 근처 식당을 추천받고 싶어. 끼니와 입맛만 먼저 적어 둘까?`
- 기대 동작: `식사` 탭은 가상 예시 화면이므로, 미리 예약된 곳과 메뉴가 있으면 알려 주고 그렇지 않으면 새로 만들어진 내 일정 미니앱에서 정하거나 추천받을 수 있음을 안내한다. 원하면 끼니(아침·점심·저녁·카페·간식)와 입맛만 먼저 메모해 둔다. 지도는 새 앱에서 정적 `<a href>`로 붙인다.

#### 5. `일정 변경 요청` — 정적 (`#scheduleChangeBtn`, 일정)

- 원문: `이 앱(출장·병원·모임 비서) 일정 탭의 회의 시간·장소가 바뀌면 알려 줘. 바뀐 내용대로 일정 카드를 고쳐 줘.`
- 기대 동작: 바뀐 시간·장소를 확인해 일정 카드와 요약 타임라인을 새 값으로 고친다.

#### 6. `지연 · 다시 계산` — 정적 (`#recalcBtn`, 오는길)

- 원문: `이 앱(출장·병원·모임 비서) 일정이 늦어졌어요. 지금 시각 기준으로 막차까지 하행 동선을 다시 계산해 줘.`
- 기대 동작: 현재 시각 기준으로 하행 동선·마지노선을 다시 계산해 알려 주고 바뀐 내용을 반영한다.

#### 7. `하차 알림 걸어 줘` — 정적 (`#alightBtn`, 오는길)

- 원문: `이 앱(출장·병원·모임 비서)의 하행 동선으로 서울역 도착 전 하차 알림을 걸어 줘.`
- 기대 동작: 하차 1~2정거장 전 채팅 알림을 예약한다(버튼 옆 안내: `채팅 알림으로 예약돼요`).

### 피클 예약 작업 `scheduled_work.json` (prompt: 링크 아님 · agent 계약)

| key | name | request 길이 | 읽기 | 하는 일 |
| --- | --- | --- | --- | --- |
| `make-trip-app` | 이 폼으로 새 출장 동선 미니앱 만들기 | 374자 | `trip_template_spec_v1`, `pickle_meta_doc` | 4단계 인터뷰(아는 것 확보 → 빠진 것만 질문 → 확인 → 새 미니앱). 자가용 모드·탭 제거 포함 |

- `request` 원문(요지): 저장값 `trip_template_spec_v1`·`pickle_meta_doc`을 읽고, 아는 출장 정보(날짜·출발지/목적지·행사 시각·교통수단)를 모아 빠진 것만 한 번에 묻는다 → 자가용이면 예상 경로·정체·주차장·길찾기 https 링크 → 빼자고 한 탭은 빼고 → 조사 결과 요약 → `'이 내용으로 출장 동선 앱 만들까요?'` 확인 후 기본 폼은 그대로 두고 새 앱 생성 → 식사 세부는 생성 후 식사 탭 버튼으로.

---

## Operating Rules

1. `init()` 무쓰기 원칙 + `pickle_meta_doc` 1회 seed(키가 없거나 `ver` 불일치 시에만)만 유일한 명시적 예외. 나머지 앱 데이터 키(`trip_sample_chk_*`, `trip_sample_route`, `trip_template_spec_v1`, 추가 식사 키)는 `init()`에서 쓰기 0건.
2. 4단계 워크플로우: ① 시작(버튼·위임 작업) → ② 아는 것 자동 확보 → ③ 빠진 것만 한 번에 짧게 질문(필수 4개 + 천천히 걷기/환승 여유/하차 알림) → ④ 결과 요약 + `"이 내용으로 출장 동선 앱 만들까요?"` 확인 후 **별도 신규 미니앱** 생성. 식사 세부 변경은 생성 후 `식사` 탭 버튼으로.
3. 탭 규칙: 5탭(`요약`·`가는길`·`식사`·`일정`·`오는길`)은 기본값일 뿐 고정 강제가 아니다. 사용자가 빼자고 한 탭은 과감히 제거하고, 남은 N개는 `grid-template-columns: repeat(N, minmax(0,1fr))`로 균등 배치하며 요약 타임라인에서도 뺀 항목을 제외한다. 다일 출장은 `dayIndex`(Day 1·2…), 편도만 있으면 `오는길` 탭 제외.
4. 교통수단 분기: 지하철이면 `출발 → 환승 → 도착` 한 줄 요약 + `경유역` 토글 `metro-strip`(2~3열 자동 줄바꿈, 출발~도착 전체 경유역·탑승 방면·환승 도보 시간·출구 번호·도보 시간 **절대 생략 금지**). **자가용이면** metro-strip 대신 가는길/오는길 카드에 예상 경로 요약(주요 도로·IC·휴게소·예상 소요 시간·시간대별 정체 주의)·목적지 주차장 위치/요금·길찾기 정적 `<a href="https://...">` 버튼(카카오내비/카카오맵·TMAP/티내비·네이버지도 등 검증된 `https:` 링크)을 넣는다. `kakaonavi://`·`tmap://` 같은 커스텀 앱 스킴은 임의 기입 금지(미니앱 웹뷰는 `https:`/`tel:` 정적 `<a href>`만 연다). 버스는 승차홈·터미널 카드.
5. `prompt:` 정적 규칙: 전부 정적 `<a href="prompt:...">`, 120 코드포인트 이하(실측 최대 104), `<`·`>`·`"`·`&` 0건, 외부 URL 0건, 줄바꿈 0건, 동적 생성 0건.
6. 정적 가드: `innerHTML` 0(모든 동적 DOM은 `createElement` + `textContent`), `alert`/`confirm`/`prompt()` 0, 외부 CDN·폰트·이미지·`fetch`/XHR 0, `Pretendard`·`JetBrains Mono` 이름만 지정.
7. 외부 링크: 지도·식당 링크는 정적 `<a href>`로만 넣는다(스크립트로 만든 외부 링크는 웹뷰에서 안 열릴 수 있음). 이 앱의 외부 URL은 공식 설명서 URL 1곳뿐.
8. 접근성·레이아웃: 라이트/다크 모두 텍스트 대비 4.5:1 이상, 터치 영역 44px 이상, `repeat(5, minmax(0,1fr))` 탭 바는 320px에서도 줄바꿈·말줄임 없음, 가로 스크롤 0, `env(safe-area-inset-bottom)` 패딩.
9. 저장 키 분리: 완료 체크 `trip_sample_chk_<key>`(7) / 경로 `trip_sample_route` / 추가 식사 `trip_sample_meals_v1` + `trip_sample_meal_<id>` / 탭 `sessionStorage trip_sample_tab` / 규격 `trip_template_spec_v1`. 새 앱은 `trip_{tripId}_{cardKey}`·`trip_{tripId}_selected_route`·sessionStorage `trip_{tripId}_tab`.
10. 시간표 정렬: 자정 넘김(`24:xx` / 익일 `00:xx`) 하행 시간표는 분 단위로 환산해 정렬한다(24:30 = 1470분).
11. 식사: 점심·저녁 기본 카드 + `+ 식사 추가` 인라인 폼(끼니 칩 4개·식당명(선택)·메모/시간(선택)). 빈 값·중복은 인라인 안내로 막고, 모바일 키보드가 올라와도 저장 버튼이 가리지 않게 폼 아래 여유 패딩·저장 버튼 스크롤 보정을 둔다. 추가 카드만 2탭 인라인 확인으로 삭제. `↺ 체크 초기화`는 완료 체크만 되돌리고 추가 식사 카드는 남긴다.
12. 개인정보 0%: 전화번호·이메일·13자리 타임스탬프·주민번호형 숫자열·실제 일정·실명·실제 식당명 0건. 예시는 전부 가상(`예시 화면`).
13. 빌드·문서 동기화: `index.html`이 바뀌면 이 문서 frontmatter의 `app_sha256`·`prompt_count`·`storage_key_count`·`updated_at`과 `manifest.json` 항목(`sha256` = 이 문서 해시, `app_sha256`, `updated_at`)을 함께 갱신한다. 2026-12-27 16:19:01 KST v1.0 정식 출시(클린 앱 `dd4ba4d4-de4a-4e7b-b69e-dfab27d9732c`, 출시 클린 빌드 `80,232 B` · `sha256` `7d1eab93…7c26` — 수신 원본 `e166ef41…` 2행에 `<!-- trip-maker v1.0 clean build (2026-12-27) -->` 주석 1줄만 추가). 클린 빌드 실물은 직접 수령하지 않아 줄·자 수는 미실측이다.

---

## Changelog

### v1.0 — 2026-12-27 · 최초 작성

- 앱 이름 `출장·병원·모임 비서`, 부제 `먼 곳에 다녀오시나 봐요?`, 슬러그 `trip-maker` · 공개 문서 `https://alsrkdlqj.github.io/pickle-app-docs/s/trip-maker.md`.
- 5탭(`요약`·`가는길`·`식사`·`일정`·`오는길`) 구조, `요약` 대시보드 타임라인(행 탭 이동 + 완료 체크 + `지금` 배지 + `지금 시간 탭으로`).
- `가는길`/`오는길` `출발 → 환승 → 도착` 한 줄 요약 + `경유역` 토글 metro-strip(전체 경유역), `오는길` 시각대별 경로 비교표·마지노선 경고·`지연 · 다시 계산`·`하차 알림 걸어 줘`(`채팅 알림으로 예약돼요`).
- `식사` 점심·저녁 기본 카드 + `+ 식사 추가` 인라인 폼 + `추천받기`.
- 4단계 인터뷰 워크플로우·탭 제거 규칙·자가용 모드·전날/당일/종료 자동화를 `trip_template_spec_v1`·`scheduled_work.json`·이 문서에 반영.
- 표준 스니펫 `? 설명` + `pickle_meta_doc` 1회 seed + 하단 정적 설명서 링크 + `pickle-meta` JSON.
- 실측(초안 빌드 `059c4f7d…` 기준): `index.html` 1,739줄 · 71,950자 · 80,270 bytes · SHA-256 `059c4f7d3b99d23023f44b1138e5539d67b7e15321cde064a28a632b8707acb8` · `prompt:` 6건(스니펫 +1) · 시드 키 9개 · 예약 작업 1건(374자). 출시 클린 빌드(`7d1eab93…7c26`, `80,232 B`)는 수신 원본 `e166ef41…` 2행에 `<!-- trip-maker v1.0 clean build (2026-12-27) -->` 주석 1줄만 추가(줄·자 수 미실측).
- 검증: 정적 `138/138` PASS · Playwright E2E `171/171` PASS · 스크린샷 7장.
- **스토어 출시**: 2026-12-27 16:19:01 KST `mini_app_store_approved`(첫 출시 · `published`) — 클린 앱 `dd4ba4d4-de4a-4e7b-b69e-dfab27d9732c`. 클린 빌드 `80,232 B` · SHA-256 `7d1eab93dfc84526b713653d352c81b702d235b462a86dd8f8d81b2e27a27c26` — 수신 원본 `e166ef41…` 2행에 `<!-- trip-maker v1.0 clean build (2026-12-27) -->` 주석 1줄만 추가. 기존 초안 앱 ID `8b031e4a-f411-4da7-9c82-f0debe6410b9`는 출시본이 아니다.

### 이 문서

- 2026-12-27 — v1.0 정식 출시(2026-12-27 16:19:01 KST, 클린 앱 `dd4ba4d4-de4a-4e7b-b69e-dfab27d9732c`) 반영: `status`/`store_status: published`, `store_app_id` 추가, `app_sha256`을 출시 클린 빌드 `7d1eab93…7c26`로 교체(수신 원본 `e166ef41…` 2행에 `<!-- trip-maker v1.0 clean build (2026-12-27) -->` 주석 1줄 추가).
- 2026-12-27 — 최초 작성 (pickle-app-doc/1 · `pickle_meta_doc` · `trip_template_spec_v1`).
