---
schema: pickle-app-doc/1
schema_version: pickle-app-doc/1
slug: pii-pseudonymizer
title: "성명·주소 가명 변환기"
subtitle: "외부 AI에 넘기기 전, 엑셀 실명·주소를 가명으로"
version: "1.2-store"
updated_at: 2026-12-31
author: "요거 (연구소장)"
store_status: draft
store_status_note: "2026-12-31 개인 미니앱 등록 완료 · 스토어 초안 미개설 — from_received_file:true 로 store-draft start 거부(code: received). 스토어 미제출·미심사"
docs_url: https://alsrkdlqj.github.io/pickle-app-docs/s/pii-pseudonymizer.md
meta_key: pickle_meta_doc
prompt_count: 0
storage_key_count: 0
storage_keys: []
sha256: "95f9688a3b6e92a006b304050fd6267f803ea5ddfadd9a373b64652083326735"
app_sha256: "95f9688a3b6e92a006b304050fd6267f803ea5ddfadd9a373b64652083326735"
app_file: "downloads/pii-pseudonymizer-v1.2-store/pii-pseudonymizer.html"
app_lines: 3420
app_chars: 157408
app_bytes: 172331
---

## AI Quick Reference (비서 전용 빠른 참조)

> 앱 페이지를 읽을 수 없는 비서(Pickle)가 스토어 사본의 상태와 이 문서만으로 앱을 즉시 설명·검증하기 위한 사실 요약이다. 홍보 문구·추측 없이 이 문서의 실측값만 옮겼다.

### 1. 앱 한 줄 정체

- **성명·주소 가명 변환기 v1.2-store** (`slug: pii-pseudonymizer`) — 엑셀(`.xlsx`)·CSV·TSV·텍스트의 성명·주소·생년월일·전화번호를 100% 브라우저 메모리 안에서 가명으로 바꾸고, 대응표 JSON으로 원본 그대로 되돌리는 단일 HTML 도구. 서버·계정·네트워크 없음(`connect-src 'none'`, 외부 요청 0건). **브라우저 저장소를 전혀 쓰지 않는다** — `localStorage`·`sessionStorage`·`indexedDB`·쿠키 0건, 앱 데이터 키 **0개**(`storage_key_count: 0`), `prompt:` 링크 **0건**(`prompt_count: 0`). 탭을 닫으면 대응표는 메모리에서 사라진다. 스토어 상태: 미출시 — 2026-12-31 개인 미니앱으로 등록했으나 스토어 초안 개설이 거부됐다(`from_received_file: true`, `mini-app store-draft start` 응답 `code: "received"`). 스토어 미제출·미심사.

### 2. `? 설명` 응답 가이드

이 앱에는 `? 설명` 버튼과 `prompt:` 링크가 **없다**(`prompt_count: 0`). 사용자가 앱 설명을 물으면 비서는 이 문서(`docs_url`)를 읽고 아래 6~7줄을 일반 사용자 말로 풀어 설명한다.

- 이 앱은 외부 AI나 외주처에 자료를 넘기기 전에, 엑셀·CSV에 있는 이름·주소·생년월일·전화번호를 가명으로 바꿔 주는 도구예요.
- 엑셀 파일을 넣으면 이름·주소 같은 열을 헤더와 값 패턴으로 알아서 찾아 바꾸고, 셀 서식·수식·병합·열 너비는 그대로 둬요.
- 같은 이름의 다른 사람(동명이인)이 있으면 '성명 + 생년월일' 같은 복합 키로 분리하거나, '동명이인 의심' 배지로 알려 줘요.
- 가명으로 바꾼 파일과, 원본으로 되돌리는 대응표 파일을 따로 받아요. 대응표는 밖으로 보내지 말고 내 PC에만 보관해요.
- 모든 처리는 이 브라우저 메모리 안에서만 되고, 인터넷으로 나가는 요청과 브라우저 저장소 사용이 0건이에요. 탭을 닫으면 대응표는 사라져요.
- 위쪽 '오프라인용 HTML 다운로드' 버튼으로 이 도구 자체를 파일 하나로 내려받아 인터넷 없는 PC에서 열 수 있고, '가상 명단으로 체험하기' 버튼으로 가상 6행 명단을 써서 변환부터 복원까지 바로 체험할 수 있어요.
- 자세한 내용은 아래 '앱 상세 설명서 (.md)'를 열어 보세요.

