---
schema: pickle-app-doc/1
slug: "{{slug}}"
title: "{{앱 이름}}"
subtitle: "{{한 줄 부제}}"
version: "{{x.y}}"
updated_at: "{{YYYY-MM-DD}}"
author: "{{작성자 — 예: 요거 (연구소장)}}"
store_status: draft            # draft | final_go | in_review | published | archived
store_status_note: "{{상태 근거 한 줄 — 예: 2026-12-26 최종 GO · 스토어 반영 대기}}"
docs_url: https://alsrkdlqj.github.io/pickle-app-docs/s/{{slug}}.md
prompt_count: 0                # 앱 본체의 prompt: href 수 (정적 + JS 동적 생성 모두). 표준 스니펫의 ? 설명은 별도(+1)
storage_key_count: 0           # 스토어 시드(example-content.json)의 최상위 키 수 실측값. pickle_meta_doc은 제외
sha256: "{{build/index.html 의 sha256 64자리 소문자}}"
app_file: "work/{{앱 폴더}}/build/index.html"
---

<!--
pickle-app-docs 표준 템플릿 (schema: pickle-app-doc/1)

사용법
1. 이 파일을 복사해 `s/{{slug}}.md`로 저장한다. (파일 위치·URL 경로는 `s/{{slug}}.md` 고정)
2. Frontmatter의 {{...}}를 실제 값으로 바꾼다. 값은 반드시 실제 빌드 파일(`build/index.html`,
   `example-content.json`)에서 측정·계산한 사실만 적는다. sha256은 `sha256sum build/index.html`.
3. 아래 고정 H2 6개는 이름·순서를 바꾸지 않는다. 내용은 H3 이하로 채운다. 첫 섹션 `## AI Quick Reference (비서 전용 빠른 참조)`는 비서 우선 섹션이다 — 앱 페이지를 읽을 수 없는 비서(Pickle)가 상태 키와 이 문서만으로 즉시 설명·검증하도록 사실만 선언형으로 적는다(홍보 문구·과장·모호한 표현 금지).
4. 파일을 저장한 뒤 `manifest.json`의 apps[] 항목(특히 `sha256` = 이 문서 파일의 해시, `updated_at`)을 갱신한다.
5. 검증: 이 문서의 `sha256`(앱 본체), `prompt_count`·`storage_key_count`, prompt 길이(≤120 코드포인트 · `<>`/`"`/`&` 0건 · 외부 URL 0건), `manifest.json` JSON 파싱.

고정 H2 섹션 6개
  0. ## AI Quick Reference (비서 전용 빠른 참조)   ← 항상 첫 H2. H3 4개: 1. 앱 한 줄 정체 / 2. `? 설명` 응답 가이드(5~7줄) / 3. 조회·주의할 상태 키·읽기·쓰기 금지선 / 4. 자주 틀리는 엣지케이스·오해 포인트
  1. ## Purpose & Non-Goals
  2. ## Storage Keys & Schema
  3. ## prompt: Contracts
  4. ## Operating Rules
  5. ## Changelog
-->

## AI Quick Reference (비서 전용 빠른 참조)

> 앱 페이지를 읽을 수 없는 비서(Pickle)가 스토어 사본의 `localStorage` 상태와 이 문서만으로 앱을 즉시 설명·검증하기 위한 사실 요약이다. 홍보 문구·추측·과장 없이 실측값만 선언형으로 적는다.

### 1. 앱 한 줄 정체

- **{{앱 이름}} v{{x.y}}** (`slug: {{slug}}`) — {{무엇을 하는 앱인지 1문장}}. 데이터는 {{저장 위치·키 계열·개수}}에만 있고 {{서버·계정·네트워크 여부}}. 피클의 쓰기 경로는 {{`gb_v1_import_batch` 1키 1회 write 등}}뿐이다. 스토어 상태: `{{store_status}}` ({{근거 1줄}}).

### 2. `? 설명` 응답 가이드

사용자가 `? 설명`(`prompt:이 앱 설명서(pickle_meta_doc) 읽고 쉽게 설명해 줘`)을 누르면 비서는 `pickle_meta_doc.specUrl`이 가리키는 이 문서를 읽고, 아래 5~7줄을 일반 사용자 말로 풀어 설명한다.

