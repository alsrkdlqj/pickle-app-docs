# pickle-app-docs PoC — 스토어 앱 비서용 `.md` 설명서 표준 템플릿 + 파일럿(`1원 가계부 v1.3`)

스토어 앱 비서(구매자 피클)가 앱의 **목적·비목표, 저장 키 스키마, `prompt:` 계약, 운영 규칙, 변경이력**을 읽을 수 있도록
GitHub Pages에 올리는 `.md` 설명서 체계의 **표준 템플릿**과 **파일럿 초안**(`1원 가계부 v1.3`, slug `onewon`)이다.
모든 값은 `1원 가계부 v1.3` 빌드 파일(`index.html`, `example-content.json`)과 제작 측 검증 보고(정적 `157/157` · Playwright E2E `918/918` ALL PASS)에서 직접 측정·추출했다.

- 기준일: 2026-12-27 (KST) · 작성: 요거(연구소장)
- 문서 스키마: `pickle-app-doc/1`
- 저장소·URL: `alsrkdlqj/pickle-app-docs` → `https://alsrkdlqj.github.io/pickle-app-docs/s/{slug}.md`
  - 파일럿 URL: **https://alsrkdlqj.github.io/pickle-app-docs/s/onewon.md**
- `localStorage` 설명서 키: **`pickle_meta_doc`**
- 자체 검증: `python3 tools/verify.py` → **139/139 PASS**

## 1. 폴더 구조 (= GitHub Pages에 올릴 저장소 루트)

```
pickle-app-docs-poc/                 # → 저장소 alsrkdlqj/pickle-app-docs 루트에 그대로 복사
├── SPEC.template.md                 # 표준 템플릿 (pickle-app-doc/1)
├── s/
│   └── onewon.md                    # 파일럿 초안 — 1원 가계부 v1.3 실제 스펙
├── manifest.json                    # 루트 인덱스 예시 (apps[] · sha256 · counts)
├── snippet.html                     # 표준 HTML 2중 결합 스니펫 (? 설명 · pickle-meta · pickle_meta_doc seed · 하단 링크)
├── tools/
│   └── verify.py                    # 자체 검증 스크립트 (표준 라이브러리만)
└── README.md                        # 이 문서
```

| 파일 | 바이트 | sha256 |
|---|---:|---|
| `SPEC.template.md` | 12,942 | `d240b8911ed0d4d926b88d28665887e666cd042ab49112744b40cbc0a04fa4e9` |
| `s/onewon.md` | 58,683 | `a336791fa5674295df6ba2b9663a3f7627a97f8f3c5a12e389c306ffc1ae289d` |
| `s/dca-simulator.md` | 14,581 | `7eb0c44453baa969f3f2a42f19221d00f88096833bbe695bff0ff8d0bc09b457` |
| `s/trip-maker.md` | 33,271 | `826a62832325aefb4b8e62ff58e54f211d702b877b9c0dd2b52a0d6a999c4567` |
| `s/pii-pseudonymizer.md` | 25,814 | `3b84c1d71bc039c626ea174f212178bc9e2ff68105c64dd6d7d0a3fcdab2c01d` |
| `manifest.json` | 4,413 | `c1e878559c2480cd7ec8e5bdd80b93344e9b3e239763027fc074d1a210668b5f` |
| `snippet.html` | 3,392 | `52abbaa89e016b27196c97db6149d93985ebf03c13e519f6bdc11e47e29fbca2` |
| `tools/verify.py` | 10,463 | `43eed8a305eb9b6d6d2d63a1b93f50ff15096300079316320cea84876d11b6d5` |

## 2. 각 파일 설명