### 3. 조회·주의할 상태 키 / 읽기·쓰기 금지선

| 구분 | 키 | 확인할 내용 |
|---|---|---|
| 먼저 읽기 | (없음) | 이 앱은 `localStorage` 키를 하나도 쓰지 않는다(`storage_key_count: 0`). `pickle_meta_doc`도 앱이 seed하지 않으며, 스토어 시드(`example-content.json`)를 두지 않는다 |
| 상태 확인 | (없음) | `sessionStorage`·`indexedDB`·쿠키도 0건 — 앱을 닫으면 상태가 남지 않는다 |
| 피클이 읽는 앱 데이터 | (없음) | 저장 키 0개. `mini-app state get`으로 읽을 앱 키가 없다 |
| 피클이 쓸 수 있는 키 | (없음) | 피클 write 경로(import batch)가 없다 — `mini-app state set`으로 넣을 값 자체가 없다 |
| 금지선 — 새 키 추가 금지 | 정의되지 않은 `localStorage` 키 | 앱 코드의 `localStorage` 호출 0건. 값을 넣어도 앱 동작이 바뀌지 않는다 |
| 금지선 — 원본·대응표를 밖으로 보내지 말 것 | 저장 키 아님(파일) | 대응표 JSON에는 원본 실명·주소·`keyHint`(보조 키 값)가 그대로 들어 있다. 외부 AI·공유 드라이브·메일에 올리지 않는다 |

- 이 앱은 저장값이 없으므로 피클이 상태를 대신 읽거나 쓰는 일이 없다. 사용자에게 안내할 것은 "대응표는 본인 PC에만 보관" 하나다.
- 민감정보: 이 앱에 넣는 명단(실명·주소·생년월일·전화번호)은 브라우저 메모리에서만 처리되며, 서버·저장소로 전송하거나 피클이 대신 읽어 저장하지 않는다.
- 설명서 연결: 앱 본체에 `pickle_meta_doc`·`specUrl`·외부 URL 링크·`? 설명` 버튼이 **0건**이다(정적 `<a href>` 0건, 외부 URL 문자열은 OOXML XML 네임스페이스 3개뿐). 이 문서는 `docs_url`(위 frontmatter·`manifest.json`)로만 찾는다.

### 4. 자주 틀리는 엣지케이스·오해 포인트

