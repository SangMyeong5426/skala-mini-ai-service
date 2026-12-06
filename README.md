<div align="center">

# skala-mini-ai-service

**운영 인시던트 대응 에이전트를 고치고, 같은 뼈대로 게임 등급분류 사전 점검 에이전트를 만든 개인 과제**

SKALA 「AI 서비스 개발 Mini-project」 (3일, 개인 과제) · 박상명

<img alt="Python 3.11" src="https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white">
<img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-%E2%89%A50.115-009688?style=flat-square&logo=fastapi&logoColor=white">
<img alt="LangGraph" src="https://img.shields.io/badge/LangGraph-%E2%89%A51.0-1C3C3C?style=flat-square&logo=langchain&logoColor=white">
<img alt="MCP" src="https://img.shields.io/badge/MCP-FastMCP%203-111113?style=flat-square">
<img alt="Ollama qwen3" src="https://img.shields.io/badge/Ollama-qwen3-111113?style=flat-square&logo=ollama&logoColor=white">
<img alt="Vue 3" src="https://img.shields.io/badge/Vue-3%20(CDN)-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white">
<img alt="LangSmith" src="https://img.shields.io/badge/LangSmith-%E2%89%A50.4-1C3C3C?style=flat-square">

[소개](#소개) · [동작 방식](#동작-방식) · [주요 기능](#주요-기능) · [화면](#화면) · [시스템 구성](#시스템-구성) · [저장소 구조](#저장소-구조) · [시작하기](#시작하기) · [시험](#시험) · [측정과 검증](#측정과-검증) · [문서](#문서) · [개발 타임라인](#개발-타임라인)

</div>

## 소개

과제는 강사가 준 「Base AI Agent」(운영 인시던트 대응 에이전트)에서 출발한다. LangGraph `StateGraph`, MCP(Tool·Resource·Prompt),
SSE 스트리밍, SQLite 세션, LangSmith 추적이 이미 조립돼 있다. 원본 설명은 [`project/doc/README.md`](project/doc/README.md)에 있다.

이 저장소는 과제 두 가지를 차례로 담는다.

| 과제 | 무엇 | 결과 보고서 |
| --- | --- | --- |
| 1. Base 개선 | 인시던트 대응 에이전트의 thinking 제어, 의미 라우터, 대상 시스템 추정과 되묻기, 근거 검수, runbook 의미 검색 | [`docs/task1/04-report.md`](docs/task1/04-report.md) · 과제 1 문서는 `docs/task1/`에 보존 |
| 2. 신규 프로젝트 | 같은 뼈대로 만든 게임 등급분류 사전 점검 에이전트. 출시 전 게임 설명으로 예상 등급, 항목별 근거, 비슷한 실제 결정을 알려 주고 제도 문의는 법령 조문으로만 답한다 | [`docs/04-report.md`](docs/04-report.md) (제출본) |

서버는 `AGENT_DOMAIN`으로 둘 중 하나를 띄운다. 기본값은 `rating`(과제 2)이고, `incident`면 과제 1 에이전트가 그대로 돈다.

### 풀려는 문제 (Base에서 직접 재현한 것)

- qwen3가 화면에 보이지 않는 생각 토큰을 수천 개 만들어 장애 질문 하나에 31.7~90.3초가 걸리고, 가끔 300초에서 끊긴다.
- 작은 모델(qwen3:0.6b)이 "ai 에이전트에 대해 설명해줘" 같은 질문을 장애 신고로 분류한다.
- 시스템 이름이 없으면 코드 세 곳에 박힌 기본값 `auth-service`로 채워 엉뚱한 시스템을 진단한다.
- 검수가 "30자 이상, `1)` 포함"만 봐서 수치를 지어낸 답도 통과한다.

> [!NOTE]
> 교육 과제다. 실제 운영 시스템에 붙인 서비스가 아니다. 과제 1의 모니터링 값, 시스템 카탈로그, runbook은 `project/data/`의 실습용 데이터다.
> 과제 2의 등급 자료는 게임물관리위원회 Open API에서 받은 실제 결정(2024-01~2026-09, 3,190건)이지만, 에이전트는 심의를 대신하거나 결과를 보증하지 않는 참고 도구다.

## 동작 방식

### 과제 1 · 인시던트 대응

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/flow-incident-dark.png">
  <img src="docs/images/flow-incident.png" alt="과제 1 흐름도. 의미 라우터가 대화와 장애 신고를 나누고, 장애 신고는 대상 시스템을 추정해 못 정하면 되묻고, 정하면 MCP로 조사해 보고서를 쓴 뒤 형식·수치 대조·LLM 판정으로 검수한다. 불합격이면 최대 3번 다시 쓴다" width="100%">
</picture>

- **thinking 제어**: 분류, 계획, 작성, 검수는 생각을 끄고(`OLLAMA_THINK=false`), 대화 답변만 켠다(`OLLAMA_THINK_CHAT=true`). 생각을 끄면 대화 답이 어색해져서 대화만 남겼다.
- **의미 라우터**: 예시 문장을 임베딩해 두고 질문과 가까운 쪽(상위 3개 평균)으로 대화와 장애 신고를 나눈다. 두 점수 차가 0.029 미만일 때만 작은 LLM에 넘긴다.
- **대상 시스템 추정**: 시스템 카탈로그를 MCP Resource(`catalog://systems`)로 받는다. 이름이 질문에 있으면 그것을 쓰고, `xxx-service` 꼴인데 카탈로그에 없으면 되묻는다. 아니면 시스템 설명과의 유사도가 0.40 이상이고 2위보다 0.04 이상 높을 때만 정한다. 못 정하면 새로 넣은 `clarify` 노드가 LLM 없이 되묻는다.
- **근거 검수**: 형식 → 수치 대조(초안의 숫자가 수집한 값이나 질문에 있는가, 코드) → LLM 판정(질문과 관련 있는가, 사실과 맞는가) 순서로 본다. 앞에서 떨어지면 뒤를 부르지 않는다. 세 번째에도 떨어지면 경고를 붙여 내보낸다.
- **runbook 의미 검색**: runbook 6종을 임베딩해 "질문 + 알림 문구"로 고른다. 효과는 확인하지 못했다([측정과 검증](#측정과-검증)).
- 판정 기준(0.029, 0.40, 0.04)은 평가 세트가 아니라 예시 문장 안의 leave-one-out과 따로 쓴 조정용 문장 18개로 정했다.

### 과제 2 · 게임 등급분류 사전 점검

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/flow-rating-dark.png">
  <img src="docs/images/flow-rating.png" alt="과제 2 흐름도. 의미 라우터가 제도 문의와 점검 요청을 나누고, 제도 문의는 법령 조문으로만 답한다. 점검 요청은 설명이 없으면 7항목 체크리스트로 되묻고, 비슷한 실제 결정 5건과 MCP 통계로 조사한 뒤 항목을 판정해 코드가 등급을 계산하고, 보고서를 검수한다" width="100%">
</picture>

- 등급 계산과 근거 확인은 코드가, "항목마다 어느 수위인가"의 판단만 LLM이 맡는다. 등급은 7항목 단계의 최댓값이고, 가장 비슷한 사례의 등급을 하한으로 쓴다(결합 규칙 R1).
- 사례는 2026-06까지, 평가는 2026-07~09 결정으로 기간을 나눠 정답이 새지 않게 했다. 결합 규칙은 평가 세트와 겹치지 않는 개발용 38문항으로 골랐다.
- 제도 문의는 조문 148개에서 4개를 찾아 그것만 보고 답한다. 인용한 조문이 실제로 찾은 것인지, 숫자가 조문에 있는지(코드), 뜻이 맞는지(LLM)를 검사해 하나라도 어기면 "답할 수 없음"으로 답한다.
- 항목별로 심사하는 Multi-Agent는 검토 후 뺐다. 등급이 가장 높은 항목 하나로 정해져 나눠도 정보가 늘지 않고, 과대평가와 지연만 커진다([결정 0009](docs/decisions/0009-rating-domain.md)).

## 주요 기능

| 기능 | 과제 | 하는 일 | 끄는 스위치 (원본 동작) |
| --- | --- | --- | --- |
| thinking 제어 | 1 | 대화만 생각을 켜고 나머지는 끈다 | `OLLAMA_THINK=default` |
| 의미 라우터 | 1·2 | 임베딩으로 질문을 나누고 애매하면 LLM에 넘긴다 | `ROUTER=llm` |
| 대상 시스템 추정·되묻기 | 1 | MCP 카탈로그와 임베딩으로 대상을 정하고, 못 정하면 되묻는다 | `TARGET_RESOLVER=legacy` |
| 근거 검수 | 1·2 | 형식, 수치·등급·사례 대조, LLM 판정 | `VALIDATOR=format` |
| runbook 의미 검색 | 1 | runbook을 임베딩 검색으로 고른다 | `RUNBOOK_SELECTOR=keyword` |
| 유사 사례 검색 + MCP 통계 | 2 | 비슷한 실제 결정 5건, 같은 장르·플랫폼의 등급 분포 | `CASE_SEARCH=off` |
| 항목별 단계 판정 | 2 | LLM이 7항목 단계를 내고, 등급은 코드가 계산한다 | `RATING_ASSESSOR=direct` |
| 되묻기 | 2 | 설명이 모자라면 7항목 체크리스트로 묻는다 | `RATING_CLARIFY=off` |
| 법령 근거 제도 안내 | 2 | 조문에 근거해 답하고, 근거가 없으면 답하지 않는다 | `CHAT_GROUNDING=off` |

- 스위치를 지정하지 않으면 ollama 백엔드는 개선 쪽, fake·openai 백엔드는 원본 쪽이 기본이다. 과제 2는 openai도 개선 쪽이 기본이다([결정 0018](docs/decisions/0018-openai-backend-for-rating-demo.md)). 실제 값은 `/health`의 `switches`에 나온다.
- 과제 2에서 스위치를 모두 끄면 LLM 단독이다. 그것을 Before로 두고 같은 커밋에서 잰다.
- 새 단계는 모두 LangSmith `@traceable`로 추적된다. 부품은 `SupervisorDeps`로 주입한다.

## 화면

| | |
| --- | --- |
| ![설명 없이 등급을 물으면 7항목 체크리스트로 되묻는 화면](docs/images/demo-1-clarify.jpg) | ![설명을 보태면 예상 등급, 항목별 근거, 비슷한 실제 사례, 통계를 보이는 화면](docs/images/demo-2-verdict.jpg) |
| **되묻기** · "우리 게임 몇 세 받을까요?" | **판정** · 예상 등급, 항목별 근거, 비슷한 실제 사례, 통계 |
| ![제도 질문에 법령 조문으로 답하고 근거가 없으면 답하지 않는 화면](docs/images/demo-3-law.jpg) | ![채팅 화면 전체 실행 모습](docs/images/final-screen.jpg) |
| **법령 답변** · 근거 목록은 코드가 붙인다 | **실행 화면** · <http://localhost:8600> |

같은 질문을 LLM 단독(Before)과 에이전트(After)에 보낸 화면은 [`docs/04-report.md`](docs/04-report.md)의 3-2절에 있다.
위 캡처는 OpenAI 백엔드로 찍었고, 수치는 모두 qwen3로 쟀다. Base 원본의 사용 예 캡처는 [`project/doc/`](project/doc/)에 있다.

## 시스템 구성

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/architecture-dark.png">
  <img src="docs/images/architecture.png" alt="시스템 구성도. 브라우저 채팅 화면이 8600 프록시를 거쳐 FastAPI 서버(8100)에 질문을 보내고, LangGraph 그래프가 MCP 서버 ops·rating·docs(stdio)와 LLM 백엔드 Ollama·OpenAI·fake를 부른다. 세션은 SQLite, 추적은 LangSmith에 남는다" width="100%">
</picture>

- MCP 서버는 서버가 subprocess(stdio)로 띄운다. 에이전트는 서버를 미리 정하지 않고, 도구나 리소스가 있는 서버를 찾아 쓴다.
- `ops`(`mcp_server.py`): Tool `get_monitoring_status`, Resource `runbook://incident-response/{incident_type}`·`catalog://systems`, Prompt 하나.
- `rating`(`mcp_server_rating.py`): Tool `rating_stats`, Resource 기준표·시행규칙 제8조·법령 조문·사례 DB.
- `docs`(`mcp_server_docs.py`): API 문서 Resource만 있고 에이전트는 쓰지 않는다(원본의 미끼 서버).

| 영역 | 기술 |
| --- | --- |
| 에이전트 | LangGraph ≥1.0, langchain-core ≥0.3 |
| API 서버 | Python 3.11, FastAPI ≥0.115, uvicorn, SSE(`/chat/stream`) |
| 도구 연결 | MCP(fastmcp ≥3.0, mcp ≥1.0), stdio |
| LLM | Ollama `qwen3:0.6b`(분류·대화) · `qwen3:8b`(판정·작성·검수) · `qwen3-embedding:0.6b`, OpenAI(시연용, 과금), fake(결정론) |
| 세션·추적 | SQLite(`session.db`), LangSmith ≥0.4 |
| 화면 | Vue 3(CDN 글로벌 빌드, 빌드 단계 없음) |
| 개발 | pytest 9.1, ruff 0.16, GitHub Actions |

## 저장소 구조

| 폴더 | 무엇 |
| --- | --- |
| [`project/`](project/) | Base AI Agent. 원본 구조 그대로 두고 개선을 더했다 |
| [`project/agent/`](project/agent/) | 그래프, LLM 백엔드 3종, MCP 클라이언트, 세션. 과제 1 부품 `router.py`·`target.py`·`validator.py`·`runbook.py`·`embedding.py` |
| [`project/agent/rating/`](project/agent/rating/) | 과제 2 등급 점검 모듈 10개(graph·llm·assess·cases·check·law·clarify·profile·facts·data) |
| [`project/data/`](project/data/) | 모니터링 값, runbook 6종, 분류 예시, 시스템 카탈로그. `ratings/`에 등급 원자료, 사례 DB, 기준표, 조문 |
| [`project/tests/`](project/tests/) | 단위·스모크 테스트(fake 백엔드) |
| [`tools/`](tools/) | 측정·평가 도구와 라벨 평가 세트(`evalsets/`), 등급·법령 수집 도구 |
| [`runs/`](runs/) | 실측 원자료. 손으로 고치지 않는다 |
| [`docs/`](docs/) | 과제 요건, 계획, 측정, 설계, 보고서, 발표 노트, 결정 기록 |
| [`scripts/`](scripts/) | `measure-at`(커밋 단위 측정), `setup-git-hooks`, `check-rule-docs` |

## 시작하기

macOS 기준이다. Python 3.11과 [Ollama](https://ollama.com)가 필요하다. 모든 명령은 `project/`에서 실행한다.

```bash
git clone https://github.com/SangMyeong5426/skala-mini-ai-service.git
cd skala-mini-ai-service/project
bash sh/setup_venv.sh                                        # .venv + requirements.txt (처음 한 번)
./.venv/bin/python3 -m pip install -r requirements-dev.txt   # pytest, ruff
cp -n .env.example .env                                      # LangSmith 키를 채운다
bash sh/setup_ollama.sh                                      # qwen3:0.6b · qwen3:8b 준비 (처음 한 번)
```

> [!WARNING]
> `cp`에서 `-n`을 빼지 않는다. 이미 키를 채운 `.env`를 말없이 덮어쓴다. 키는 `.env`에만 두고, `.env.example`에는 변수 이름만 있다.

| 순서 | 무엇 | 명령 | 주소 |
| --- | --- | --- | --- |
| 1 | 백엔드, 로컬 Ollama | `bash sh/run_agent_ollma.sh` | <http://127.0.0.1:8100> |
| 1' | 백엔드, LLM 없이(fake, 결정론) | `bash sh/run_agent_fake.sh` | <http://127.0.0.1:8100> |
| 1'' | 백엔드, OpenAI(과금, y/N 확인) | `bash sh/run_agent_openai.sh` | <http://127.0.0.1:8100> |
| 2 | 채팅 화면(새 터미널) | `bash sh/run_frontend.sh` | <http://localhost:8600> |

### 실행 후 확인

```bash
curl -s http://127.0.0.1:8100/health | python3 -m json.tool --no-ensure-ascii   # 켜진 스위치는 switches에
```

| 증상 | 해결 |
| --- | --- |
| `ERROR: .env가 없습니다` | `cp -n .env.example .env` 후 다시 실행한다 |
| `ERROR: 모델 … 미설치` | `ollama pull <모델>`. 임베딩 모델 `qwen3-embedding:0.6b`도 필요하다 |
| 8100 포트가 이미 쓰이고 있음 | 실행 스크립트가 8100을 쓰는 이전 프로세스를 끄고 시작한다 |
| 과제 2를 OpenAI로 띄울 때 | 임베딩은 Ollama로 하므로 Ollama도 떠 있어야 한다 |

과제 1 에이전트는 `AGENT_DOMAIN=incident`로 띄운다. 판정 기준은 `ROUTER_MARGIN`·`TARGET_MIN_SCORE`·`TARGET_MARGIN`으로, 임베딩 모델은 `OLLAMA_EMBED_MODEL`로 덮어쓸 수 있다.

clone 직후 한 번 커밋 템플릿과 pre-commit 훅(`AGENTS.md`≡`CLAUDE.md` 검사, `.env` 차단, ruff)을 켠다.

```bash
./scripts/setup-git-hooks
```

## 시험

| 명령 (`project/`에서) | 무엇을 검증하나 |
| --- | --- |
| `.venv/bin/python -m pytest` | fake 백엔드로 lifespan, MCP subprocess, 그래프, 세션, SSE 전체와 과제 1·2 부품(라우터, 대상 추정, 검수, 등급 판정, 되묻기, 법령 답변, OpenAI 요청 모양) |
| `.venv/bin/ruff check .` | 린트 |

CI([`.github/workflows/ci.yml`](.github/workflows/ci.yml))는 push와 PR마다 ruff, pytest(fake), `AGENTS.md`≡`CLAUDE.md`를 돌린다. Ollama와 OpenAI는 CI에 없어서, 모델 품질과 지연은 로컬에서 재고 `runs/`에 남긴다.

## 측정과 검증

모든 수치는 이 저장소에서 직접 실행해 얻은 값이다. 실행 환경은 Apple M5 · RAM 16GB, ollama 0.33.0, temperature 0이다.
`scripts/measure-at`이 잴 커밋을 git worktree로 따로 꺼내 그 코드로 잰다.

```bash
# 과제 2: 같은 커밋에서 스위치만 바꾼다
scripts/measure-at <커밋> after rating
ROUTER=llm RATING_CLARIFY=off CASE_SEARCH=off RATING_ASSESSOR=direct VALIDATOR=format \
  scripts/measure-at <커밋> before rating
# 과제 1: 원본 첫 커밋(base 태그)과 비교한다
scripts/measure-at base before write,e2e
python3 tools/report_before_after.py   # 과제 2 요약을 runs/ 원자료에서 그대로 읽어 찍는다
```

### 과제 1 · Base → 개선 (qwen3)

| 지표 | Before (base) | After | 원자료 |
| --- | ---: | ---: | --- |
| 회귀 쿼리 11턴 합계, 반복 3회 중앙값 | 396.5초 | **123.8초** (−68.8%) | `runs/e2e_before-r3_20261020-133012.json` · `runs/e2e_final2-r3_20261020-135431.json` |
| 300초 timeout (33턴 중) | 1 | **0** | 위와 같음 |
| 질문 분류 (30) | 23/30 | **30/30** | `runs/eval-route_before_20261020-101334.json` · `runs/eval-route_final_20261020-113756.json` |
| 분류 단계 지연 중앙값 | 0.986초 | **0.043초** | 위와 같음 |
| 대상 시스템 (15) · 엉뚱한 진단 | 6/15 · 7건 | **13/15** · 2건 | `runs/eval-target_before_20261020-102502.json` · `runs/eval-target_final_20261020-113803.json` |
| 오염 초안 탐지 (7) · 정상 오탐 (5) | 0/7 · 0/5 | **6/7** · 0/5 | `runs/eval-judge_before_20261020-103034.json` · `runs/eval-judge_final_20261020-113227.json` |
| runbook 선택 (10) | 6/10 | 8/10 | `runs/eval-runbook_*` (설계 뒤에 쓴 문항만 좋아져 효과는 확인하지 못했다) |

### 과제 2 · LLM 단독 → 에이전트 (qwen3, 같은 커밋에서 스위치만 바꿈)

| 지표 | Before | After | 원자료 |
| --- | ---: | ---: | --- |
| 등급 정확도 A, 한 문장 개요 (40) | 14/40 | **19/40** | `runs/eval-rate_before_20261020-171219.json` · `runs/eval-rate_check2_20261020-192221.json` |
| 등급 정확도 B, 상세 설명 (39) | 24/39 | **27/39** | `runs/eval-rateb_before_20261020-174818.json` · `runs/eval-rateb_check2_20261020-193409.json` |
| 질문 분류 (30) | 15/30 | **29/30** | `runs/eval-rroute_{before,after}_20261020-*.json` |
| 되묻기 (12) | 6/12 | **10/12** | `runs/eval-rclarify_{before,after}_20261020-*.json` |
| 오염 보고서 탐지 (7) | 0/7 | **7/7** | `runs/eval-rjudge_{before,after}_20261020-*.json` |
| 제도 문의 (17) | 2/17 | **15/17** | `runs/eval-rlaw_check-before_20261020-185652.json` · `runs/eval-rlaw_check_20261020-184629.json` |
| 회귀 쿼리 11턴 합계, 반복 3회 중앙값 | 13.6초 | 319.0초 | `runs/e2e_r3-before_20261021-095213.json` · `runs/e2e_r3-after_20261021-095349.json` |

> [!IMPORTANT]
> 한계도 같은 측정에서 나왔다. 과제 2는 한 문장 설명에서 LLM 없이 비슷한 사례 5건의 다수결(22/40)보다 낮고, 과소평가를 줄인 대신 과대평가가 늘었다(1 → 6건). 점검 한 턴이 수십 초 걸린다.
> 과제 1은 검수 LLM 판정이 답변마다 약 3.5초를 더하고, 실제 오분류 응답 원문 하나를 놓쳤다. 계산 과정은 [`docs/02-measurement.md`](docs/02-measurement.md)와 [`docs/task1/02-measurement.md`](docs/task1/02-measurement.md), 항목별 한계는 [`docs/decisions/`](docs/decisions/)에 있다.

### 향후 개선

결과 보고서의 '추가 개선'에 적은 것만 옮긴다. 아직 하지 않았다.

- 과제 1: 검수에 "하지 않은 조치를 했다고 주장하는가" 기준 추가, 대화 이력의 사실을 코드로 뽑아 프롬프트에 넣기, LLM 생성 길이 상한, 비동기 HTTP 호출, 조사 단계를 서브에이전트로 나누기.
- 과제 2: 결합 규칙의 하한에 개요 있는 사례만 쓰기, 설명 길이에 따라 사례 다수결과 기준표 판정의 무게 옮기기, 결정서 사유를 RAG로, 임베딩과 BM25를 섞는 혼합 검색.
- 미해결 항목 전체는 [`docs/followups.md`](docs/followups.md)에 있다.

## 문서

| 문서 | 내용 |
| --- | --- |
| [`docs/00-assignment.md`](docs/00-assignment.md) | 과제 요건, 일정, 평가 기준 |
| [`docs/01-plan.md`](docs/01-plan.md) · [`docs/03-design.md`](docs/03-design.md) | 과제 2 진행 계획과 상세 설계 |
| [`docs/02-measurement.md`](docs/02-measurement.md) | 과제 2 Before/After 실측 |
| [`docs/04-report.md`](docs/04-report.md) | 과제 2 결과 보고서(제출본) |
| [`docs/task1/`](docs/task1/) | 과제 1 계획, 측정, 설계, 보고서 |
| [`docs/05-presentation-notes.md`](docs/05-presentation-notes.md) · [`docs/06-study-guide.md`](docs/06-study-guide.md) · [`docs/07-concepts.md`](docs/07-concepts.md) | 발표 준비 노트, 코드 학습 가이드, 개념 풀이 |
| [`docs/decisions/`](docs/decisions/) | 결정 기록 18건. 항목마다 한계와 트레이드오프 |
| [`docs/followups.md`](docs/followups.md) | 확인하지 못한 것과 미뤄 둔 것 |
| [`AGENTS.md`](AGENTS.md) | 작업 규칙. `CLAUDE.md`와 같은 문서다 |

## 개발 타임라인

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/timeline-dark.png">
  <img src="docs/images/timeline.png" alt="개발 타임라인 gantt. 2026-10-20 09:31부터 10-21 20:21까지 커밋 81건을 에이전트 코드, 서버·MCP·데이터·시험, 측정 도구, 측정 원자료, 문서, 저장소 설정 레인에 놓았다. 10-20 16:20에 과제 2로 전환했다" width="100%">
</picture>

- main 브랜치의 git 기록으로 그렸다(2026-10-21 20:21, 커밋 `88eb92e` 기준, 81건, 작성자 박상명).
- 레인은 커밋이 바꾼 파일의 최상위 폴더로 나눴다. `project/agent/`는 따로 세고, 루트 `README.md`는 문서로 센다. 한 커밋이 여러 레인에 걸리면 레인마다 센다.
- 막대는 그 레인의 첫 커밋부터 마지막 커밋까지이고, 눈금 하나가 커밋 한 건이다. 가로축은 하루를 08시~22시로 펼쳤다.
- 10/20 오전에 과제 1 개선 항목 1~5를 넣고 측정한 뒤, 16:20에 과제 2로 전환했다([`docs/01-plan.md`](docs/01-plan.md)).