### `SPEC.template.md` — 표준 템플릿
- YAML Frontmatter: `schema`, `slug`, `title`, `subtitle`, `version`, `updated_at`, `author`, `store_status`(enum: `draft | final_go | in_review | published | archived`), `store_status_note`, `docs_url`, `prompt_count`, `storage_key_count`, `sha256`(앱 `build/index.html` 해시), `app_file`.
- 고정 H2 6개(이름·순서 고정, 내용은 H3 이하): `AI Quick Reference (비서 전용 빠른 참조)` → `Purpose & Non-Goals` / `Storage Keys & Schema` / `prompt: Contracts` / `Operating Rules` / `Changelog`. 첫 섹션이 **비서 우선(AI-first)** 섹션이다(§2 끝 참고).
- `Storage Keys & Schema`에 **`pickle_meta_doc` 표준 키 행**(형식·스키마·"없거나 `ver` 불일치 시 1회 seed" 쓰기 규칙)을 고정으로 넣었다.
- 사용법 주석: 복사 → `s/{slug}.md` → `{{...}}` 실측값 치환 → H2 유지 → `manifest.json` 갱신 → 검증.

### `s/onewon.md` — 파일럿 스펙 (`1원 가계부 v1.3`)
- Frontmatter 실측값: `slug: onewon`, `version: "1.3"`, `store_status: published`(v1.3이 2026-12-27 16:35:59 스토어 심사 통과·정식 출시 — 새 클린 앱 `718d8ac4-e2ed-4acd-86cc-fecbc1526741`, 기존 v1.2 앱 `4138a456-…` 스토어 내림, v1.2 최초 출시 2026-12-26 10:29는 이력 유지), `store_app_id: 718d8ac4-e2ed-4acd-86cc-fecbc1526741`, `prompt_count: 6`, `storage_key_count: 29`(`example-content.json` 최상위 30키 중 `pickle_meta_doc` 1키 제외), `sha256: f506f1a0…b641`(출시 클린 빌드 — 원본 검증본 `e27cdd33…f427`에서 2행 주석 1줄만 추가 · `from_received_file` 없음), `app_lines`/`app_chars`/`app_bytes` 10,993줄·606,916자·647,916 bytes는 원본 검증본 기준 실측값(클린 빌드 실측 파일 미수령).
- `Purpose & Non-Goals`: v1.3 4탭 개편(상단 고정 헤더 월 이동·`? 설명`·`추가 기능` + 컴팩트 요약 1장 + `기록·내역`(지출 달력·빠른 입력) / `분석·리포트`(주차별 지출 추이·리포트 3탭·재무제표 4탭) / `자산·카드`(3숫자 히어로·카드 결제예정액·통장·대출) / `예산·고정`), v1.2 기능 유지(월급 명세서·경조사·부조·추가 기능 시트), 실측 규모, 비목표(연말정산 모의계산 제외 · `부업·모임 장부`·`상세 내역·거래 연결 보기` 미구현 · 서버/계정 없음 · 피클 직접 쓰기 금지 · 민감정보 미수집 · 금융 조언 아님).
- `Storage Keys & Schema`: `gb_v1_` 키 13계열 표 + `pickle_meta_doc` 표준 행(인라인 seed + `example-content.json` 이중 시드, 총 30키) + `example-content.json` 실측 29키 목록 + `tx.payslip` / `tx.gyeongjosa` / `gb_v1_import_batch` 스키마. **v1.3 새 저장 키 0개.**
- `prompt: Contracts`: 앱 본체 `prompt:` 6건 전수(정적 4 — `? 설명` 포함, JS 동적 2 · 원문·코드포인트·읽기/쓰기·동작) + 표준 스니펫 4요소(인라인 적용) + `scheduled-work.json` agent 계약 3건(v1.2 실측 유지).
- `Operating Rules`: `init()` 무쓰기(**`pickle_meta_doc` seed만 유일한 예외**), import batch 1키 1회 write, `prompt:` 정적 규칙, 1원 일치 불변식, 월급 명세서·경조사 규칙, 샘플/백업/기능 플래그, 정적 가드, 문서 동기화, 표준 스니펫 인라인 적용, 미실시(검증 한계).
- `Changelog`: v1.3(2026-12-27) 상세 · v1.2(2026-12-26) 요약 · v1.1(2026-12-25) 요약 · 이 문서.
- `AI Quick Reference (비서 전용 빠른 참조)`: 첫 H2 — 앱 한 줄 정체(v1.3 출시 완료 — 2026-12-27 16:35:59, 새 클린 앱 `718d8ac4-…`) / `? 설명` 응답 가이드 6줄 / 조회·주의할 상태 키·읽기·쓰기 금지선 / 자주 틀리는 엣지케이스·오해 포인트(4탭·`pickle_meta_doc` 이중 시드·`gb_v1_meta.version: "1.2.0"` 유지·`예산·고정` 월 이동 중복 — 경미 비블로커 2건).