- **`storage_key_count: 0`·`prompt_count: 0`.** 다른 스토어 앱에 있는 `pickle_meta_doc` seed(표준 스니펫)와 `? 설명` `prompt:` 링크가 이 앱에는 **적용되지 않았다**. `state get`으로 `specUrl`을 얻을 수 있으니 그냥 `state get`을 부르지 않는다.
- **스토어 사본(구매자 피클)은 앱 HTML을 `mini-app pull`로 읽지 못한다.** 이 문서(`docs_url`)가 설명의 유일한 출처다.
- **v1.2-store = v1.1 기능 100% 유지 + 상단 액션 바 2개**(`💾 오프라인용 HTML 다운로드` · `✨ 가상 명단으로 체험하기` + 안내 문구). 새 저장 키 0개.
- **대응표 JSON 스키마는 v1.1 그대로(`version: "1.1"`).** v1 대응표(`version: 1`, `identityRule`·`keyHint` 없음)도 100% 하위 호환 복원된다.
- **`💾 오프라인용 HTML 다운로드` 파일은 빌드 파일과 byte 동일하지 않다.** 초기 로드 시점의 DOM `outerHTML` 앞에 `<!DOCTYPE html>\n`을 붙인 스냅샷이라 172,331 B → 172,467 B(+136 B). 기능·내용은 같고, 다운로드 파일의 `SELF_HTML`은 다운로드 파일 자신과 byte 일치한다.
- **폰 WebView에서는 다운로드가 막히거나 저장 위치가 안 보일 수 있다.** PC 브라우저에서 받도록 안내한다(앱 안에도 같은 팁이 있다).
- **생년월일 `연도만 유지`는 같은 해 출생자가 여럿이면 1:1 복원이 불가하다**(`1985-XX-XX`로 겹침). 정확 복원은 연번형·가상 날짜.
- **텍스트(붙여넣은 글) 모드에는 열이 없어 동명이인 식별(복합 키·의심 탐지)이 적용되지 않는다**(동명이인 카드 숨김).
- **실제 Microsoft Excel·한컴 한셀에서 열어 보는 검증은 미실시**(openpyxl·XML·zip 검증까지). `.xls`·암호화·ZIP64 미지원.
- **가상 체험 6행은 100% 가상 데이터**(`가상하람` 3행 등)이며 실제 개인정보 0건이다.
- **스토어 상태: 미출시 — 스토어 초안 미개설.** 2026-12-31 개인 미니앱으로 등록됐지만, 외부 제작자(요거)가 만든 파일에서 시작한 미니앱(`from_received_file: true`)이라 `mini-app store-draft start`가 `code: "received"`로 거부됐다. 스토어 초안이 없고 제출·심사 전이다. `published`로 말하지 않는다.

## Purpose & Non-Goals

> 한 줄: **성명·주소 가명 변환기** (v1.2-store) — 외부 AI에 넘기기 전, 엑셀 실명·주소를 가명으로. 엑셀(`.xlsx`)·CSV·TSV·텍스트의 성명·주소·생년월일·전화번호를 100% 오프라인에서 가명으로 바꾸고, 대응표 JSON으로 원본 그대로 되돌리는 단일 HTML 도구.

### 이 앱이 하는 일
- **① 가명 변환**: `.xlsx`(순수 JS ZIP `deflate-raw` + DOMParser) · `.csv`(EUC-KR/CP949·UTF-8 자동) · `.tsv` · 표·텍스트 붙여넣기. 열 유형 자동 감지(헤더 키워드 → 값 패턴) + 열별 드롭다운(`제외 / 성명 / 주소 / 생년월일 / 전화번호 / 직접추가(기타)`). 서식·수식·병합·열 너비는 그대로, **값만** 치환.
- **가명 규칙**: 성명(자연 가명/연번형) · 주소(앞 행정구역 유지/연번형/가상) · 생년월일(연도만 유지/연번형/가상 날짜) · 전화번호(뒤자리 마스킹/가상 번호). 같은 원본 값은 시트·행·열이 달라도 항상 같은 가명(1:1).
- **동명이인 식별 (v1.1)**: `성명 + 보조열 복합 키`로 같은 이름 다른 사람 **분리** · `동명이인 의심` 배지·통계·배너 · `동명이인 의심만 보기` 필터 · **원클릭 권장 복합 키 전환**.
- **내려받기**: 가명 파일(`.xlsx`/`.csv`/`.tsv`/`.txt`) + 대응표 JSON(`*_대응표_대외비.json`, 본인 PC에만 보관).
- **② 원본 복원**: 대응표 JSON 불러오기(또는 `방금 만든 대응표 사용 (이 세션 메모리)`) → AI가 돌려준 결과 파일·텍스트 → 원본 복원 → 복원 파일 다운로드. 긴 가명 우선 + 숫자 경계(`인물01` vs `인물010`) 안전. **v1·v1.1 대응표 JSON 100% 하위 호환**.
- **v1.2-store 신규 — `💾 오프라인용 HTML 다운로드`**(상단 액션 바, 모바일 390px 첫 화면에 표시): 초기 로드 시점의 깨끗한 HTML 스냅샷(`SELF_HTML`)을 Blob + `<a download="pii-pseudonymizer.html">`로 저장. 버튼 아래 문구 **`PC 브라우저에서 열면 바로 저장되며 인터넷 없이 실행됩니다`** + 폰 WebView 팁 1줄.
- **v1.2-store 신규 — `✨ 가상 명단으로 체험하기`**(상단 액션 바 + 1단계 카드): **100% 가상 6행 명단**(성명·주소·생년월일·전화번호, `가상하람` 동명이인 3행) 원클릭 로드 → `동명이인 의심 3행` 경고·배지 3 → `성명 + 생년월일 복합 키로 바꾸기`(분리 1명·의심 0) → `🔁 가명 결과를 원본으로 복원해 보기` → ② 원본 복원 탭에서 원래 가상 명단과 **42/42칸 100% 일치**.

