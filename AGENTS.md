# AGENTS.md — 업무 말투 변환기 (`biztalk_antigravity`)

이 파일은 `biztalk_antigravity` 프로젝트에서 Antigravity가 작업을 수행할 때 반드시 참고하고 준수해야 하는 프로젝트 개요와 개발 규칙을 정의합니다.

---

## 1. 프로젝트 개요

- **프로젝트명**: 업무 말투 변환기 (`biztalk_antigravity`)
- **목적**: 사용자가 편하게 입력한 원문 텍스트를 수신 대상에 맞는 비즈니스 말투로 자동 변환해 주는 One-Day 웹 서비스
- **핵심 참고 문서**:
  - [개요서_업무말투변환기.md](./개요서_업무말투변환기.md) — 서비스 목적, 대상 사용자, 전체 흐름
  - [PRD_업무말투변환기.md](./PRD_업무말투변환기.md) — 완료 체크리스트, 기술 스택, API 명세, 구현 순서

### 기술 스택

| 영역 | 기술 | 비고 |
|---|---|---|
| **프론트엔드** | HTML5 / CSS3 / Vanilla JavaScript (ES6+) | 프레임워크 및 별도 번들러 미사용 |
| **백엔드** | Python 3.11+ / FastAPI / Uvicorn / Pydantic | `.venv` 가상환경 기반 실행 |
| **AI 연동** | 최신 `langchain` / `langchain-upstage` (`ChatUpstage`) | 모델: **Upstage Solar-Pro4** (PRD 기준) |
| **환경 변수** | `python-dotenv` | `.env` 내 `UPSTAGE_API_KEY` 관리 |
| **배포** | GitHub / Vercel | 프론트엔드 및 백엔드 배포 |

---

## 2. 디렉토리 구조 및 현재 상태

### 현재 프로젝트 상태 (초기 기획/환경 구성 단계)

현재 루트에는 문서와 에이전트 설정만 존재하며, `backend/`, `frontend/`, `.venv/` 디렉토리는 아직 생성되지 않았습니다.

```text
biztalk_antigravity/
├── .agents/
│   ├── mcp_config.json                  # github, context7, playwright MCP 설정
│   └── skills/
│       ├── frontend-design/SKILL.md     # UI/UX 디자인 및 카피라이팅 지침
│       └── karpathy-guidelines/SKILL.md # 과잉 구현 방지 및 최소 수정 지침
├── .env                                 # 민감 환경 변수 (조회/출력/커밋 금지)
├── .gitignore                           # 현재 .env만 등록되어 있음 (추후 확장 필요)
├── PRD_업무말투변환기.md                 # 제품 요구사항 명세서
└── 개요서_업무말투변환기.md              # 프로그램 개요서
```

### 목표 디렉토리 구조 (PRD §6 기준)

구현 단계에서는 아래 구조를 따릅니다.

```text
biztalk_antigravity/
├── .venv/
├── backend/
│   ├── main.py                 # FastAPI 앱, CORS, 정적 파일(index.html) 라우팅
│   ├── routers/
│   │   └── convert.py          # POST /api/convert, GET /health 등 라우터
│   ├── services/
│   │   └── tone_converter.py   # LangChain + Upstage Solar-Pro4 연동 로직
│   ├── prompts/
│   │   └── templates.py        # 수신 대상별 시스템 프롬프트 템플릿
│   ├── models/
│   │   └── schemas.py          # Pydantic 요청/응답 스키마
│   └── requirements.txt        # 의존성 및 버전 명시
├── frontend/
│   ├── index.html
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── app.js
├── .env
├── .gitignore
├── AGENTS.md
├── PRD_업무말투변환기.md
└── 개요서_업무말투변환기.md
```

---

## 3. 핵심 개발 원칙 (Vibe Coding 3원칙 + Karpathy 지침)

1. **완료 기준 우선 및 범위 제한 (Scope Lock & Simplicity First)**
   - 작업 범위는 `PRD_업무말투변환기.md`의 **§2 완료 체크리스트**와 **§4 필수 기능(F-01~F-06)** 으로 제한합니다.
   - **명시적 제외 기능**은 사용자가 별도로 요청하지 않는 한 절대 추가하지 않습니다:
     - 로그인 / 회원 기능
     - 변환 이력 저장 및 DB 구성
     - 과도한 디자인 고도화 또는 복잡한 에러 재시도 로직
   - 단일 용도 코드에 불필요한 추상화나 과도한 설정 옵션을 넣지 않습니다.

2. **조사 먼저, 구현 나중 (Verify Before Coding)**
   - 외부 라이브러리나 API(`fastapi`, `langchain`, `langchain-upstage`, `pydantic` 등) 구현 전, **Context7 MCP** 또는 공식 문서로 최신 패키지 버전과 API 시그니처를 먼저 확인합니다.
   - 불확실한 가정은 코드 작성 전에 사용자에게 명확히 질문하거나 설명합니다.
   - *참고*: 개요서(§5)에 `Solar-Pro3` 표기가 일부 있으나 구현 기준은 PRD의 `Solar-Pro4`입니다. 실제 코드 작성 전 Upstage 공식 문서에서 유효한 모델명과 `ChatUpstage` 사용법을 먼저 검증하세요.