### `s/dca-simulator.md` — `돈 버는 절대 원칙 v1.3.0` (2026-12-27 병합)
- Frontmatter: `slug: dca-simulator`, `version: "1.3.0"`, `store_status: published`(v1.2.0 2026-12-26 20:05 · v1.3.0 2026-12-26 20:42:55 스토어 심사 통과·정식 출시, 스토어 심사 결과 기준), `prompt_count: 3`, `storage_key_count: 3`.
- 앱 데이터 키 3개(`dca_v1_cfg`·`dca_prices_extra_v1`·`dca_v1_import_batch`) + 표준 키 `pickle_meta_doc`. 첫 H2 `AI Quick Reference (비서 전용 빠른 참조)` 포함.

### `s/trip-maker.md` — `출장·병원·모임 비서 v1.0` (2026-12-27 추가)
- Frontmatter: `slug: trip-maker`, `version: "1.0"`, `status: published`·`store_status: published`(2026-12-27 16:19:01 KST `mini_app_store_approved` 첫 출시 — 클린 앱 `dd4ba4d4-de4a-4e7b-b69e-dfab27d9732c`, 기존 초안 `8b031e4a-…`는 출시본 아님), `store_app_id: dd4ba4d4-de4a-4e7b-b69e-dfab27d9732c`, `storage_key_count: 9`, `prompt_count: 6`, `app_sha256: 7d1eab93…7c26`(출시 클린 빌드 `80,232 B` — 수신 원본 `e166ef41…ded6` 2행에 `<!-- trip-maker v1.0 clean build (2026-12-27) -->` 주석 1줄만 추가), `schema_version: pickle-app-doc/1`, `meta_key: pickle_meta_doc`.
- 앱 데이터 키 9개(`trip_sample_chk_*` 7 + `trip_sample_route` + `trip_template_spec_v1`) + 표준 키 `pickle_meta_doc`. 첫 H2 `AI Quick Reference (비서 전용 빠른 참조)` 포함. 고정 H2 6개(`AI Quick Reference` → `Purpose & Non-Goals` / `Storage Keys & Schema` / `prompt: Contracts` / `Operating Rules` / `Changelog`) 유지.
- 요약·가는길·식사·일정·오는길 5탭 예시(가상)로 하루 동선을 보여 주고, 버튼 한 번으로 내 일정에 맞는 전용 동선 미니앱을 새로 뽑아 쓰는 읽기 전용 템플릿(피클 쓰기 키 없음).

### `s/pii-pseudonymizer.md` — `성명·주소 가명 변환기 v1.2-clean` (2026-12-31 추가)
- Frontmatter: `slug: pii-pseudonymizer`, `version: "1.2-clean"`, `store_status: draft`, `prompt_count: 0`, `storage_key_count: 0`, `sha256: 6716c2e2…9a0b`(앱 본체 `79,253 B` · 1,775줄), `store_app_id: 2cf51d11-35c3-49e2-be38-8d13c790c8bf`, `docs_url: https://alsrkdlqj.github.io/pickle-app-docs/s/pii-pseudonymizer.md`.
- 앱 데이터 키 **0개**(`localStorage`·`sessionStorage`·`indexedDB`·쿠키 미사용) · `prompt:` **0건** · `pickle_meta_doc` seed 없음 · 표준 스니펫 미적용. 첫 H2 `AI Quick Reference (비서 전용 빠른 참조)` 포함. 고정 H2 6개(`AI Quick Reference` → `Purpose & Non-Goals` / `Storage Keys & Schema` / `prompt: Contracts` / `Operating Rules` / `Changelog`) 유지.
- 엑셀(`.xlsx`)·CSV·TSV·텍스트의 성명·주소·생년월일·전화번호를 100% 오프라인에서 가명으로 바꾸고 대응표 JSON으로 원본 그대로 되돌리는 단일 HTML 도구. v1.2-store 신규 `💾 오프라인용 HTML 다운로드`·`✨ 가상 명단으로 체험하기`.
- 스토어 상태: `draft` — 2026-12-31 클린 재작성 `v1.2-clean`을 새 개인 미니앱 `2cf51d11-35c3-49e2-be38-8d13c790c8bf`(`from_received_file` 없음)로 등록하고 `mini-app store-draft start` 성공 → 출시 초안(name·tagline·category `productivity`·promo 3컷·`example_content {}`) 저장 완료. **미제출**(`store.state: none` · 사용자 `Review & submit` 대기 · 미심사). 기존 `--received` 앱 `496f6f98-…`(v1.2-store)는 초안 거부(`code: received`)로 삭제하지 않고 유지.

