# 🌿 숲속 AI 오피스 — 4단계 API 연결판

배경을 화면으로 쓰고, 캐릭터에게 일을 맡기거나 셋이 모여 회의를 하는 인터랙티브 웹 앱입니다.
이제 **브라우저에서 바로 실제 AI(제미나이 · OpenAI)와 연결**할 수 있습니다.
외부 CDN·외부 폰트 없이 **로컬 파일만으로** 화면이 동작하고, API 키는 **내 브라우저 localStorage에만** 저장됩니다.

- 실사용 URL: **https://leelunari.github.io/fo-tool-8q2wm4/**
- 키가 없으면 예전 3단계 데모 시뮬레이션이 **100% 그대로** 동작합니다.

## 실행 방법

```bash
cd app
python3 -m http.server 8000
# PC:      http://localhost:8000/index.html
# 아이폰:  http://<PC의 같은 와이파이 IP>:8000/index.html   (예: 192.168.0.12:8000)
```

> `index.html`을 그냥 더블클릭해도 화면은 동작합니다(외부 요청 0건).
> 다만 실제 AI 연결과 키 저장은 `file://`보다 `http://localhost` 또는 배포 URL에서 확인하는 게 안전합니다.

## 구성

```
app/
  index.html            화면 전체 (HTML + CSS + JS 한 파일)
  assets/
    bg.jpg              배경 (1672×941, 352KB)
    bg-blur.jpg         모바일 여백용 초소형 블러 배경 (120px)
    tamong.png          타몽 (연핑크 별, 592×560, 투명)
    lumi.png            루미 (파스텔 노랑 달, 515×560, 투명)
    gem.png             젬 (파스텔 하늘 슬라임, 556×560, 투명)
screens/                검증 스크린샷 (live_v3_mobile.jpg, live_v3_api_settings.jpg …)
scripts/
  extract_assets.py     컨셉시트 → 투명 PNG 추출 (rembg + 색 분리)
  test_live_v3.py       4단계 검증 — 로컬/실URL, Gemini·OpenAI 모킹 E2E (모바일·데스크톱)
  test_webkit_v3.py     4단계 WebKit(아이폰 사파리 엔진) 확인
  smoke_v3.py           로컬 스모크(콘솔 오류·배지·설정 패널)
  test_live_v2.py       3단계 검증 (회귀 참고)
  test_e2e.py           로컬 서버 + Chromium/WebKit E2E
```

## 4단계 — API 연결

### 1) 상태 배지 · ⚙️ API 설정

- 상단 오른쪽 배지: 키가 없으면 **데모 모드**, 하나라도 저장하면 **실제 AI 연결됨**.
- `⚙️ API 설정`(배지를 눌러도 열림) → 설정 패널
  - **제미나이 API 키** (`AIza…`) · 모델 기본값 `gemini-3.8-flash` (datalist로 `gemini-flash-latest`·`gemini-3.1-flash-lite`·`gemini-3.1-pro-preview` 선택 가능) · 발급: <https://aistudio.google.com/apikey>
  - 예전에 저장해 둔 모델명 `gemini-2.5-flash`는 구글 정책으로 신규 키에서 404가 나므로, 앱을 열면 자동으로 `gemini-3.8-flash`로 옮겨 저장합니다.
  - **OpenAI(GPT) API 키** (`sk-…`, 선택) · 모델 기본값 `gpt-4o-mini` · 발급: <https://platform.openai.com/api-keys>
  - **키 저장** / **연결 테스트** / **모두 지우기**
  - 저장 위치는 `localStorage['forest-ai-office.api.v1']` 하나뿐이고, 소스 코드에는 어떤 키도 들어 있지 않습니다.
  - 연결 테스트는 입력칸의 키로 실제 1회 호출해 `✅ 제미나이 OK · 모델 · “응답”` 처럼 결과를 보여 줍니다(저장 전 확인 가능).
  - `gemini-3.8-flash`는 답을 쓰기 전에 thinking 토큰을 먼저 소모하므로, 연결 테스트도 `maxOutputTokens`를 512 이상으로 보냅니다(코드에서 하한 512를 한 번 더 보장). 일반 대화 1024, 숲 회의실 발언 1200.
  - thinking에 토큰을 다 써 텍스트가 비고 `finishReason`이 `MAX_TOKENS`로 오면, “응답을 받지 못했어요” 대신 **“답을 쓰다가 토큰 한도에서 끊겼어요”**로 이유를 알려 줍니다.
  - 키 입력칸은 `autocomplete="new-password"` · `autocorrect="off"` · `autocapitalize="off"` · `spellcheck="false"` 로 두어 **모바일 사파리 비밀번호 자동완성이 끼어들지 않게** 했습니다(스크린샷에서 OpenAI 칸에 엉뚱한 값이 채워져 401이 나던 문제).

