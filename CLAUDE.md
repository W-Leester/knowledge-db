# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 개요

개인 지식 베이스: 공부한 내용을 자립적(self-contained) 인터랙티브 HTML 문서로 정리하고, PWA로 폰에서 열람한다.

- **배포**: GitHub Pages — https://w-leester.github.io/knowledge-db/ (`main` 브랜치 root, push = 배포)
- **빌드 없음**: 번들러·프레임워크·서버 코드 금지. 푸시한 파일이 곧 서비스다.
- **외부 CDN 의존 금지** (NFR-02): 폰트 포함 모든 자원은 로컬. 폰트는 `assets/fonts/` + `assets/fonts.css`.
- 콘텐츠·문서·커밋 메시지는 한국어.
- **상세 절차·템플릿·검증 레시피는 `planning/docs/06_문서저작_가이드.md`** — 새 문서를 만들거나 저장소를 옮긴 새 세션이라면 먼저 읽는다. 이 파일은 그 요약이다.

## 독자와 선호 (대화로 굳어진 것 — 자세한 것은 가이드 §1)

- 독자는 저장소 주인 한 사람: 바이브코딩으로 앱을 만들고, 윈도우만 쓰다 맥으로 넘어왔으며, 차량 ECU·로컬 LLM·에이전트에 관심. 장비 예시는 M5 Max 128GB 맥북 · 맥미니 16GB · 9950X3D 윈도우 PC. 삼성 폰에서 PWA로, 다크모드로 자주 읽는다.
- **아주 상세하게, 개념 0에서 출발.** 새 문서 기본 구성은 **정적 SVG 3종 + CSS 동적 도식 2종 + §0 개념 그래프**, 그리고 관련 문서와 양방향 링크.
- 다른 AI와의 대화를 붙여넣고 확인을 요청하면: 맞는 것·틀린 것·낡은 것을 표로 가르고 웹으로 사실 확인.
- 새 문서로 할지 기존 문서 보강으로 할지, 파일명(id)은 후보를 제시해 사용자가 고르게 한다.
- **결정 기록 (되돌리지 말 것):** CI·자동 검증 파이프라인은 붙이지 않는다 — 검증은 가이드 §5의 레시피를 매번 임시 조합으로 돌린다(2026-08 사용자 결정). `ClaudeCode_Source_260331_tanbiralam/`은 절대 커밋하지 않는다(공개 저장소, .gitignore 등록됨).

## 실행/확인

```bash
npx serve   # 로컬 서버 — index.html은 docs.json을 fetch하므로 file:// 로 직접 열면 목록이 안 뜸
```

테스트·린트 도구 없음. 검증은 브라우저(DevTools 모바일 뷰 360px, 라이트/다크 모두)로 직접 확인한다.

## 아키텍처

### docs.json = 단일 진실 공급원

문서 목록 렌더링(index.html), 검색, 다운로드할 자산 목록, 버전 갱신 감지가 전부 `docs.json` 하나에서 나온다. 각 항목: `id`(파일명에서 .html 뗀 것 — localStorage 키로도 사용), `file`, `version`(내용 수정 시 수동 +1), `assets`(문서가 참조하는 SVG 전부), `created`(최초 작성 시각 `YYYY-MM-DDTHH:MM` — 홈 화면은 카테고리 순서는 docs.json 등장 순서를 따르되 **카테고리 안에서는 created 최신순**으로 정렬하고, 14일 이내 문서에 NEW 배지를 단다. 그래서 docs.json 안에서의 위치는 같은 group끼리 인접하기만 하면 되고 정렬 순서는 신경 쓰지 않아도 된다).

### 디렉토리 구조

- 루트 = 앱 셸: `index.html`, `docs.json`, `manifest.webmanifest`, `assets/`, `icons/`, **`graph.html` + `graph.json`**(문서 관계 그래프 — `scripts/build-graph.py`가 본문의 `<a href>`·「제목」 언급을 추출해 생성. 노드는 docs.json에서 오므로 여기에 문서를 따로 등록하지 않는다. 손으로 넣는 관계는 graph.json의 `curated` 배열에 `{source,target,note}`로 — 재생성 시 보존됨) (Phase 3에서 `sw.js` 추가 예정 — SW 스코프 때문에 루트 필수)
- `docs/` = 지식 문서 HTML + `docs/img/`(문서용 SVG)
- `planning/` = 기획·설계 문서 (앱 소스 아님, 아래 참조)