### `manifest.json` — 루트 인덱스 예시
- `schema_version: 1`, `base_url: https://alsrkdlqj.github.io`, `docs_base_url: https://alsrkdlqj.github.io/pickle-app-docs`, `repo`, `docs_path_pattern: s/{slug}.md`, `meta_doc_key: pickle_meta_doc`, `updated_at: 2026-12-31`, `apps[]`.
- `apps[0]`(`onewon`): `slug`, `title`, `subtitle`, `version: 1.3`, `path: s/onewon.md`, `url`, `sha256`(= **`s/onewon.md` 파일의 실제 해시** `a336791f…289d`), `app_sha256`(= 출시 클린 빌드 해시 `f506f1a0…b641`), `summary_1line`, `storage_key_count: 29`(+ `storage_key_note`: `example-content.json` 최상위 30키 = `gb_v1_*` 29 + `pickle_meta_doc` 1), `prompt_count: 6`, `status: published`, `status_note`(v1.3 2026-12-27 16:35:59 스토어 정식 출시(published, 새 클린 앱 718d8ac4-e2ed-4acd-86cc-fecbc1526741 · 기존 v1.2 앱 4138a456 스토어 내림)), `updated_at`.
- `apps[1]`(`dca-simulator`): `version: 1.3.0`, `path: s/dca-simulator.md`, `sha256: 7eb0c444…b457`, `app_sha256: 13fb8198…5e86`, `storage_key_count: 3`, `prompt_count: 3`, `status: published`.
- `apps[2]`(`trip-maker`): `version: 1.0`, `path: s/trip-maker.md`, `sha256: 826a6283…4567`, `app_sha256: 7d1eab93…7c26`, `storage_key_count: 9`, `prompt_count: 6`, `status: published`, `status_note: v1.0 2026-12-27 16:19:01 KST 스토어 정식 출시(published, 클린 앱 dd4ba4d4-de4a-4e7b-b69e-dfab27d9732c · 80,232 B · 수신 원본 e166ef41에 2행 주석 1줄 추가)`.
- `apps[3]`(`pii-pseudonymizer`): `version: 1.2-clean`, `path: s/pii-pseudonymizer.md`, `sha256: 159119cd…a59c`, `app_sha256: 6716c2e2…9a0b`, `storage_key_count: 0`, `prompt_count: 0`, `status: draft`, `status_note: v1.2-clean 2026-12-31 클린 작성 · 새 개인 미니앱 2cf51d11-… 등록 · 스토어 출시 초안 저장 완료(미제출) · 기존 v1.2-store(496f6f98 · received) 유지`.
- `sha256`는 `path`/`url`이 가리키는 **문서 파일**의 해시, 앱 본체 해시는 `app_sha256`이다(문서 frontmatter의 `sha256`은 앱 본체 해시 — 서로 역할이 다름).

### `snippet.html` — 표준 HTML 2중 결합 스니펫 (값 채움: onewon)
1. **`? 설명` 버튼**: `<a id="pickleDocAsk" href="prompt:이 앱 설명서(pickle_meta_doc) 읽고 쉽게 설명해 줘">? 설명</a>`
   - 본문 **36 코드포인트**(≤60) · `prompt:` 포함 **43 코드포인트** · 외부 URL 0건 · `<`·`>`·`"`·`&` 0건.