> 🔒 안내 문구 그대로: API 키는 내 기기 브라우저에만 저장됩니다. 무료 제미나이 API는 입력 내용이 Google 모델 개선에 쓰일 수 있으니 이름·주소·전화번호 등 개인정보는 빼고 대화해 주세요.

### 2) 누가 어떤 모델로 답하나

| 캐릭터 | 역할 | 연결된 모델 |
|---|---|---|
| 타몽 | 총괄 비서 · 회의 진행 | 제미나이 → (없으면) OpenAI → (없으면) 데모 |
| 젬 | 리서치·시각화 | 제미나이 → (없으면) OpenAI → (없으면) 데모 |
| 루미 | 기획·아이디어 | OpenAI → (없으면) 설정의 “루미 대타” 토글이 켜져 있으면 제미나이 → (없으면) 데모(무료 한도 아끼는 중) |

- 캐릭터 대화는 각 인물의 페르소나(역할·말투·금지사항)를 시스템 프롬프트로 넣고, 최근 대화 10개를 맥락으로 함께 보냅니다.
  - 제미나이: `POST https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent?key=…` (`systemInstruction` + `contents`)
  - OpenAI: `POST https://api.openai.com/v1/chat/completions` (`Authorization: Bearer …`)
- 대화창 아래에 지금 어떤 모델로 대화 중인지 표시됩니다.
- 응답이 실패하면(키 오류·쿼터 초과·네트워크) **친절한 한국어 안내**를 말풍선으로 보여 주고, 대화가 끊기지 않도록 데모 답변으로 이어 줍니다.

### 3) 숲 회의실 — AI끼리 실제 티키타카

- 참여자(2~3명)와 주제를 정하면, **발언 순서대로 실제 모델을 호출**합니다.
  1. 진행자(타몽, 없으면 첫 참여자)가 주제를 열고 다음 사람을 이름으로 부름
  2. 다음 참여자가 **앞사람의 실제 발언을 프롬프트에 이어받아** 받아치고 의견을 냄
  3. 마지막에 진행자가 **결론 + `[[회의록]]`** 형식(`이름|할 일`)으로 정리
- 회의록 마커는 화면에 보이지 않고, `📝 회의록` 카드의 담당자별 항목으로 파싱됩니다. 파싱이 안 되면 주제 기반 데모 회의록으로 대체합니다.
- 진행 중에는 `🌿 회의 중… (젬 생각 중 · 2/4)`처럼 누가 생각 중인지 보여 줍니다.
- 중간에 오류가 나면 안내를 남기고 남은 발언은 데모로 채운 뒤 회의록까지 마무리합니다(회의가 멈추지 않음).
- 한 명이라도 키가 없으면 그 발언만 `· 데모` 표시로 채워집니다.

## 구역 역할

| 구역 | 좌표(배경 %) | 역할 |
|---|---|---|
| 🪴 정원 (왼쪽 원목 테이블) | x 24, y 68 | **일하는 공간** — 루틴 업무와 단발성 업무를 **모두** 여기서 처리 |
| 🌿 숲 (가운데 명상 방석) | x 45, y 40.5 | **회의실** — 셋이 모여 서로 의견을 주고받고 회의록을 남기는 곳 |
| 🪷 연못가 (오른쪽 피크닉 돗자리) | x 66, y 80 | 휴식·간식 — 대기 (루미는 무료 한도 소진 시 여기서 쉼) |