### 실측 규모 (2026-12-31 기준 · `downloads/pii-pseudonymizer-v1.2-store/pii-pseudonymizer.html`)
| 항목 | 값 |
|---|---:|
| 버전 | `1.2-store` (헤더 `h1`은 `성명·주소 가명 변환기 v1.2-store` · `<title>`은 `성명·주소 가명 변환기 · 복원기 — 외부 AI에 넘기기 전 가명 처리`) |
| `pii-pseudonymizer.html` | 3,420줄 · 157,408자 · 172,331 bytes (단일 파일) |
| `sha256` | `95f9688a3b6e92a006b304050fd6267f803ea5ddfadd9a373b64652083326735` |
| `prompt:` | 0건 (정적 0 + JS 동적 0) |
| 저장 키 | 0개 — `localStorage`·`sessionStorage`·`indexedDB`·쿠키 미사용 |
| 네트워크 | 외부 요청 0건 · CSP `default-src 'none'` · 외부 CDN/폰트/스크립트/API 0 |
| `<script>` | 1개 (인라인) |
| 외부 URL | OOXML XML 네임스페이스 3개(`www.w3.org/XML/1998/namespace`, `schemas.openxmlformats.org/officeDocument/2006/relationships`, `…/spreadsheetml/2006/main`)뿐 — 링크 0건 |
| 검증 (제작 측 보고) | v1.2-store 신규 `95/95` PASS · v1.1 회귀 E2E `124/124` PASS · 정밀 검증 `213/213` PASS (모두 v1.2-store HTML로 재실행) |
| 스토어 상태 | 미출시 — 2026-12-31 개인 미니앱 등록 · 스토어 초안 개설 거부(`from_received_file: true` · `code: received`) |

### 비목표 (Non-Goals)
- **서버·계정·자동 동기화 없음.** 외부 요청 0건, CSP `default-src 'none'`, `connect-src 'none'`. 파일은 브라우저 메모리에서만 처리.
- **브라우저 저장소 미사용.** `localStorage`·`sessionStorage`·`indexedDB`·쿠키 0건 — 탭을 닫으면 대응표가 사라진다. (`localStorage`라는 단어는 안내 문구 1곳에만 등장)
- **피클 write 경로 없음.** import batch 키 없음, `prompt:` 없음, `pickle_meta_doc` seed 없음.
- **실제 Microsoft Excel·한컴 한셀 열기 검증 미실시.** openpyxl 로드·모든 XML well-formed·엔트리·서식 보존·`zipfile.testzip()`까지 확인.
- **`.xls`(구형 엑셀)·암호 걸린 파일·ZIP64(4GB+) 미지원.** `.xlsx`로 저장 후 사용.
- **민감정보 미수집.** 앱이 입력 명단을 어디에도 저장·전송하지 않는다. 가상 체험 6행은 100% 가상 데이터다.
- **행별 수동 분리 UI 없음.** 보조 키 전환 + 빈칸 채워 재업로드 + 필터/배지로 행별 확인으로 안내한다.

---

## Storage Keys & Schema

