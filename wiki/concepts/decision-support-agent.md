---
title: 의사결정 지원 AI 에이전트 (Decision Support Agent)
date: 2026-05-10
tags: [decision-support, ai-agent, kpi, semantic-mcp, kpi-driver-lever, decision-log, human-in-the-loop]
type: concept
status: active
source: n/a
related: ["[[semantic-layer]]", "[[heartcount]]", "[[cube]]", "[[agentic-ai]]", "[[2026-05-10-heartcount-decision-agent-semantic-mcp]]", "[[2026-05-14-cpu-resurgence-agentic-ai-inference]]"]
---

# 의사결정 지원 AI 에이전트 (Decision Support Agent)

질의응답을 넘어 **KPI를 움직이는 개선안까지 생성**하는 AI 에이전트 클래스. [[heartcount|HEARTCOUNT]]가 ODA(=Decision Agent) 라는 이름으로 제품화한 형태가 본 위키의 1차 사례 ([[2026-05-10-heartcount-decision-agent-semantic-mcp]]).

## '사람 분석가'가 하는 일을 3단계로 분해

| 단계 | 사람 분석가 | LLM/에이전트의 현 상태 |
|---|---|---|
| 1. 질문 의도·맥락 이해 | 자연스럽게 수행 | LLM이 이미 잘함 |
| 2. **정확한 정량 근거 확보** | DB 스키마·관행·제약 이해해 SQL 추출 | **진짜 병목** — 텍스트-투-SQL은 천장에 막힘 |
| 3. 근거 종합 → 실행 가능 개선안 | 통제 가능 변수로 짠 개선안 제출 | 일반 에이전트가 약한 영역 — 분석 경로 필요 |

2단계는 [[semantic-layer|시멘틱 레이어]] 도입으로, 3단계는 **KPI–Driver–Lever** 같은 분석 경로 정의로 푼다.

## HEARTCOUNT 디시전 에이전트의 4가지 설계 원칙

1. **No 복잡한 ontology** — 경량 온톨로지로 충분.
2. **No 문서 중심 RAG** — 정형 데이터 기반.
3. **No 텍스트-투-SQL 의존** — Semantic MCP로 결정론적 컴파일.
4. **기존 데이터 자원 활용** — DW·BI·SQL 히스토리를 입력으로.

산출물 두 가지:
- 정형 데이터 기반의 **정확한 답변** (가장 어렵고 가장 중요).
- **KPI 개선 계획**.

## KPI–Driver–Lever 프레임

HEARTCOUNT 고유의 분석 경로 모델. 시멘틱 레이어에 미리 정의해 두면 에이전트가 자의적 분석 대신 비즈니스가 합의한 경로를 따라간다.

| 개념 | 의미 | 예 (보험사) |
|---|---|---|
| **KPI** | 추적 대상 지표 | 과지급률, 손해율 |
| **Driver** | KPI에 직간접 영향을 주는 변수 | 비급여 항목 / 심사 담당자 / 보상 조직 / 심사 방식 |
| **Lever** | Driver 중 **통제 가능한** 수단 | 저성과 담당자를 피어 그룹과 비교해 식별 |

핵심은 Lever가 "그냥 통제 가능한 변수"가 아니라 **근거를 가진 식별** 이라는 점 — 비슷한 조건의 피어 그룹과 비교해야 "왜 이 사람이 문제인가"의 답이 나온다.

## 아키텍처 — Semantic MCP

```
[Consumption]   AI Agent
                   ↑  (탐색·실행)
[Interface]    Semantic MCP Server  ──── 시멘틱 레이어를 MCP 툴로 노출
                   ↑
[Definition]   KPI 공식 + KPI–Driver–Lever 관계
[Execution]    Pseudo SQL → SQL 컴파일/실행 → 결과 검증
```