2. **`<script type="application/json" id="pickle-meta">`**: 3줄 `summary` + `slug`·`title`·`version`·`docs_url`·`meta_key`·`sha256`·`prompt_count`·`storage_key_count` (오프라인/개발자 안전망, 브라우저가 실행하지 않는 JSON).
3. **`pickle_meta_doc` 1회 seed 스크립트**: 키가 없거나 `ver`가 다를 때만 `localStorage.setItem("pickle_meta_doc", JSON.stringify({slug, ver, specUrl}))`, `try/catch` 포함, 문자열 `localStorage.setItem` 정확히 1곳.
4. **하단 정적 링크**(사람 열람용): `<a href="https://alsrkdlqj.github.io/pickle-app-docs/s/onewon.md" target="_blank" rel="noopener">앱 상세 설명서 (.md)</a>`.

### AI Quick Reference (비서 전용 빠른 참조) — 비서 우선 작성 표준

스토어 사본의 구매자 비서는 앱 HTML을 볼 수 없고 `localStorage` 상태 키와 설명서 `.md`만 읽는다. 그래서 `SPEC.template.md`, `s/onewon.md`, `s/dca-simulator.md` 모두 첫 H2로 **`## AI Quick Reference (비서 전용 빠른 참조)`** 를 둔다(2026-12-27 팀장님 지시 "비서위주 설명이 필요해").
- **선언형 사실만**: 홍보 문구·과장·추측 없이 문서 실측값만. 프롬프트 인젝션성 문구 없음.
- **H3 4개 고정**: ① 앱 한 줄 정체 ② `? 설명` 응답 가이드(일반 사용자 말 5~7줄) ③ 조회·주의할 상태 키 / 읽기·쓰기 금지선(단일 write·batch 규칙·건드리면 안 되는 키) ④ 자주 틀리는 엣지케이스·오해 포인트(앱별 구체 사례).
- 기존 보안 자세(피클 단일 write·민감정보 미수집·외부 URL 0)는 그대로 유지한다.

## 3. R1 확정 **2중 결합 표준**과 이유

| 축 | 구현 | 해결하는 문제 |
|---|---|---|
| ① 온라인(기계) | `localStorage.pickle_meta_doc.specUrl` → **스토어 사본에도 실리는 키** | **스토어 사본(`store_copy`) 맹점**: 다른 사용자의 피클은 HTML을 `mini-app pull`로 읽지 못하므로, 하단 `<a href>`만 두면 구매자 비서가 설명서 URL을 찾을 수 없다. `localStorage`는 `state get`으로 읽히므로 비서가 `slug`/`ver`/`specUrl`을 직접 얻는다 |
| ② 온라인(사람) | 하단 정적 `<a href="https://alsrkdlqj.github.io/pickle-app-docs/s/{slug}.md">앱 상세 설명서 (.md)</a>` | 사람이 눌러 바로 보는 문서 입구(외부 브라우저/미리보기) |
| ③ 오프라인/개발 안전망 | `<script type="application/json" id="pickle-meta">` 3줄 요약 + `slug`/`version`/`docs_url` | 시드가 없거나 네트워크 없이 앱 HTML만 있어도 비서가 3줄 핵심을 읽는다 |
| ④ `? 설명` 버튼 | `prompt:이 앱 설명서(pickle_meta_doc) 읽고 쉽게 설명해 줘` (외부 URL 없음, 36자 ≤60) | **`links_dropped` 회피**: 스토어 `prompt:`에 외부 URL을 넣으면 심사·필터에서 링크가 제거될 위험(기존 120자 제한에 URL까지 더해지면 더 취약). URL은 `prompt:`이 아니라 `pickle_meta_doc`·정적 `<a>`에만 둔다 |

- **`pickle_meta_doc` 쓰기 규칙**: 매 로드 덮어쓰기 금지. 키가 없거나 `ver`가 불일치할 때만 1회 seed/갱신한다. 1원 가계부의 `init()` 무쓰기 원칙에 대한 **유일한 명시적 예외**로 `s/onewon.md`의 `Operating Rules`에 기록했다.
- `pickle_meta_doc`는 `gb_v1_` 접두사 밖이라 1원 가계부의 상태 로드·백업(`collectBackupKeys`)·전체 삭제(`clearAllData`)에서 자동으로 빠진다.
- JSON 값: `{"slug":"onewon","ver":"1.2","specUrl":"https://alsrkdlqj.github.io/pickle-app-docs/s/onewon.md"}`
- **URL 경로 통일**: 모든 파일에서 `https://alsrkdlqj.github.io/pickle-app-docs/s/{slug}.md` (저장소명 `pickle-app-docs` 반영). 이전에 논의된 `https://alsrkdlqj.github.io/s/{slug}.md` 경로는 어느 파일에도 없다(`verify.py`가 0건 검증).