### 공통 규칙
- 이 앱은 **브라우저 저장소를 쓰지 않는다.** 앱 코드에 `localStorage`·`sessionStorage`·`indexedDB`·`document.cookie` 호출 0건이며, 안내 문구에 `localStorage`라는 글자만 1곳 나온다.
- `storage_key_count: 0`, `storage_keys: []`. 스토어 시드(`example-content.json`) 파일을 두지 않는다.
- 표준 키 `pickle_meta_doc`도 **이 앱은 쓰지 않는다.** 앱 코드에 `pickle_meta_doc`·`specUrl` 문자열 0건. `store-meta.json` 초안의 `pickle_meta_doc` 필드는 문서 게시용 메타 데이터이며 앱은 그 파일을 읽지 않는다.

### 표준 키 (미적용)
| 키 | 형식 | 스키마 | 쓰기 규칙 |
|---|---|---|---|
| `pickle_meta_doc` | (앱에 없음) | `{"slug":"pii-pseudonymizer","ver":"1.2-store","specUrl":"https://alsrkdlqj.github.io/pickle-app-docs/s/pii-pseudonymizer.md"}` (초안 `store-meta.json`의 값) | **앱이 seed하지 않는다.** 이 앱의 어떤 코드도 `localStorage`를 쓰지 않는다 |

- 다른 스토어 앱과 달리 이 앱의 스토어 사본은 `state get`으로 `specUrl`을 얻을 수 없다. 설명서는 `docs_url`·`manifest.json`으로만 연결된다.
- 표준 스니펫(`snippet.html` — `? 설명`·`pickle-meta`·`pickle_meta_doc` seed·하단 정적 링크)은 **이 앱에 적용되지 않았다**.

### 앱 데이터 키 (성명·주소 가명 변환기)
| 키 패턴 | 예시 키 수 | 스키마 (JSON) | 비고 |
|---|---:|---|---|
| (없음) | 0 | — | 저장 키 0개 — 앱을 다시 열면 항상 빈 화면에서 시작한다 |

### 파일로 주고받는 데이터 (저장 키 아님 — 대응표 JSON)
대응표 JSON은 앱이 `*_대응표_대외비.json` 파일로 내려받고 사용자가 `② 원본 복원`에 다시 넣는 파일이다(브라우저 저장소와 무관).

```json
{
  "tool": "pii-pseudonymizer",
  "version": "1.1",
  "createdAt": "2026-12-31T10:03:16.000Z",
  "note": "대외비 — 실명·주소 등 원본이 들어 있습니다. 외부 AI에 올리지 말고 본인 PC에만 보관하세요.",
  "source": "sample_homonym.xlsx",
  "sourceKind": "xlsx",
  "options": { "name": "natural", "addr": "keep", "birth": "year", "phone": "mask" },
  "identityRule": {
    "mode": "composite",
    "keyTypes": ["birth"],
    "keyHeaders": ["생년월일"],
    "keys": [{ "type": "birth", "header": "생년월일", "label": null }]
  },
  "counts": { "name": 7, "addr": 5, "birth": 5, "phone": 6, "other": 0 },
  "total": 23,
  "entries": [
    { "type": "name", "original": "홍길동", "pseudonym": "노시성", "keyHint": "생년월일=1985-03-12" },
    { "type": "name", "original": "홍길동", "pseudonym": "조정라", "keyHint": "생년월일=1992-07-07" },
    { "type": "name", "original": "홍길동", "pseudonym": "백윤택", "keyHint": "생년월일=(빈칸)" },
    { "type": "birth", "original": "1985-03-12", "pseudonym": "1985-XX-XX" }
  ]
}
```