3. **버그는 원인 분석 먼저, 수정 나중 (Root Cause & Surgical Changes)**
   - 오류 발생 시 즉시 코드를 덮어쓰지 말고, 발생 원인을 먼저 설명한 뒤 최소 범위로 수정합니다.
   - 요청된 작업과 무관한 기존 코드·문서·설정을 임의로 리팩토링하거나 수정하지 않습니다.

4. **검증 기반 완료 (Goal-Driven Execution)**
   - 각 구현 단계마다 실행 및 동작 검증 기준을 먼저 세우고 확인한 뒤 다음 단계로 넘어갑니다.

---

## 4. 아키텍처 및 구현 규칙

### 백엔드 (`backend/`)

- **모듈 분리**: `models/schemas.py`, `prompts/templates.py`, `services/tone_converter.py`, `routers/convert.py`, `main.py` 역할을 분리해 유지합니다.
- **API 계약 준수**:
  - `POST /api/convert`
    - 요청 JSON: `{"text": "<1자 이상 문자열>", "target_audience": "boss" | "colleague" | "client" | "team"}`
    - 응답 JSON (200 OK): `{"converted_text": "...", "target_audience": "...", "original_text": "..."}`
    - 유효성 검사 실패(422) 및 LLM 호출 오류(500) 응답 처리
  - `GET /health` → `{"status": "ok"}`
  - Swagger UI(`/docs`) 정상 노출 확인
- **서버 설정**:
  - 프론트엔드 연동을 위한 CORS 미들웨어 설정 (로컬 개발 후 배포 시 실제 도메인으로 제한 검토)
  - PRD 체크리스트(§2)에 따라 FastAPI 서버에서 정적 페이지(`index.html`) 라우팅 기능 포함 여부 확인
- **가상환경 및 의존성**:
  - 루트의 `.venv/` 가상환경을 사용해 `backend/requirements.txt`의 패키지를 설치·실행합니다.
  - `requirements.txt` 작성 시 Context7 등으로 확인한 최신 호환 버전을 명시합니다.

### 프론트엔드 (`frontend/`)

- **기술 제약**: HTML5, CSS3, 순수 JavaScript(ES6+)만 사용합니다. React, Vue 등 프레임워크나 별도 프론트엔드 빌드 도구를 도입하지 않습니다.
- **필수 UI/기능 (F-01~F-06)**:
  - 원문 텍스트 입력창
  - 수신 대상 4종 선택 버튼(`boss`, `colleague`, `client`, `team`) — 한 번에 하나만 `active` 상태가 되도록 토글
  - `[변환하기]` 버튼 클릭 시 API 호출 및 로딩 상태 표시
  - 변환 결과 출력 및 `[복사하기]` 클립보드 복사 기능
  - `app.js` 상단에 `API_BASE` 상수를 분리해 로컬(`http://localhost:8000`)과 배포 URL 전환이 쉽도록 유지

---

## 5. 내장 스킬 및 MCP 활용 규칙

프로젝트의 `.agents/` 폴더에 등록된 리소스를 목적에 맞게 적극 활용합니다.

- **`.agents/skills/karpathy-guidelines/SKILL.md`**: 모든 코드 작성, 리뷰, 리팩토링 시 적용합니다.
- **`.agents/skills/frontend-design/SKILL.md`**: `frontend/` UI 레이아웃, 타이포그래피, 색상, 사용자 안내 문구 작성 시 활성화하여 참고합니다.
- **`.agents/mcp_config.json` MCP 서버**:
  - `context7`: `FastAPI`, `LangChain`, `langchain-upstage`, `Pydantic` 등 최신 API 및 버전 확인 시 우선 사용
  - `playwright`: 프론트엔드 화면 렌더링, 버튼 토글, API 연동 등 브라우저 E2E 동작 검증 시 사용
  - `github`: 레포지토리 연동 작업 시 사용 (푸시/변경 작업 전 사용자 확인 필수)

---

## 6. 보안, 환경 변수 및 Git 규칙

- **`.env` 절대 보호**: `.env` 파일의 내용을 읽거나, 터미널에 출력하거나, 대화에 노출하지 않습니다. 수정이 필요하면 사용자에게 안내합니다.
- **`.gitignore` 관리**: 현재 `.gitignore`에는 `.env`만 포함되어 있습니다. 개발 시작(STEP 1) 시 아래 항목이 `.gitignore`에 포함되도록 보완합니다.
  - `.env`, `.venv/`, `__pycache__/`, `*.pyc`, `.DS_Store`, `node_modules/`
- **Git 및 파괴적 작업 제한**: 사용자 확인 없이 `git commit`, `git push`, 패키지 대량 변경, 파일 삭제 등 비가역적 작업을 자동 수행하지 않습니다.

---

## 7. @PRD_업무말투변환기.md 문서와 AGENTS.md 문서 항상 최신화 하기

- 모든 변경사항이 발생하면 (예를 들어 기능이나 요구사항이 변경 되거나, 화면명세가 변경되거나, Source Code가 변경 되거나 라이브러리 버전이 변경되면) 관련된 markdown 문서들도 반드시 업데이트 합니다. 
- 구현이 완료된 사항들은 `@PRD_업무말투변환기.md\2. 완료 체크리스트`에 모두 체크표시를 해서 완료 되었음을 반드시 표시하세요.
- `@PRD_업무말투변환기.md\8. 단계별 구현 순서` 에서도 단계별로 구현이 완료되면 체크표시를 해서 완료 되었음을 반드시 표시하세요.