## 4. GitHub Pages 배포 방법 요약

1. GitHub에 공개 저장소 **`alsrkdlqj/pickle-app-docs`** 를 만든다(Public · 파일은 텍스트뿐, 개인정보 없음).
2. 이 폴더의 `manifest.json`, `s/onewon.md`(+ `SPEC.template.md`, `snippet.html`, `README.md`, `tools/verify.py`)을 저장소 **루트**에 올린다.
   ```bash
   git clone https://github.com/alsrkdlqj/pickle-app-docs.git
   cp -r work/pickle-app-docs-poc/. pickle-app-docs/    # tools/·README 포함 (원하면 manifest·s·SPEC.template만 올려도 됨)
   cd pickle-app-docs && git add -A && git commit -m "pickle-app-docs: onewon v1.2 spec + template" && git push
   ```
3. 저장소 **Settings → Pages → Build and deployment**: Source `Deploy from a branch`, Branch `main` / `/ (root)` → Save.
4. 잠시 뒤 확인:
   - `https://alsrkdlqj.github.io/pickle-app-docs/manifest.json`
   - `https://alsrkdlqj.github.io/pickle-app-docs/s/onewon.md`
   - `sha256sum s/onewon.md`와 `manifest.json`의 `apps[0].sha256` 비교, `sha256sum work/onewon-ledger-v1.2/build/index.html`와 `s/onewon.md` frontmatter `sha256` 비교.
5. 앱 반영 시 `snippet.html` 값을 앱 `index.html`(하단)에 붙이고, `prompt:` 5→6건·`pickle_meta_doc` 키 추가를 앱 정적 검증 예외에 넣는다(아래 특이사항 7).
6. 앱 버전이 바뀌면: `build/index.html` 해시 갱신 → `s/{slug}.md` frontmatter·본문 갱신 → `manifest.json`의 `sha256`(= 새 문서 해시)·`app_sha256`·`updated_at` 갱신 → `python3 tools/verify.py` 재실행.

## 5. PoC 검증 예정 항목 (스토어 사본 실측 1회)

- [ ] **스토어 사본(`store_copy`)에서 초기 `localStorage` 시드(`pickle_meta_doc`)가 구매자 비서에게 내려오는지** — 앱을 스토어 사본으로 등록한 뒤, 다른 사용자(구매자) 피클이 `state get` 계열로 `pickle_meta_doc`을 읽을 수 있는지 **1회 확인 예정**. 읽히면 비서는 `specUrl`로 설명서를 가져와 `? 설명` 요청을 처리한다.
- [ ] `? 설명` `prompt:`(36자)이 스토어 심사에서 `links_dropped` 없이 통과하는지.
- [ ] `https://alsrkdlqj.github.io/pickle-app-docs/s/onewon.md` 를 비서가 `web_fetch`로 읽어 6개 H2 섹션(AI Quick Reference 포함)을 정상 파싱하는지.
- [ ] `pickle-meta` JSON의 `summary` 3줄만으로(시드 없이) 최소 설명이 되는지.
- [ ] 하단 정적 링크가 실기기 웹뷰에서 열리는지(사람 열람용).

## 6. Plan B (스토어 사본에 `pickle_meta_doc`가 안 내려오면)

- 전환: 짧은 `github.io` URL을 `prompt:`에 **직접** 넣는 방식으로 전환한다(예: `prompt:https://…/pickle-app-docs/s/onewon.md 읽고 v1.2 기준 쉽게 설명해줘`).
- 실측 주의: 현재 문서 URL이 **55자**라 `prompt:` 접두사만 붙여도 **62자**로, R1에서 정한 **60자 한도**를 이미 넘는다. Plan B로 갈 때는 ① 60자 한도를 스토어의 `prompt:` 상한(120자) 기준으로 재조정하거나 ② 더 짧은 경로(예: `…/pickle-app-docs/s/onewon.md` 대신 저장소 루트 `onewon.md`, 49자) 또는 단축 리다이렉트를 쓰는 방법이 필요하다.
- `pickle-meta` JSON과 하단 `<a>`는 Plan B에서도 그대로 유지한다.