**Semantic MCP** = 시멘틱 레이어를 [MCP](https://modelcontextprotocol.io) 서버 형태로 노출해, 에이전트가 표준 MCP 툴 호출로 시멘틱 메타·집계 결과를 얻을 수 있게 하는 접근. [[cube|Cube]] 같은 시멘틱 도구가 결정론적으로 SQL 컴파일을 담당.

## 좌-우 2-Layer 구조

| 좌 — Deterministic | 우 — Flexible / Contextual |
|---|---|
| 시멘틱 레이어 | 컨텍스트 레이어 (RAG/그래프) |
| 결정론적 작동 | 확률적 작동 |
| 모르면 답을 안 내놓음 (no hallucination) | SQL 히스토리·디시전 로그 등 보조 컨텍스트 |
| 동일 질문 → 동일 답변, 감사 추적 가능 | 오류 가능성 사용자에게 고지 |
| **반석** | **실험적** |

설계 원칙: **"비전문 실무자에게는 모르면 안 하는 AI가 모르면 틀린 답 내놓는 AI보다 낫다."** 좌 영역이 반석이 된 다음에야 우 영역의 실험이 의미를 갖는다.

## 4단계 에이전트 루프 (HEARTCOUNT 데모)

1. **Explore (탐색)** — Semantic MCP 툴로 시멘틱 메타 탐색. 어떤 KPI·Driver·Lever가 있나.
2. **Structure (구조화)** — **슈도 쿼리 (시멘틱 쿼리 플랜)** 작성. 실제 SQL이 아니라 measure·time variable·정렬 순서 같은 축약 스키마.
3. **Execute & Self-correct** — 시멘틱 도구가 결정론적으로 SQL 컴파일·실행. 에러 메시지 보고 에이전트가 자가 보정 후 retry.
4. **Interpret (해석)** — 네러티브 + 차트 생성, 추가 드릴다운 제안.

## Y가 없는 정형 데이터의 한계

정형 데이터는 **what / when / who / how-much**만 기록 — **Y(왜)는 없음**. 사후 로그만으로 원인을 찾으면 "사실은 맞지만 의도와는 어긋난 sober한 허구"가 발생한다.

예시 (보험): 저성과 보상 담당자가 사실은 민원 많은 지역 담당이라 부서장 승인 후 빨리 지급해야 했음 → DB에 안 잡힘 → 에이전트는 "이 사람이 문제"라는 잘못된 결론 가능.

### 보완 — Decision Log

결정의 **맥락**을 별도로 기록(=Decision Log)해 컨텍스트 레이어에 넣고, 다음 의사결정에 입력으로 사용. 결정 자체가 아니라 **결정의 맥락**을 기록하는 것이 핵심.

## 피드백 루프 — 시멘틱 레이어를 반자동으로 키우기

- 데이터 사용 주체는 에이전트만이 아님 — 기존 BI/SQL 사용 로그에서 새 디멘션·바뀐 포뮬러를 캡처.
- **Human-in-the-loop**: 자동 추출한 초안을 현업/데이터 팀이 컨펌 후 시멘틱으로 승격.
- 모호한 용어("지급액 = 승인된 금액? 실지급?")는 에이전트가 자의적으로 결정하지 말고 사용자에게 되묻기.

## 운영 도입 — 단계별 절차 (Q&A에서 정리)

1. **처음부터 전사 표준화 시도 금지** — 핵심 KPI 1개부터.
2. 기존 자산 수집 (DW DDL · 대시보드 · SQL · 지표 정의서).
3. 반자동 시멘틱 모델링.
4. 현업 + 데이터 팀 검증 (계산식·메타·디스크립션). 컨플릭트 → 반복.
5. 운영 셋업: 컨텍스트 레이어, 피드백 루프, 권한, 검증 규칙.
6. MCP 툴 정의로 에이전트 연결.

## 기존 대시보드와의 관계

대시보드 대체가 아님 — **반복 조회는 대시보드가 여전히 최선**. 에이전트가 추가하는 가치:

- 임계 기반 **이상 탐지** (KPI가 기준을 넘으면 에이전트가 먼저 감지).
- 임시 대시보드 요청 없이 **즉석 원인 탐색**.
- **엑셀 가공 없이** 데이터 추출.
- 보고서·회의 준비 시간 단축.

기존 자산은 갈아엎히는 게 아니라 **시멘틱 반자동화의 입력**이 된다.

## 출처

- [[2026-05-10-heartcount-decision-agent-semantic-mcp]] — HEARTCOUNT 웨비나(2026-05-08, 양승준 대표 + 부답인 PM, 보험 '과지급률' 데모 포함).