- {{앱이 무엇인지 — 내부 키 이름·영문 용어 없이}}
- {{핵심 기능 1~2개}}
- {{기능 3~4개 또는 최신 버전 변경}}
- {{데이터가 어디에 있는지·어디로 나가지 않는지}}
- {{피클과 함께 쓰는 방법과 사용자 확인 절차}}
- {{하지 않는 것 / 주의 한 줄}}
- {{자세히 보는 곳(하단 설명서 링크)}}

### 3. 조회·주의할 상태 키 / 읽기·쓰기 금지선

| 구분 | 키 | 확인할 내용 |
|---|---|---|
| 먼저 읽기 | `pickle_meta_doc` | `{"slug":"{{slug}}","ver":"{{x.y}}","specUrl":"https://alsrkdlqj.github.io/pickle-app-docs/s/{{slug}}.md"}` |
| 상태 확인 | `{{대표 키}}` | {{실제 schema — 첫 값·버전·체험 모드 플래그}} |
| 피클이 읽는 앱 데이터 | {{키 패턴 나열}} | 스키마는 아래 `Storage Keys & Schema` 표 그대로 |
| 피클이 쓸 수 있는 유일한 키 | `gb_v1_import_batch` | `{v:1, batchId, ...}` 1키 **1회** write. 앱이 사용자 배너 1탭 뒤 반영하고 이 키를 삭제 |
| 금지선 — 피클이 직접 쓰지 않음 | {{데이터 키 패턴 나열}} | 값을 바꾸는 유일한 경로는 `gb_v1_import_batch` payload다 |
| 금지선 — 덮어쓰기·추가 금지 | `pickle_meta_doc`, 정의되지 않은 새 키 | `pickle_meta_doc`은 앱이 키가 없거나 `ver`가 다를 때만 1회 seed한다 |

- 피클 write 규칙: {{단일 write/batch·중복 차단·처리 후 삭제 규칙 1줄}}.
- 민감정보({{이 앱의 민감정보 예}})는 추출·저장·전달하지 않는다.
- {{외부 URL·prompt: 금지선 1줄}}.

### 4. 자주 틀리는 엣지케이스·오해 포인트

- {{최신 버전 기능이 새 키가 아니라 기존 키의 내장 필드인 경우}}
- {{피클 write가 즉시 반영되지 않는 절차(배너 1탭)}}
- {{체험 모드(`sample:true`)·예시 데이터 주의}}
- {{`storage_key_count`·`prompt_count` 기준에서 빠지는 키·항목}}
- {{숫자·표현의 오해 포인트(명목/실질, 잠정값, 상태 표기 등)}}
- {{입력 형식 제약 1줄}}

## Purpose & Non-Goals

> 한 줄: **{{앱 이름}}** (v{{x.y}}) — {{한 줄 부제}}. {{이 앱이 누구의 어떤 일을 대신하는지 한 문장}}.

### 이 앱이 하는 일
- {{핵심 기능 1 — 사용자에게 보이는 이름 그대로}}
- {{핵심 기능 2}}
- {{핵심 기능 3}}

### 실측 규모 ({{YYYY-MM-DD}} 기준 · {{build/index.html}})
| 항목 | 값 |
|---|---:|
| 버전 | `{{x.y}}` (내부 `gb_v1_meta.version` = `{{x.y.0}}`) |
| `build/index.html` | {{줄 수}}줄 · {{글자 수}}자 · {{바이트 수}} bytes |
| `sha256` | `{{index.html sha256}}` |
| `prompt:` | {{N}}건 (정적 {{n}} + JS 동적 {{m}}) |
| 저장 키 (스토어 시드) | {{N}}개 — `example-content.json` 기준, 새 키 {{0}}개 |
| 예약 작업 | `scheduled-work.json` {{N}}건 — request 최대 {{NNN}}자 (≤500) |
| 검증 | 정적 `{{pass}}/{{total}}` PASS · Playwright E2E `{{pass}}/{{total}}` PASS |