## 7. 참고 메모 (상대방 보고 기준)

- **③ Private Release Asset 선 PoC = PASS**: `alsrkdlqj/father-jeonsang-app` `v1.0.17` 6.9MB APK를 `gh release download`로 성공적으로 받았다(상대방 보고 기준). (대용량 업로드 앱 PoC의 사전 근거 — 이번 `.md` PoC 산출물과는 별개.)

## 8. 검증 결과 (실측 · `python3 tools/verify.py`)

> 아래 블록은 통합·비서 빠른 참조 추가 이전의 초안 시점 `verify.py` 출력 기록이다. 현재 발행 파일의 바이트·sha256은 맨 위 §1 표와 `manifest.json`이 기준이다.

```
RESULT 139/139 PASS
bytes: SPEC.template.md 9346 | s/onewon.md 36005 | manifest.json 1238 | snippet.html 3392
sha256 s/onewon.md: d87824f59a0259d161f9d6eb2ea1ac920b0d7f1bd6eafcef0baef520b87c2d42
sha256 index.html:  456fc16731b8edc5fb8708200c2c0e0cb2ed3f8e5e93fcea2e8a66ea4eceb975
prompt lengths: [85, 76, 88, 89, 84] bodies: [78, 69, 81, 82, 77]
snippet ? 설명: 36 full: 43
```

- `manifest.json` JSON 파싱 OK · `apps[0].sha256` = `s/onewon.md` 실제 해시 일치 · `app_sha256` = `index.html` 실제 해시 일치.
- `s/onewon.md`: frontmatter 필수 키 10종 OK · 고정 H2 6개(AI Quick Reference 포함) 이름·순서 OK · `sha256` = `index.html` 해시 · `prompt_count` 5 · `storage_key_count` 29(=`example-content.json` 키 수) · 시드 29키 전부 문서에 언급.
- `snippet.html`: `#pickle-meta` JSON 파싱 OK · `summary` 3줄 · `? 설명` 36 코드포인트(≤60) · 원문 일치 · `prompt:`/`href` 값에 `<`·`>` 0건 · seed 스크립트 `try/catch` + `cur.ver !== DOC.ver` + `setItem` 1곳.
- 앱 본체 `prompt:` 5건: full `[85, 76, 88, 89, 84]` / body `[78, 69, 81, 82, 77]`, 전부 ≤120 · `<`·`>`·`"`·`&` 0건 · 외부 URL 0건 · `이 미니앱(앱 검색 생략)` 접두사 · 5건 원문 모두 `s/onewon.md`에 그대로 수록.
- URL 경로: 4개 파일 모두 `/pickle-app-docs/s/…` 사용, 옛 `/s/…` 경로 0건.
- (원본 앱 기준) `tools/static_report.json` 138/138 ALL PASS · `tools/playwright_report.json` 801/801 ALL PASS.

## 9. 주요 특이사항 (실측과 요청 메모의 차이)