- `version`: 문자열 `"1.1"` (v1은 숫자 `1`). **대응표 스키마는 v1.1 그대로다 — v1.2-store에서 새로 바뀐 필드가 없다.**
- `identityRule`: `mode`(`"name"` | `"composite"`), `keyTypes`(보조 키 열 유형 배열, 예 `["birth"]`·`["none"]`), `keyHeaders`(보조 키 헤더 배열), `keys`(`{type, header, label}` 상세). `type: "none"`은 "제외(그대로) 열을 보조 키로 쓴 경우"(부서·사번 등).
- `entries[].keyHint`(선택, **성명 항목에만**): 사람을 묶은 보조 키 값의 참고 문자열 — `"생년월일=1985-03-12"`, 빈칸 `"생년월일=(빈칸)"`, 열 없음 `"생년월일=(열 없음)"`, 여러 키면 `"부서=총무팀 · 생년월일=1985-03-12"`. **복원에는 사용하지 않는다**(참고·감사용).
- **v1 대응표 JSON 하위 호환 100%**: `version: 1`이고 `identityRule`·`keyHint`가 없는 v1 대응표도 그대로 복원된다(`entries[].pseudonym/original`만 읽는다).

### 앱 내부 상수 (저장값 아님)
- `SELF_HTML`: 초기 로드 시점의 `'<!DOCTYPE html>\n' + document.documentElement.outerHTML` 스냅샷. `💾 오프라인용 HTML 다운로드`가 이 값을 `pii-pseudonymizer.html`로 저장한다.
- `DEMO_CSV`: 가상 체험용 100% 가상 6행(헤더 포함 7줄) — `가상하람` 3행(1·3·6번), `가상서린`·`가상도담`·`가상나리`, 주소 모두 `한빛구`, 전화 모두 `010-0000-000x`.

---

## prompt: Contracts

이 앱 본체에 **`prompt:` 링크는 0건**이다(`prompt_count: 0`). 정적 `<a href="prompt:...">` 0건, JS 동적 생성 0건, 정적 `<a>` 태그 자체가 0건이다(파일 저장용 blob 링크 1곳은 JS가 `a.href = url; a.download = filename`으로 만든다).

### 요약
| # | 위치·라벨 | 생성 | 본문 코드포인트 | `prompt:` 포함 | 하는 일 |
|---:|---|---|---:|---:|---|
| — | (없음) | — | 0 | 0 | 이 앱은 `prompt:` 계약이 없다 |

- 최대 0 코드포인트 · 외부 URL 0건 · `? 설명` 버튼 없음.

### 표준 스니펫 `? 설명` (미적용 · `snippet.html`)
| 라벨 | 원문(`prompt:` 제외) | 코드포인트 | `prompt:` 포함 | 하이퍼링크 |
|---|---|---:|---:|---|
| `? 설명` | `이 앱 설명서(pickle_meta_doc) 읽고 쉽게 설명해 줘` | 36 | 43 | 없음(외부 URL 0) |

- 이 1건은 이 앱에 붙이지 않았다. 붙이면 `prompt_count`가 0→1이 되고 `pickle_meta_doc` 키·외부 URL 1개가 추가된다(적용 시 아래 Operating Rules 11 참고).

### 피클 예약 작업 `scheduled-work.json`
- 없음. 이 앱은 예약 작업에 의존하지 않는다.

---

## Operating Rules