### 비목표 (Non-Goals)
- {{하지 않기로 확정한 것 — 결정일·근거 파일 경로·실측 수치와 함께}}
- {{예: 서버·계정·자동 동기화 없음 — 외부 URL·CDN·네트워크 요청 0}}
- {{예: 개인 식별 정보(이름·사번·주민번호·계좌번호) 추출·저장 금지}}
- {{예: 피클의 직접 쓰기 금지 — `gb_v1_import_batch` 1키 1회 write + 사용자 배너 1탭 반영}}

---

## Storage Keys & Schema

### 공통 규칙
- 모든 앱 데이터 키는 prefix **`gb_v1_`** 를 붙이고 값은 JSON 문자열로 저장한다. {{예외가 있으면 여기에}}
- 저장 키 개수(`storage_key_count`)는 **스토어 시드(`example-content.json`)의 실제 최상위 키 수**로 센다.
- 아래 "표준 키" 1개(`pickle_meta_doc`)는 앱 데이터가 아닌 **설명서 연결 키**로, 개수에 포함하지 않고 별도로 표기한다.

### 표준 키 (고정 · 모든 앱 공통)
| 키 | 형식 | 스키마 | 쓰기 규칙 |
|---|---|---|---|
| `pickle_meta_doc` | localStorage / JSON 문자열 | `{"slug":"{{slug}}","ver":"{{x.y}}","specUrl":"https://alsrkdlqj.github.io/pickle-app-docs/s/{{slug}}.md"}` | **키가 없거나 `ver`가 다를 때만 1회 seed/갱신.** 매 로드 덮어쓰기 금지. `try/catch` 필수. `init()` 무쓰기 원칙의 **유일한 명시적 예외** |

- `pickle_meta_doc`는 `gb_v1_` 접두사 밖이므로 앱의 상태 로드·백업·전체 삭제(`gb_v1_*`만 지움)에서 자동으로 제외된다.
- 스토어 사본(`store_copy`)은 다른 사용자의 피클이 HTML을 `mini-app pull`로 읽지 못하므로, 구매자 비서는 이 키의 `specUrl`로 설명서를 찾는다.

### 앱 데이터 키 ({{앱 이름}})
| 키 패턴 | 예시 키 수 | 스키마 (JSON) | 비고 |
|---|---:|---|---|
| `gb_v1_meta` | 1 | `{schema, app, version, sample, demoMonth?, createdAt?, doneBatches?[], updatedAt}` | `doneBatches` 최근 30개 |
| `gb_v1_{{family}}_<id>` | {{n}} | `{...}` | {{설명}} |
| `gb_v1_import_batch` | 0 | `{v:1, batchId, ...}` | 피클 1회 write 묶음 · 처리 후 무조건 삭제 |
| {{추가 패턴}} | | | |

### 시드(`example-content.json`) 실측 키 목록 — {{N}}개
<!-- 키 이름과 구조를 실제 시드에서 그대로 옮긴다. 지어내지 않는다. -->
- `gb_v1_meta` — …
- `gb_v1_…` — …

### 내장 스키마 (거래 1건의 선택 필드)
```json
{
  "{{선택 필드 이름 }}": { }
}
```
- {{필드별 규칙·생략 시 기본값}}

---

## prompt: Contracts

모든 `prompt:` href는 **정적 `<a href="prompt:...">`** 또는 **JS가 만드는 같은 형태의 `<a>`** 만 쓴다(숨긴 링크를 `.click()`로 누르지 않는다).

### 요약
| # | 위치·라벨 | 생성 | 본문 코드포인트 | `prompt:` 포함 | 하는 일 |
|---:|---|---|---:|---:|---|
| 1 | `{{라벨}}` | 정적/동적 | {{n}} | {{n+7}} | {{동작 1줄}} |
| 2 | `{{라벨}}` | 정적/동적 | {{n}} | {{n+7}} | {{동작 1줄}} |

- 최대 {{n}} 코드포인트(≤120) · `<`·`>`·`"`·`&` 0건 · 외부 URL 0건 · 줄바꿈 0 · `이 미니앱(앱 검색 생략)` 접두사.

### 계약 상세
#### 1. `{{라벨}}` — {{정적/동적}}
- 위치: {{화면·시트}}
- 원문: `{{prompt: ... }}`
- 읽기: {{읽는 키}} / 쓰기: {{쓰는 키·형식}}
- 기대 동작: {{피클이 무엇을 해야 하고 무엇을 하면 안 되는지}}