- 같은 구역에 여러 명이 오면 자동으로 좌우 슬롯에 나란히 섭니다.
- 캐릭터 이동은 CSS transition(1.05s) + 통통 튀는 hop 애니메이션, 대기 중에는 숨쉬는 애니메이션.

## 조작

- **상단 탭**: 전체 / 정원 / 숲 / 연못가 → 카메라가 해당 구역으로 이동. **숲 탭을 누르면 회의실이 열립니다.**
- **상태 버튼**: ☀️ 일 시작 / 🌿 회의 소집 / 🪷 모두 휴식
- **회의실 열기**: 무대 오른쪽 위 `🌿 회의실` 버튼, 숲 탭, 숲 카드, 또는 캐릭터에게 "셋이 회의해서 정해줘"처럼 말하기
- **캐릭터·하단 독·구역 카드**를 눌러 대화창 열기 (데스크톱: 오른쪽 카드 / 모바일: 바텀시트)
- 지시 내용에 따라 구역 이동: 단발성·루틴 → 정원, 휴식 → 연못가, 회의 → 숲 회의실
- Esc 또는 바깥을 누르면 대화창·회의실·API 설정이 닫힙니다.

## 검증

```bash
# 로컬(app/ 을 8765로 서빙) — 모바일 390×844 + 데스크톱 1280×800
python3 scripts/test_live_v3.py --local

# 배포 URL
python3 scripts/test_live_v3.py --url https://leelunari.github.io/fo-tool-8q2wm4/
```

`test_live_v3.py`가 확인하는 것:

- 이미지 전수 로드 · 콘솔 에러 0 · 가로 오버플로 0 (모바일/데스크톱, 설정·회의 열린 상태 포함)
- 데모 모드 회귀: 루틴·휴식 이동, 숲 회의실 데모 회의 + 회의록, 그리고 **키가 없을 때 API 호출 0건**
- 설정: 배지 → 패널, 키 저장/지우기, localStorage에만 저장, 문서 HTML에 키 노출 없음, 새로고침 후 유지
- 연결 테스트: 제미나이/OpenAI 모킹 응답으로 `✅ OK`, 연결 테스트 본문 `maxOutputTokens ≥ 512`
- 토큰 예산: 캐릭터 대화 `maxOutputTokens ≥ 1024`, 숲 회의실 발언 `≥ 1200`
- 빈 응답(`finishReason: MAX_TOKENS`) → “토큰 한도에서 끊겼어요” 안내 + 데모 폴백
- 키 입력칸의 사파리 자동완성 차단 속성(`autocomplete=new-password`, `autocorrect/autocapitalize=off`, `spellcheck=false`)
- 실제 대화: 타몽(Gemini)·루미(OpenAI)·루미 대타(Gemini) 요청 본문/헤더/쿼리 확인
- 실제 회의: 호출 4회, **2·3·4번째 프롬프트에 앞사람의 실제 발언이 실려 가는지**, 회의록 파싱
- 오류: 403 → "키가 거부됐어요", 429 → "한도를 넘었어요", 404 → "모델 이름을 찾을 수 없어요" + 데모 폴백

> Playwright는 `page.route`로 `generativelanguage.googleapis.com`·`api.openai.com`을 가로채 실제 키 없이 검증합니다(스크립트에 진짜 키를 넣지 않음).

## 접근성·성능

- 캐릭터는 `<button>`(키보드 Tab/Enter), 대화 로그·회의 로그·테스트 결과는 `aria-live`
- `prefers-reduced-motion`이면 애니메이션 최소화
- 화면 자체는 외부 요청 0건, 이미지 5장(총 1.1MB). 실제 AI를 켤 때만 Google/OpenAI로 요청이 나갑니다.