### 문서 페이지 구조

각 문서(`docs/*.html`)는 자립적 HTML이며, 원본을 재작성하지 않고 head에 공통 3요소만 주입한다:

1. FOUC 방지 인라인 스니펫 (localStorage `kdb-theme` 읽어 `data-theme` 즉시 설정)
2. `../assets/fonts.css` + `../assets/dark.css` 링크
3. `../assets/app.js` (defer) — 테마 3단 토글(시스템/라이트/다크), ⌂ 홈 버튼, 읽던 위치 저장·이어읽기 토스트, 최근 문서 기록을 플로팅 UI로 주입
4. `../assets/concept-graph.js` (defer) — **§0 끝의 "0-1. 개념 그래프"**를 그린다. 데이터는 문서 안 `<figure class="cg-anim"><script type="application/json" class="cg-data">{kinds,nodes,edges}</script></figure>`에 인라인(자립성 유지). 스키마: `kinds`{키:[라벨,색]} (키 c/t/f/s/p, 색 고정), `nodes`[{id,label≤14자,kind,sec=#문서내앵커,def≤70자}] 14~24개, `edges`[{s,t,rel(2~6자 한국어 관계명)}] 18~40개, 고립 노드 금지. 새 문서에도 반드시 넣는다 — 노드는 절 이름이 아니라 **개념**, 관계는 이름 있는 관계(포함·요구·대응·없으면…). **다크모드는 매트가 아니라 JS가 직접 칠한다** — `concept-graph.js`가 `data-theme`·`prefers-color-scheme`을 읽어 배경·노드·엣지·라벨·패널 색을 테마별로 적용하고, 테마가 바뀌면 MutationObserver로 다시 칠한다(그래서 `dark.css`의 `-anim` 매트 규칙에서 `.cg-anim`은 `:not()`으로 제외돼 있다 — 되돌리지 말 것). 줌·팬 내장(휠·핀치·드래그·버튼)이라 모바일에서 `min-width` 가로 스크롤을 쓰지 않는다. 슬라이드 덱(ai-hw-*)은 슬라이드 모드·문서 모드 양쪽에 같은 데이터가 두 번 들어 있고 `cg-fixed`로 모바일 min-width를 끈다.

문서 내 이미지 참조는 `img/…`(문서 기준 상대경로), docs.json의 `assets` 배열은 `docs/img/…`(사이트 루트 기준)로 적는다.

### 디자인 시스템

전 문서가 동일한 CSS 변수 토큰(`--bg-primary`, `--navy-900` 등, Hyundai-inspired)을 쓴다 — `docs/design-system.html` 참조. 다크모드는 `assets/dark.css`가 `:root[data-theme="dark"]`에서 이 변수들만 오버라이드하는 방식이므로, 새 문서도 반드시 같은 토큰을 사용해야 한다.

### 클라이언트 저장소

localStorage 키는 `kdb-` 접두사: `kdb-theme`, `kdb-pos:{docId}`, `kdb-recent`, `kdb-dl-ver:{docId}`. Cache Storage(Phase 3 예정): `kdb-shell-v{n}`, `kdb-docs`.

### planning/ 폴더

앱의 소스가 아니라 기획·설계 문서다 (구 `KnowledgeDB_App/`, 2026-07-17 개명).

- `Tasks.md` — **살아있는 작업 체크리스트.** 작업 시작 전 여기서 현재 Phase를 확인하고, 완료하면 체크 표시로 갱신한다.
- `docs/05_설계문서.md` — 아키텍처의 "어떻게" (SW 캐싱 전략, 다운로드 버튼, 검색 설계 등 미구현 Phase 포함). 단, 3장의 디렉토리 트리는 구조 개편 전 기준.
- `docs/01~04` — 요구사항(FR/NFR 번호의 출처), 기술 비교, 로드맵

## 문서 저작 규칙 (반복 실수 방지 — 전부 실제로 겪은 것)

**새 문서는 복제로 시작한다.** 백지에서 쓰지 말고 기존 `docs/*.html`을 복제해 시작한다 — 공통 셸(디자인 토큰·사이드바·hero·카드·callout·표·figure·코드블록·아코디언·라이트박스·진행바·모바일 드로어·반응형 `@media`)이 약 250줄로 전 문서가 동일하다. 교체하는 것은 본문(hero 카피·섹션·footer)과 hero 그라데이션 색뿐. **꼬리(라이트박스~`</html>`)는 줄 번호가 아니라 `<!-- Lightbox -->` 앵커로 추출할 것** — 원본 문서가 자라면 줄 번호 추출이 본문 한가운데를 잘라온다 (실제 사고: 원본이 90줄 커진 뒤 줄 번호로 뜬 문서에 스크립트·닫는 태그가 통째로 빠짐). 접합 후 `</html>`·`scroll-spy` 존재를 반드시 확인.

**모바일 함정 3종** (각각 실제 버그였음):
- `body`가 flex인 문서는 `main`에 `min-width: 0` 필수 — 없으면 내부 스크롤 컨테이너가 페이지를 밀어 가로 오버플로 발생.
- 도식·표는 축소하지 말고 **가로 스크롤**: SVG는 `.fig-scroll`로 감싸고 모바일 `@media`에서 `.fig-scroll img { min-width: 660px }`. 표는 `table.ds { min-width: 600px }`, 모바일에서 `th { width: auto !important }`, 마지막 열 `min-width: 240px`, `word-break: keep-all`(한국어 어절 단위).
- **인라인 동적 도식(CSS 애니메이션 SVG)의 래퍼는 반드시 `<figure class="XX-anim">` 형태로** — dark.css가 `figure[class*="-anim"]` 패턴에 다크모드 밝은 매트를 깔아준다. 다른 이름을 쓰면 다크모드에서 글자가 배경에 묻힌다 (실사고: 래퍼 배경이 어두워지는데 내부 SVG는 라이트 전제).
- Android 브라우저의 강제 다크 반전 차단은 **2중**: `dark.css`의 `color-scheme` 선언 + 각 HTML head의 `<meta name="color-scheme" content="light dark">` (CSS만으로는 삼성 인터넷 "웹사이트 어둡게"가 이미지를 반전시킨 실사고 있음 — 새 문서에도 meta 필수, 셸 복제 시 자동 포함됨). 건드리지 말 것. 라이트박스(`#lightbox img`)는 ID 셀렉터라 다크모드 매트 규칙을 이겨서 확대 보기의 배경이 어두워지는 버그가 있었음 — `dark.css`가 `!important`로 밝은 매트를 강제하므로 이 규칙도 유지.

**SVG 저작.** 처음부터 모바일 가독 기준으로 그린다: viewBox 폭 ~900, 본문 글자 ≥13.5px. (다 그린 뒤 글자만 키우면 요소가 겹친다.) `font-family`는 SVG 안에 인라인. 밝은 배경 전제로 그린다 — 다크모드에서 `dark.css`가 `img[src*="img/"]`에 밝은 매트를 자동으로 깐다. **명도 대비 필수** (두 번 지적받은 실수 — 2026-08 전수 점검에서 954건 적발): 밝은 배경 위 회색 글씨는 `#666` 이상 진하게 — **`--text-muted`(`#8A8A8A`)·`#8A8478`을 SVG 텍스트에 그대로 쓰지 말 것**(화면 UI 토큰이지 도식용이 아니다). `#DC2626`을 `#FEE2E2` 위에 쓰는 조합(대비 3.95)도 미달이니 진한 변형을 쓴다. 흰 글씨를 얹는 막대·상자는 배경을 충분히 어둡게 — `#B5AFA5`·`#8A8A8A` 같은 중간 회색 위 흰 글씨 금지. 어두운 배경(`#0D1B2E`) 위 보조 글씨는 `#AAB9CF` 이상 밝게.

**섹션 삽입 시** 세 곳을 함께 갱신: 사이드바 TOC · 섹션 번호(및 소절 A/B/C…) · 본문 상호 참조(`§N`). 하나라도 놓치면 목차와 본문이 어긋난다.

**최신 정보·수치.** 지식 기준일 이후일 수 있는 것(신규 모델 스펙·논문·가격)은 웹 검색으로 확인하고, 검증 못 한 수치는 "개략치·확인 필요"로 표기한다. 세대마다 바뀌는 수치(대역폭·TOPS 등)는 하드코딩 금지. 문서끼리는 적극적으로 상호 링크한다.

## 운영 워크플로

이 저장소는 여러 PC에서 사용한다. **작업 시작 전 `git pull`, 작업 완료 후 커밋·push**를 기본 리듬으로 한다.

**새 문서 추가** (아래를 모두 해야 "완료"): ① 기존 문서 복제 → `docs/`에 작성 (SVG는 `docs/img/`) ② `docs.json`에 항목 추가 — `file`은 `docs/….html`, assets에 참조 SVG 전부 나열, `created`에 지금 시각, **같은 `group`끼리 인접 배치**(홈 화면이 순회하며 라벨을 찍으므로 떨어져 있으면 라벨 중복 표시) ③ `index.html`의 `<noscript>` 폴백 목록에 링크 추가 ④ §0 끝에 개념 그래프(위 문서 페이지 구조 4번 스키마)를 넣고 앵커가 실존하는지 확인 ⑤ 다른 문서를 언급할 때는 「제목」만 쓰지 말고 `<a href="다른문서.html">「제목」</a>`로 실제 링크를 걸고, 관련 문서의 "함께 읽기" 표에 역링크 행을 추가 ⑥ `python3 scripts/build-graph.py`로 graph.json 재생성(미해결 언급·고립 노드가 찍히면 별칭 또는 링크 보강) ⑦ 로컬 검증(아래) ⑧ 커밋·push

**기존 문서 수정** (아래를 모두 해야 "완료"): HTML 수정 → `docs.json`의 해당 `version` +1 → 참조를 추가·삭제했다면 `python3 scripts/build-graph.py` → 로컬 검증 → 커밋·push

**로컬 검증** (push 전): ① `docs.json`이 참조하는 `file`·`assets`가 전부 실존하는지 ② 새/수정 SVG의 XML 유효성 ③ 헤드리스 크롬 360px 렌더로 가로 오버플로 없는지(`scrollWidth == innerWidth`). 검증 스크립트가 아직 없으므로 필요 시 임시로 조합해 돌린다 (`scripts/verify.sh`로 굳히면 좋음).

**헤드리스 크롬 함정** (실사고 — 세션 내내 "먹통"이었던 원인): macOS에는 GNU `timeout`이 없다. `timeout 20 chrome …`은 조용히 실패해 스크린샷이 안 나온다. 되는 레시피: `(npx --yes serve -l 5179 . &)` → `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --disable-gpu --no-sandbox --hide-scrollbars --window-size=390,844 --virtual-time-budget=8000 --screenshot=OUT.png URL &` → `sleep 12; kill $!` → 스크린샷을 Read로 눈으로 확인. `--enable-logging=stderr`로 콘솔 오류도 잡힌다. 물리 시뮬레이션·애니메이션 페이지는 반드시 이렇게 실제 렌더를 봐야 한다 (graph.html의 노드 겹침은 정적 검사로는 못 잡았음). **CSS 애니메이션 도식은 헤드리스가 시작 프레임(대부분 opacity 0)을 찍어 텅 비어 보인다** — `--force-prefers-reduced-motion`을 붙이면 각 문서의 reduced-motion 규칙이 최종 상태를 정지 화면으로 보여주므로, 그 상태로 조립 결과를 확인한다(동작 줄이기 폴백 검증도 겸함).

docs.json 갱신 누락과 `<noscript>` 누락이 이 구조의 반복 휴먼에러 지점이므로 문서 작업 시 반드시 함께 확인한다.
