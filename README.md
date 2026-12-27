<div align="center">

# skala-mini-ai-service

**강사가 준 장애 대응 에이전트를 개선하고, 같은 뼈대로 게임 등급분류를 미리 점검하는 에이전트를 새로 만든 개인 과제**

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

SKALA 교육 과정의 「AI 서비스 개발 Mini-project」에서 차례로 진행한 과제 두 가지를 담은 저장소다.
과제 1에서는 강사가 준 운영 장애(인시던트) 대응 에이전트를 고쳤다. 같은 질문 11턴에 답하는 시간의 합계가 396.5초에서 123.8초로 줄었고, 질문 분류 정확도는 23/30에서 30/30으로 올랐다.
과제 2에서는 게임 개발자가 출시 전에 예상 등급과 그 근거를 가늠해 보는 에이전트를 새로 만들었다. 에이전트 없이 LLM에 바로 물었을 때와 비교해 등급 정확도는 14/40에서 19/40으로, 등급분류 제도를 묻는 질문의 정답은 2/17에서 15/17로 올랐다. 그래도 한 문장 설명만으로는 절반을 맞히지 못하고, 점검 한 번에 수십 초가 걸린다.

출발점은 강사가 준 「Base AI Agent」다. LangGraph `StateGraph`(처리 단계를 그래프로 잇는 틀), MCP(에이전트가 도구와 자료를 불러 쓰는 표준 규약),
SSE 스트리밍, SQLite 세션, LangSmith 추적이 이미 조립돼 있었다. 그 위에 과제 1의 개선 항목 5개, 과제 2의 등급 점검 모듈과 MCP 서버, 두 과제의 평가 세트와 측정 도구를 더했다.
원본 설명은 [`project/doc/README.md`](project/doc/README.md)에 있다.

| 과제 | 내용 | 결과 보고서 |
| --- | --- | --- |
| 1. Base 개선 | 모델의 생각(thinking) 출력 제어, 의미 라우터, 대상 시스템 추정과 되묻기, 근거 검수, runbook(장애 대응 매뉴얼) 의미 검색 | [`docs/task1/04-report.md`](docs/task1/04-report.md) · 과제 1 문서는 `docs/task1/`에 보존 |
| 2. 신규 프로젝트 | 출시 전 게임 설명을 받아 예상 등급, 항목별 근거, 비슷한 실제 결정을 알려 준다. 제도 문의는 법령 조문으로만 답한다 | [`docs/04-report.md`](docs/04-report.md) (제출본) |

서버는 `AGENT_DOMAIN`으로 둘 중 하나를 띄운다. 기본값은 `rating`(과제 2)이고, `incident`면 과제 1 에이전트가 그대로 돈다.

### 풀려는 문제

과제 1의 문제는 모두 Base에서 직접 재현했다.

- qwen3가 화면에 보이지 않는 생각 토큰을 수천 개 만들어 장애 질문 하나에 31.7~90.3초가 걸리고, 가끔 300초에서 끊긴다.
- 작은 모델(qwen3:0.6b)이 "ai 에이전트에 대해 설명해줘" 같은 질문을 장애 신고로 분류한다.
- 질문에 시스템 이름이 없으면 코드 세 곳에 박힌 기본값 `auth-service`로 채워 엉뚱한 시스템을 진단한다.
- 검수가 "30자 이상, `1)` 포함"만 확인해서 수치를 지어낸 답도 통과한다.

과제 2는 등급분류 제도에서 출발했다. 한국에서 게임을 내려면 출시 전에 연령 등급을 받아야 하는데, 기준 문구가 추상적이어서 개발자가 미리 가늠하기 어렵다. LLM(qwen3:0.6b)에 그냥 물었더니 "청소년이용불가는 14세 이상"처럼 법에 없는 내용을 지어냈다.

> [!NOTE]
> 교육 과제로 만들었고 실제 운영 시스템에 연결한 서비스가 아니다. 과제 1의 모니터링 값, 시스템 카탈로그, runbook은 `project/data/`의 실습용 데이터다.
> 과제 2의 등급 자료는 게임물관리위원회 Open API에서 받은 실제 결정(2024-01~2026-09, 3,190건)이지만, 에이전트는 심의를 대신하거나 결과를 보증하지 않는 참고 도구다.

## 동작 방식