1. **`init()` 무쓰기 — 저장소 자체가 없다.** 앱은 `localStorage`·`sessionStorage`·`indexedDB`·쿠키를 읽지도 쓰지도 않는다. 시작 시 상태를 쓰는 코드가 0건이라 `init()` 무쓰기 예외(표준 스니펫 `pickle_meta_doc` seed)도 없다.
2. **오프라인 HTML 스냅샷.** `SELF_HTML`은 DOM 변경 전 초기 로드 시점의 깨끗한 HTML 스냅샷이다. `💾 오프라인용 HTML 다운로드`는 런타임 DOM·체험 데이터·토스트 상태가 섞이지 않은 `SELF_HTML`을 Blob + `<a download="pii-pseudonymizer.html">`로 저장한다. 버튼 바로 아래 문구 `PC 브라우저에서 열면 바로 저장되며 인터넷 없이 실행됩니다` + 폰 WebView 팁 1줄을 유지한다.
3. **가상 체험 데이터.** `DEMO_CSV`는 6행(헤더 포함 7줄) 100% 가상 데이터 — 성명 전부 `가상*`, 주소 전부 `한빛구`, 전화 전부 `010-0000-000x`, 동명이인 `가상하람` 3행. 주민번호·금액·이메일 패턴 0건. 실제 개인정보를 넣지 않는다.
4. **동명이인 식별 규칙 (v1.1).**
   - 복합 키(`identityRule.mode = "composite"`): `(성명, 보조값1, …)` 조합이 같으면 같은 가명, 다르면 다른 가명. 보조 키 후보는 성명 열을 뺀 모든 열(생년월일·전화번호·주소는 `추천`, `제외` 열도 가능), 1개 이상 자유 조합(AND).
   - `동명이인 의심` 판정: 성명 단독 모드 — 이름이 2행 이상 등장하고 그 행들의 생년월일·전화번호·주소 서명이 비어 있지 않은 값으로 2가지 이상이면 그 이름의 모든 행. 복합 키 모드 — 이름이 2행 이상 등장하는데 보조 키 중 하나라도 빈칸이거나 해당 시트에 보조 열이 없으면 그 행.
   - `분리 N명` = 복합 키 모드에서 같은 이름이 2개 이상의 가명을 받은 이름의 수.
   - 원클릭 권장 버튼: 성명 단독 + 의심 → `성명 + {열} 복합 키로 바꾸기`(의심 행을 가장 줄이는 열 1개, 동률이면 생년월일→전화번호→주소→기타/제외 순). 복합 키 + 의심 → 의심이 줄어드는 경우에만 `보조 키 '{열}' 추가하기`.
5. **대응표 JSON 규약.** `tool: "pii-pseudonymizer"`, `version: "1.1"`. `identityRule`·`keyHint` 추가. `keyHint`는 성명 항목에만. `entries[].pseudonym`은 전부 고유. v1(`version: 1`) 대응표도 그대로 복원한다.
6. **원본 복원 규칙.** 대응표의 모든 `pseudonym → original`을 길이 내림차순으로 묶어 한 번에 치환(긴 가명 우선). 숫자로 끝나거나 시작하는 가명은 숫자 경계(`(?!\d)`·`(?<!\d)`)를 확인한다. 같은 가명에 원본이 여럿인 항목(생년월일 "연도만 유지"의 `1985-XX-XX` 등)은 치환하지 않고 "원본이 여러 개" 경고로 표시한다. 동명이인 분리본은 각 가명이 유일한 `pseudonym → original`이므로 그대로 1:1 복원된다(복원은 `pseudonym → original`만 사용하며 `keyHint`·`identityRule`은 쓰지 않는다).
7. **XLSX 보존 범위.** 값만 치환한다 — 공유문자열(`<si>`의 첫 `<t>`), 인라인 문자열(`t="inlineStr"`), 수식 문자열 결과(`t="str"`), 날짜 serial 셀은 `inlineStr` 문자열로. 그 밖의 셀(숫자·수식 `<f>`·병합·열 너비·행 높이·틀 고정·조건부서식·`styles.xml`·테마·`workbook.xml`·`[Content_Types].xml` 등)은 원본 압축 바이트·CRC를 그대로 복사한다. ZIP64·암호화 파일은 오류 안내.
8. **CSV/TSV 인코딩.** UTF-8 BOM → UTF-16LE/BE → UTF-8(fatal) → 실패 시 EUC-KR/CP949. 구분자 자동 감지(탭/쉼표/세미콜론, `.tsv`는 탭). 결과 저장은 UTF-8 BOM + CRLF.
9. **CSP·정적 가드.** `Content-Security-Policy: default-src 'none'; style-src 'unsafe-inline'; script-src 'unsafe-inline'; img-src data: blob:; connect-src 'none'; font-src 'none'; media-src 'none'; object-src 'none'; frame-src 'none'; form-action 'none'; base-uri 'none'`. `<script>` 1개, `fetch(`·`XMLHttpRequest`·`WebSocket`·`sendBeacon`·`document.cookie` 0건, `alert`/`confirm`/`prompt()` 다이얼로그 0건, 외부 URL 0건(OOXML 네임스페이스 문자열 3개 제외).
10. **민감정보.** 앱은 입력 명단·대응표를 어디에도 저장·전송하지 않는다. 대응표 JSON에는 원본 실명·주소·`keyHint`가 들어 있으므로 외부 AI·공유 드라이브·메일에 올리지 말고 본인 PC에만 보관하라고 안내한다. 시험 데이터는 100% 가상 데이터만 쓴다.
11. **스니펫 미적용 · 적용 시 변경점.** 표준 스니펫(`? 설명` 36 코드포인트, `pickle-meta` JSON, `pickle_meta_doc` 1회 seed, 하단 정적 링크)은 이 앱에 붙이지 않았다. 붙이면 `pickle_meta_doc` 키 1개, `? 설명` prompt 1개(`prompt_count` 0→1), 하단 정적 `<a href="https://alsrkdlqj.github.io/pickle-app-docs/s/pii-pseudonymizer.md">` 외부 URL 1개가 추가되고, "외부 URL 0건·`localStorage` 미사용" 정적 검사에 각각 예외 1건을 명시해야 한다.
12. **빌드·문서 동기화.** `pii-pseudonymizer.html`이 바뀌면 이 문서 frontmatter의 `sha256`·`app_lines`·`app_chars`·`app_bytes`·`updated_at`와 `manifest.json`의 항목(`sha256` = 이 문서의 해시, `app_sha256`, `updated_at`, `status`)을 함께 갱신한다.