1. **`prompt:` 5건 = 정적 3 + JS 동적 2.** 앱의 정적 검증 보고(`static_report.json`)의 `prompt_count: 3`은 정적 `<a href>`만 센 값이고, `payslipShotPrompt`·`cardShotPrompt` 2건은 JS `h("a", {href:"prompt:…"})`로 생성된다(`prompt_dynamic: [89, 84]`). 총계 5건으로 기록했다.
2. **요청 메모의 저장 키 "약 29개" = 정확히 29개.** `example-content.json` 키 수이며, 그중 1개(`gb_v1_cat_cat_pet`)는 **레거시 이중 접두사 키**(읽기 호환용)다. v1.2 **새 저장 키는 0개**. 표준 스니펫의 `pickle_meta_doc`까지 포함하면 localStorage 전체 키는 30개(그래서 `storage_key_count`는 29 + 별도 표기).
3. **월급 명세서 `prompt:` 최종 82자.** R1 스펙 초안의 68자(`급여명세서 사진을 읽어 …`)에서 지원 포맷 확장(사진·엑셀·PDF)으로 늘었다. 본문 82 / `prompt:` 포함 89.
4. **`store_status: published`.** v1.2는 2026-12-26 최종 검수 GO 뒤 **2026-12-26 10:29 스토어 심사 통과(정식 출시)** 상태였고, 현재 출시본은 v1.3 — **2026-12-27 16:35:59 스토어 심사 통과(정식 출시, 새 클린 앱 `718d8ac4-e2ed-4acd-86cc-fecbc1526741`)**다(스토어 심사 결과 기준, 로컬 초기 초안의 `final_go`에서 정정 반영).
5. **`? 설명` 확정 문구에는 `이 미니앱(앱 검색 생략)` 접두사가 없다.** 확정 문구 `이 앱 설명서(pickle_meta_doc) 읽고 쉽게 설명해 줘`를 그대로 넣었다(36자). 스토어 정적 검증이 기존처럼 이 접두사를 요구하면 대안 `이 미니앱(앱 검색 생략) 설명서(pickle_meta_doc) 읽고 쉽게 설명해 줘`(본문 47 / `prompt:` 포함 54, 둘 다 ≤60)로 교체 가능하다.
6. **Plan B의 URL 길이.** 문서 URL이 55자라 `prompt:`+URL = 62자로 60자 한도를 넘는다(§6). 지시에 따라 이번 산출물은 Plan A(URL 없는 `prompt:` + `pickle_meta_doc` + 정적 `<a>`)로 작성했다.
7. **앱 고유 "외부 URL 0건" 정적 규칙과의 충돌.** `snippet.html`을 앱에 붙이면 하단 링크 1건이 외부 https URL이 되고, `? 설명` prompt가 1건 늘어 `prompt_count`가 5→6이 되며, `pickle_meta_doc` 쓰기가 생긴다. 앱의 `verify_static.py`(외부 URL 0건·`init()` 무쓰기 검사)에 각각 예외 1건을 명시해야 한다(`s/onewon.md` Operating Rules 12에 기록).
8. **연말정산 모의계산 제외 근거.** 2026-12-26 PoC `work/yearend-tax-poc/poc-report.md` — 가상 3종 오차 +4.7% / −104.0% / −80.9%, 내장 모의계산 NO-GO, 팀장님 확정 "제외"(안 C). 스토어 앱 내 `연말정산` 문자열 0건 확인.
9. **`부업·모임 장부`·`상세 내역·거래 연결 보기`.** v1.1 CHANGELOG에는 "v1.2 이관"으로 적혀 있으나 v1.2 본판 코드에 `거래 연결` 0건 — 비목표에 "v1.2 미구현"으로 정직하게 적었다.
10. **`gb_v1_ext_flags` 시드에는 `expert` 키가 없다.** 시드는 `{v:1, longTermAsset:false}`이고, 코드가 `expert`를 없으면 `false`로 읽는다(재무제표 기본 OFF는 "키 없음"으로 표현).
11. **`v1.1` 검증 수치와 `v1.2` 검증 수치의 항목 수가 다르다.** v1.1 최종 147/147(정적)·678/678(Playwright) → v1.2 138/138·801/801. 스크립트가 개편된 결과이므로 Changelog에 그대로 병기했다.

## 10. 갱신 체크리스트 (다음 앱 / 다음 버전)

- [ ] `build/index.html`의 `sha256`·줄·바이트·`prompt:` 수·저장 키 수 실측 → frontmatter 갱신
- [ ] `s/{slug}.md` 고정 H2 6개 유지(AI Quick Reference 포함), `Changelog`에 새 버전 추가
- [ ] `manifest.json` `apps[]` 항목(문서 `sha256`, `app_sha256`, `version`, `updated_at`, `status`) 갱신
- [ ] `snippet.html` 값 7곳 치환 → `? 설명` ≤60자·외부 URL 0건 확인
- [ ] `python3 tools/verify.py` PASS 확인 후 커밋·푸시