### 과제 1 · 인시던트 대응

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/flow-incident-dark.png">
  <img src="docs/images/flow-incident.png" alt="과제 1 흐름도. 의미 라우터가 대화와 장애 신고를 나누고, 장애 신고는 대상 시스템을 추정해 못 정하면 되묻고, 정하면 MCP로 조사해 보고서를 쓴 뒤 형식·수치 대조·LLM 판정으로 검수한다. 불합격이면 다시 쓰고, 세 번째 검수에도 떨어지면 경고를 붙여 내보낸다" width="100%">
</picture>

- **thinking 제어**: 분류, 계획, 작성, 검수에서는 모델의 생각 출력을 끄고(`OLLAMA_THINK=false`) 대화 답변에서만 켠다(`OLLAMA_THINK_CHAT=true`). 대화에서까지 끄면 답이 어색해졌기 때문이다.
- **의미 라우터**: 질문이 대화인지 장애 신고인지 나눈다. 예시 문장을 임베딩(문장의 뜻을 숫자 벡터로 바꾼 것)해 두고, 가장 가까운 예시 3개의 평균 유사도가 높은 쪽을 고른다. 두 쪽의 점수 차가 0.029 미만일 때만 작은 LLM에 넘긴다.
- **대상 시스템 추정**: 시스템 목록을 MCP Resource(`catalog://systems`)로 받는다. 질문에 목록에 있는 이름이 나오면 그 시스템을 진단하고, `xxx-service`처럼 생긴 이름이 목록에 없으면 되묻는다. 이름이 없으면 시스템 설명과의 유사도가 0.40 이상이고 2위보다 0.04 이상 높을 때만 그 시스템으로 정한다. 정하지 못하면 새로 넣은 `clarify` 노드가 LLM 없이 되묻는다.
- **근거 검수**: 형식, 수치 대조, LLM 판정 순서로 본다. 수치 대조는 초안의 숫자가 수집한 값이나 질문에 있는지 코드로 확인하고, LLM 판정은 답이 질문과 관련 있고 사실과 맞는지 본다. 앞 단계에서 떨어지면 다음 단계는 실행하지 않는다. 세 번째에도 떨어지면 경고를 붙여 내보낸다.
- **runbook 의미 검색**: runbook 6종을 임베딩해 두고 "질문 + 알림 문구"와 가장 가까운 것을 고른다. 효과는 확인하지 못했다([측정과 검증](#측정과-검증)).
- 판정 기준을 평가 세트로 고르지는 않았다. 라우터 기준(0.029)은 예시 문장을 하나씩 빼고 맞혀 보는 방식(leave-one-out)으로, 대상 추정 기준(0.40, 0.04)은 따로 쓴 조정용 문장 18개로 정했다.

### 과제 2 · 게임 등급분류 사전 점검

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/flow-rating-dark.png">
  <img src="docs/images/flow-rating.png" alt="과제 2 흐름도. 의미 라우터가 제도 문의와 점검 요청을 나누고, 제도 문의는 법령 조문으로만 답한다. 점검 요청은 설명이 없으면 7항목 체크리스트로 되묻고, 비슷한 실제 결정 5건과 MCP 통계로 조사한 뒤 항목을 판정해 코드가 등급을 계산하고, 보고서를 검수한다" width="100%">
</picture>

- LLM은 폭력성, 선정성 같은 7항목이 각각 어느 수위인지만 판단한다. 등급 계산과 근거 확인은 코드가 맡는다. 등급은 7항목 가운데 가장 높은 단계로 정하되, 가장 비슷한 사례의 등급보다 낮게 내지 않는다([결정 0016](docs/decisions/0016-combine-cases-and-criteria.md)).
- 평가 문항의 정답이 사례에 섞이지 않게 했다. 한 문장 설명 평가(A)는 2026-07~09에 나온 결정으로 만들어 사례(2026-06까지)와 기간을 나눴다. 상세 설명 평가(B)는 사례와 기간이 겹쳐서, 제목이 같은 사례를 검색에서 빼고 쟀다. 사례 등급을 함께 쓰는 위 규칙은 평가 세트와 겹치지 않는 개발용 38문항으로 골랐다.
- 제도 문의는 조문 148개에서 4개를 찾아 그것만 보고 답한다. 인용한 조문이 실제로 찾은 것인지, 답에 쓴 숫자가 조문에 있는지는 코드가 검사하고, 뜻이 맞는지는 LLM이 검사한다. 하나라도 어긋나면 "답할 수 없음"으로 답한다.
- 항목마다 심사 에이전트를 따로 두는 Multi-Agent 구조는 검토한 뒤 뺐다. 등급이 가장 높은 항목 하나로 정해지므로 나눠 심사해도 정보가 늘지 않고, 과대평가와 지연만 커질 것으로 보았다. 실제로 재 보지는 않았다([결정 0009](docs/decisions/0009-rating-domain.md)).

## 주요 기능

| 기능 | 과제 | 하는 일 | 끄는 스위치 (원본 동작) |
| --- | --- | --- | --- |
| thinking 제어 | 1 | 대화만 생각을 켜고 나머지는 끈다 | `OLLAMA_THINK=default` |
| 의미 라우터 | 1·2 | 임베딩으로 질문을 나누고 애매하면 LLM에 넘긴다 | `ROUTER=llm` |
| 대상 시스템 추정·되묻기 | 1 | MCP 카탈로그와 임베딩으로 대상을 정하고, 못 정하면 되묻는다 | `TARGET_RESOLVER=legacy` |
| 근거 검수 | 1·2 | 형식을 보고, 수치·등급·사례를 코드로 대조한 뒤 LLM이 판정한다 | `VALIDATOR=format` |
| runbook 의미 검색 | 1 | runbook을 임베딩 검색으로 고른다 | `RUNBOOK_SELECTOR=keyword` |
| 유사 사례 검색 + MCP 통계 | 2 | 비슷한 실제 결정 5건과 같은 장르·플랫폼의 등급 분포를 찾는다 | `CASE_SEARCH=off` |
| 항목별 단계 판정 | 2 | LLM이 7항목 단계를 내고, 등급은 코드가 계산한다 | `RATING_ASSESSOR=direct` |
| 되묻기 | 2 | 설명이 모자라면 7항목 체크리스트로 묻는다 | `RATING_CLARIFY=off` |
| 법령 근거 제도 안내 | 2 | 조문에 근거해 답하고, 근거가 없으면 답하지 않는다 | `CHAT_GROUNDING=off` |

- 스위치를 지정하지 않으면 ollama 백엔드에서는 개선한 기능이 켜지고, fake·openai 백엔드에서는 꺼진다. 과제 2는 openai에서도 켜진다([결정 0018](docs/decisions/0018-openai-backend-for-rating-demo.md)). 실제로 적용된 값은 `/health` 응답의 `switches`에 나온다.
- 과제 2에서 스위치를 모두 끄면 LLM이 혼자 답한다(LLM 단독). 이 상태를 Before로 두고 에이전트와 비교했다.
- 새로 넣은 단계는 모두 LangSmith `@traceable`로 추적한다. 각 기능의 부품은 `SupervisorDeps`로 주입한다.

## 화면

| | |
| --- | --- |
| ![설명 없이 등급을 물으면 7항목 체크리스트로 되묻는 화면](docs/images/demo-1-clarify.jpg) | ![설명을 보태면 예상 등급, 항목별 근거, 비슷한 실제 사례, 통계를 보이는 화면](docs/images/demo-2-verdict.jpg) |
| **되묻기** · "우리 게임 몇 세 받을까요?" | **판정** · 예상 등급, 항목별 근거, 비슷한 실제 사례, 통계 |
| ![제도 질문에 법령 조문으로 답하고 근거가 없으면 답하지 않는 화면](docs/images/demo-3-law.jpg) | ![채팅 화면 전체 실행 모습](docs/images/final-screen.jpg) |
| **법령 답변** · 근거 목록은 코드가 붙인다 | **실행 화면** · <http://localhost:8600> |

같은 질문을 LLM 단독(Before)과 에이전트(After)에 보낸 화면은 [`docs/04-report.md`](docs/04-report.md)의 3-2절에 있다.
위 캡처는 OpenAI 백엔드로 찍었고, 이 문서의 수치는 모두 qwen3로 쟀다. Base 원본의 사용 예 캡처는 [`project/doc/`](project/doc/)에 있다.

## 시스템 구성

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/architecture-dark.png">
  <img src="docs/images/architecture.png" alt="시스템 구성도. 브라우저 채팅 화면이 8600 프록시를 거쳐 FastAPI 서버(8100)에 질문을 보내고, LangGraph 그래프가 MCP 서버 ops·rating·docs(stdio)와 LLM 백엔드 Ollama·OpenAI·fake를 부른다. 세션은 SQLite, 추적은 LangSmith에 남는다" width="100%">
</picture>

- MCP 서버는 API 서버가 하위 프로세스(stdio)로 띄운다. 과제 1은 `ops`와 `docs`, 과제 2는 `rating`과 `docs`를 띄운다. 에이전트는 어느 서버를 쓸지 미리 정해 두지 않고, 필요한 도구나 리소스가 있는 서버를 찾아 쓴다.
- `ops`(`mcp_server.py`): Tool `get_monitoring_status`, Resource `runbook://incident-response/{incident_type}`·`catalog://systems`, Prompt 하나.
- `rating`(`mcp_server_rating.py`): Tool `rating_stats`, Resource 기준표·시행규칙 제8조·법령 조문·사례 DB.
- `docs`(`mcp_server_docs.py`): API 문서 Resource만 있고 에이전트는 쓰지 않는다. 여러 서버 중 맞는 것을 찾아 쓰는 상황을 만들려고 원본에 들어 있던 서버다.

| 영역 | 기술 |
| --- | --- |
| 에이전트 | LangGraph ≥1.0, langchain-core ≥0.3 |
| API 서버 | Python 3.11, FastAPI ≥0.115, uvicorn, SSE(`/chat/stream`) |
| 도구 연결 | MCP(fastmcp ≥3.0, mcp ≥1.0), stdio |
| LLM | Ollama `qwen3:0.6b`(분류·대화) · `qwen3:8b`(판정·작성·검수·법령 답변) · `qwen3-embedding:0.6b`, OpenAI(시연용, 과금), fake(모델 없이 정해진 규칙으로 답하는 시험용) |
| 세션·추적 | SQLite(`session.db`), LangSmith ≥0.4 |
| 화면 | Vue 3(CDN 글로벌 빌드, 빌드 단계 없음) |
| 개발 | pytest 9.1, ruff 0.16, GitHub Actions |

## 저장소 구조

| 폴더 | 내용 |
| --- | --- |
| [`project/`](project/) | Base AI Agent. 원본 구조를 그대로 두고 기능을 더했다 |
| [`project/agent/`](project/agent/) | 그래프, LLM 백엔드 3종, MCP 클라이언트, 세션. 과제 1 부품 `router.py`·`target.py`·`validator.py`·`runbook.py`·`embedding.py` |
| [`project/agent/rating/`](project/agent/rating/) | 과제 2 등급 점검 모듈 10개(graph·llm·assess·cases·check·law·clarify·profile·facts·data) |
| [`project/data/`](project/data/) | 모니터링 값, runbook 6종, 분류 예시, 시스템 카탈로그. `ratings/`에 등급 원자료, 사례 DB, 기준표, 조문 |
| [`project/tests/`](project/tests/) | 단위·스모크 테스트(fake 백엔드) |
| [`tools/`](tools/) | 측정·평가 도구와 정답을 붙인 평가 세트(`evalsets/`), 등급·법령 수집 도구 |
| [`runs/`](runs/) | 실측 원자료. 손으로 고치지 않는다 |
| [`docs/`](docs/) | 과제 요건, 계획, 측정, 설계, 보고서, 발표 노트, 결정 기록 |
| [`scripts/`](scripts/) | `measure-at`(커밋 단위 측정), `setup-git-hooks`, `check-rule-docs` |

## 시작하기

macOS 기준이다. Python 3.11과 [Ollama](https://ollama.com)가 필요하다. 아래 명령은 `project/`에서, `scripts/`와 `tools/`의 명령은 저장소 루트에서 실행한다.

```bash
git clone https://github.com/SangMyeong5426/skala-mini-ai-service.git
cd skala-mini-ai-service/project
bash sh/setup_venv.sh                                        # .venv + requirements.txt (처음 한 번)
./.venv/bin/python3 -m pip install -r requirements-dev.txt   # pytest, ruff
cp -n .env.example .env                                      # LangSmith 키를 채운다
bash sh/setup_ollama.sh                                      # qwen3:0.6b · qwen3:8b · qwen3-embedding:0.6b 준비 (처음 한 번)
```

> [!WARNING]
> `cp`의 `-n`을 빼면 이미 키를 채운 `.env`를 묻지 않고 덮어쓴다. 키는 `.env`에만 적는다. `.env.example`에는 형식과 기본값만 있다.
> `setup_ollama.sh`는 실행 중인 `ollama serve`를 끄고 시작한다.

백엔드는 셋 중 하나를 골라 띄우고, 새 터미널에서 채팅 화면을 띄운다.

| 순서 | 실행 대상 | 명령 | 주소 |
| --- | --- | --- | --- |
| 1 | 백엔드(로컬 Ollama) | `bash sh/run_agent_ollma.sh` | <http://127.0.0.1:8100> |
| 1 | 백엔드(fake, LLM과 키 없이 동작 확인) | `bash sh/run_agent_fake.sh` | <http://127.0.0.1:8100> |
| 1 | 백엔드(OpenAI, 과금되므로 y/N을 묻는다) | `bash sh/run_agent_openai.sh` | <http://127.0.0.1:8100> |
| 2 | 채팅 화면 | `bash sh/run_frontend.sh` | <http://localhost:8600> |

### 실행 후 확인

```bash
curl -s http://127.0.0.1:8100/health | python3 -m json.tool --no-ensure-ascii   # 켜진 스위치는 switches에
```

| 상황 | 해결 |
| --- | --- |
| `ERROR: .env가 없습니다` | `cp -n .env.example .env` 후 다시 실행한다 |
| `ERROR: 모델 … 미설치` | `ollama pull <모델>`. 임베딩 모델 `qwen3-embedding:0.6b`도 필요하다 |
| 8100 포트를 이미 쓰고 있음 | 실행 스크립트가 8100을 쓰는 프로세스를 끄고 시작한다. 이전 대화 기록(`session.db`)도 함께 지운다 |
| 과제 2를 OpenAI로 띄울 때 | 임베딩은 Ollama로 하므로 Ollama도 떠 있어야 한다 |

과제 1 에이전트는 `AGENT_DOMAIN=incident`로 띄운다. 판정 기준은 `ROUTER_MARGIN`·`TARGET_MIN_SCORE`·`TARGET_MARGIN`으로, 임베딩 모델은 `OLLAMA_EMBED_MODEL`로 바꿀 수 있다.

커밋하려면 clone한 뒤 저장소 루트에서 아래 명령을 한 번 실행한다. 커밋 템플릿과 pre-commit 훅(`AGENTS.md`와 `CLAUDE.md`가 같은지 검사, `.env` 커밋 차단, ruff)이 켜진다.

```bash
./scripts/setup-git-hooks
```

## 시험

| 명령 (`project/`에서) | 검증하는 것 |
| --- | --- |
| `.venv/bin/python -m pytest` | fake 백엔드로 서버 기동, MCP 서버 연결, 그래프, 세션, SSE까지 전체 흐름. 과제 1·2의 부품(라우터, 대상 추정, 검수, 등급 판정, 되묻기, 법령 답변, OpenAI 요청 형식) |
| `.venv/bin/ruff check .` | 린트 |

CI([`.github/workflows/ci.yml`](.github/workflows/ci.yml))는 `main` push와 PR마다 ruff와 pytest(fake)를 돌리고, `AGENTS.md`와 `CLAUDE.md`가 같은지 검사한다. CI에서는 Ollama와 OpenAI를 쓰지 않으므로, 모델 품질과 지연은 로컬에서 재고 `runs/`에 남긴다.

## 측정과 검증

모든 수치는 이 저장소에서 직접 실행해 얻은 값이다. 실행 환경은 Apple M5 · RAM 16GB, ollama 0.33.0, temperature 0이다.
`scripts/measure-at`은 측정할 커밋을 git worktree로 따로 꺼내 실행하므로 작업 중인 파일과 섞이지 않는다.

```bash
# 과제 2: 같은 커밋에서 스위치만 바꾼다
scripts/measure-at <커밋> after rating
ROUTER=llm RATING_CLARIFY=off CASE_SEARCH=off RATING_ASSESSOR=direct VALIDATOR=format CHAT_GROUNDING=off \
  scripts/measure-at <커밋> before rating
# 과제 1: 원본 첫 커밋(base 태그)과 비교한다
scripts/measure-at base before write,e2e
python3 tools/report_before_after.py   # 과제 2 요약을 runs/ 원자료에서 그대로 읽어 찍는다
```

표의 회귀 쿼리는 과제마다 따로 정해 두고 매번 똑같이 보내는 질문 10개(11턴)다. 오염 초안·보고서는 수치를 지어내는 등 결함이 있는 글이고, 정상 오탐은 멀쩡한 글을 불합격으로 잘못 거른 수다.

### 과제 1 · Base → 개선 (qwen3)

| 지표 | Before (base) | After | 원자료 |
| --- | ---: | ---: | --- |
| 회귀 쿼리 11턴 응답 시간 합계, 반복 3회 중앙값 | 396.5초 | **123.8초** (−68.8%) | `runs/e2e_before-r3_20261020-133012.json` · `runs/e2e_final2-r3_20261020-135431.json` |
| 300초 timeout (33턴 중) | 1 | **0** | 위와 같음 |
| 질문 분류 (30) | 23/30 | **30/30** | `runs/eval-route_before_20261020-101334.json` · `runs/eval-route_final_20261020-113756.json` |
| 분류 단계 지연 중앙값 | 0.986초 | **0.043초** | 위와 같음 |
| 대상 시스템 추정 (15) · 엉뚱한 진단 | 6/15 · 7건 | **13/15** · 2건 | `runs/eval-target_before_20261020-102502.json` · `runs/eval-target_final_20261020-113803.json` |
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
| 회귀 쿼리 11턴 응답 시간 합계, 반복 3회 중앙값 | 13.6초 | 319.0초 | `runs/e2e_r3-before_20261021-095213.json` · `runs/e2e_r3-after_20261021-095349.json` |

등급 정확도 A·B만 Before와 After의 커밋이 다르다. After는 특정 등급에 쏠린 사례 DB를 고친 뒤 다시 잰 최종 값이고, Before는 사례를 쓰지 않아 다시 재지 않았다. 고치기 전 After는 A가 22/40이었고 B는 같았다.
제도 문의는 Before와 After의 모델도 다르다. Before는 qwen3:0.6b의 대화 답변이고 After는 qwen3:8b가 조문을 보고 쓴 답변이라, 오른 폭에는 모델 차이도 섞여 있을 수 있다.

> [!IMPORTANT]
> 같은 측정에서 한계도 드러났다. 과제 2는 한 문장 설명일 때 정확도(19/40)가 LLM 없이 비슷한 사례 5건의 다수결을 따르는 방법(22/40)보다 낮다. 이 40문항에서 실제보다 낮게 예상하는 과소평가는 줄었지만, 높게 예상하는 과대평가는 1건에서 6건으로 늘었다. 점검 한 턴에 수십 초가 걸린다.
> 과제 1은 LLM 검수가 장애 답변마다 약 3.5초를 더 쓰고, 실제로 나왔던 오분류 응답 하나를 놓쳤다. 계산 과정은 [`docs/02-measurement.md`](docs/02-measurement.md)와 [`docs/task1/02-measurement.md`](docs/task1/02-measurement.md), 항목별 한계는 [`docs/decisions/`](docs/decisions/)에 있다.
> 두 과제 모두 평가 문항이 적어 몇 문항 차이는 우연일 수 있다. 등급 정확도를 뺀 나머지 평가의 문항은 코드를 쓴 사람이 직접 만들었다.

### 향후 개선

결과 보고서에 적어 둔 개선 항목에서 추렸다. 아직 하지 않았다.

- 과제 1: 하지 않은 조치를 했다고 주장하는 답을 검수에서 걸러내기, 대화 이력의 사실을 코드로 뽑아 프롬프트에 넣기, LLM 생성 길이 제한하기, HTTP 호출을 비동기로 바꾸기, 조사 단계를 서브에이전트로 나누기.
- 과제 2: 등급의 하한을 정할 때 개요가 있는 사례만 쓰기, 설명이 짧으면 사례 다수결을, 길면 기준표 판정을 더 반영하기, 위원회 결정서의 사유를 검색해 근거로 쓰기(RAG), 임베딩 검색에 키워드 검색(BM25) 섞기.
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
| [`docs/decisions/`](docs/decisions/) | 결정 기록 18건. 항목마다 한계와 트레이드오프를 적었다 |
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
- 10/20 오전에 과제 1 개선 항목 1~5를 넣고, 오후에 반복 측정을 마친 뒤 16:20에 과제 2로 전환했다([`docs/01-plan.md`](docs/01-plan.md)).