---

## Changelog

### v1.2-store — 2026-12-31 · 스토어 출시용 미니앱판
- 상단 액션 바 추가: **`💾 오프라인용 HTML 다운로드`**(초기 깨끗한 `SELF_HTML` 스냅샷 다운로드) + 첫 화면 안내 문구 + **`✨ 가상 명단으로 체험하기`**.
- **`✨ 가상 명단으로 체험하기`**: 100% 가상 6행 명단 로드 → `동명이인 의심 3행` 경고 → 원클릭 `성명 + 생년월일 복합 키로 바꾸기`(분리 1명·의심 0) → `🔁 가명 결과를 원본으로 복원해 보기` → 복원 42/42칸 100% 일치.
- 버전 표기 `v1.2-store`(헤더·배지·푸터). 대응표 JSON 스키마는 v1.1 그대로(`version: "1.1"`) — 새 저장 키 0개, `prompt:` 0건 유지.
- `store-meta.json` 스토어 메타 초안 추가(앱은 읽지 않음 · `pickle_meta_doc` 자동 쓰기 없음 · `localStorage` 여전히 미사용).
- 검증: v1.2-store 신규 `95/95` PASS · v1.1 회귀 E2E `124/124` PASS · 정밀 검증 `213/213` PASS · 콘솔·페이지 에러 0 · 외부 네트워크 요청 0건.

### v1.1 — 2026-12-31 · 동명이인 식별(복합 키)
- `성명 + 보조열 복합 키`로 같은 이름 다른 사람 분리 · `동명이인 의심` 배지·통계·배너·필터 · 원클릭 권장 복합 키 전환 버튼.
- 대응표 JSON에 `identityRule`·`keyHint` 추가(`version: "1.1"`), v1 대응표 100% 하위 호환.
- 검증: Playwright `file://` E2E `124/124` PASS · 정밀 검증 `213/213` PASS.

### v1 — 2026-12-31 · 최초 버전
- `.xlsx`(순수 JS ZIP + DOMParser) · `.csv` · `.tsv` · 텍스트 붙여넣기 가명 변환, 대응표 JSON 기반 원본 복원, 단일 HTML 오프라인 도구(CSP `default-src 'none'`, 저장소 미사용).
- 검증: Playwright `file://` E2E `66/66` PASS · 정밀 검증 `166/166` PASS.

### 이 문서
- 2026-12-31 — 최초 작성 (`pickle-app-doc/1` · GitHub Pages 게시 · `store_status: draft` · 스토어 초안 개설 거부 `code: received`)