### 표준 스니펫 `? 설명` (고정 · `snippet.html`)
| 라벨 | 원문（`prompt:` 제외） | 코드포인트 | `prompt:` 포함 | 하이퍼링크 |
|---|---|---:|---:|---|
| `? 설명` | `이 앱 설명서(pickle_meta_doc) 읽고 쉽게 설명해 줘` | 36 | 43 | 없음（외부 URL 0） |

- 이 1건은 앱 본체 `prompt_count`에 넣지 않고 **"스니펫 적용 시 +1"** 로 기록한다.

### 피클 예약 작업 `scheduled-work.json` (prompt: 링크 아님 · agent 계약)
| key | name | request 길이 | 읽기 | 쓰기 |
|---|---|---:|---|---|
| `{{key}}` | {{name}} | {{n}}자 | {{키}} | `gb_v1_import_batch` 1회 |

---

## Operating Rules

1. **`init()` 무쓰기.** 시작 시 `loadState(); bindEvents(); renderAll();` — 쓰기·삭제 0. 피클 묶음(`gb_v1_import_batch`)도 읽어서 배너만 띄우고 사용자가 탭해야 반영한다. **유일한 명시적 예외: 표준 스니펫의 `pickle_meta_doc` 1회 seed(없거나 `ver` 불일치 시에만).**
2. **피클 쓰기 계약.** 피클은 `gb_v1_import_batch` **단일 키 1회 write**만 한다. `batchId` 중복은 `gb_v1_meta.doneBatches`로 차단, 검증 통과분만 각 키로 분산 저장, 실패 항목은 배너에 사유 표시, 처리 후 키는 무조건 삭제.
3. **`prompt:` 정적 규칙.** 120 코드포인트 이하(실측 최대 {{n}}), `<`·`>`·`"`·`&` 0건, 외부 URL 0건, `이 미니앱(앱 검색 생략)` 접두사, "설명 없이 / 한 줄만" 같은 출력 절감 지시. 숨긴 링크 `.click()` 0건.
4. **금액 불변식.** {{이 앱의 1원 일치 규칙 — 예: 통장 잔액, 카드 결제예정, 재무제표 차대 0원}}
5. **민감정보.** {{개인정보 규칙}}
6. **샘플·초기화.** {{체험 모드·초기화 규칙}}
7. **백업·복원.** {{backupVersion·제외 키·정규화 규칙}}
8. **기능 플래그.** {{`gb_v1_ext_flags` 기본 OFF 항목}}
9. **정적 가드.** 외부 URL·CDN·폰트·이미지 0, `innerHTML` 0, `fetch`/XHR/WebSocket 0, `alert`/`confirm`/`prompt` 0, PII 패턴 0, 금지어 0.
10. **빌드·문서 동기화.** `build/index.html`이 바뀌면 이 문서 frontmatter의 `sha256`·`prompt_count`·`storage_key_count`·`updated_at`와 `manifest.json`의 항목(`sha256` = 이 문서의 해시, `app_sha256`, `updated_at`)을 함께 갱신한다.
11. **스니펫 적용 시 변경점.** 표준 스니펫은 `pickle_meta_doc` 키 1개, `? 설명` prompt 1개(총 +1), 하단 정적 `<a href="https://alsrkdlqj.github.io/pickle-app-docs/s/{{slug}}.md">` 외부 URL 1개를 추가한다. 앱의 "외부 URL 0건" 정적 검사는 이 문서 URL 1건을 허용하도록 예외 처리한다.

---

## Changelog

### v{{x.y}} — {{YYYY-MM-DD}} · {{변경 제목}}
- {{변경 1 — 사용자에게 보이는 이름 그대로, 저장 키 변화(새 키 0개 등), prompt 변화({{n}}→{{m}}건)}}
- {{변경 2}}
- 검증: 정적 `{{pass}}/{{total}}` ALL PASS · Playwright `{{pass}}/{{total}}` ALL PASS · {{스크린샷 수}}장

### v{{이전 버전}} — {{YYYY-MM-DD}}
- {{이전 버전 요약}}

### 이 문서
- {{YYYY-MM-DD}} — 최초 작성 (pickle-app-doc/1 · 2중 결합 표준 · `pickle_meta_doc`)
