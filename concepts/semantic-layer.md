---
title: 시멘틱 레이어 (Semantic Layer)
date: 2026-05-10
tags: [semantic-layer, data-analytics, bi, metadata, semantic-as-code, headless-bi, ai-agent]
type: concept
status: active
source: n/a
related: ["[[decision-support-agent]]", "[[heartcount]]", "[[cube]]", "[[2026-05-10-heartcount-decision-agent-semantic-mcp]]"]
---

# 시멘틱 레이어 (Semantic Layer)

회사의 업무 언어에 담긴 **의미**를 데이터 위에 매핑해 주는 계층. "활성 고객 = 지난 90일간 1회 이상 로그인" 같은 조직-특정 정의를 기계가 결정론적으로 환원할 수 있게 만든다 ([[2026-05-10-heartcount-decision-agent-semantic-mcp]]).

## 왜 다시 중요해졌나 — 텍스트-투-SQL의 천장

LLM이 SQL을 직접 생성하는 **텍스트-투-SQL(TTS)** 은 2~3년간 학계·기업·대형 벤더가 시도했지만 정확도 실링에 부딪혔다. 특히 복잡한 스키마 위에서 신뢰할 수 있는 자동 답변이 어렵다.

2026년 초 업계 컨센서스가 형성됐다 — **"정형 데이터, 특히 복잡한 스키마에서 자동 답변하려면 시멘틱 레이어가 필요하다."**

DBT Labs의 2026년 4월 실험 (제한 조건):
- DDL-only TTS: **84%**
- 시멘틱 레이어 기반: **100%**

다만 컨센서스 다음의 숙제는 남는다 — **"고양이 목에 방울을 누가 다느냐"** = 정확한 시멘틱 레이어를 누가 만들고 유지하느냐.

## 구성 요소

| 구성 | 의미 |
|---|---|
| **Dimensions (차원)** | 누구·무엇·어디·언제 같은 범주형 변수 |
| **Measures / Metrics** | 합계·카운트뿐 아니라 두 숫자를 나누고 곱해 만든 파생 KPI |
| **Join paths** | 트랜잭션·디멘션 테이블 간 결합 규칙 |
| **Filters** | 자주 쓰는 필터 정의 |
| **Governance** | 누가 어떤 정보를 볼 수 있나 (권한) |
| **Performance** | Pre-aggregation·캐싱·머터리얼라이즈드 뷰 |

## 역사 — 누가 소비자였나

| 시기 | 형태 | 대표 |
|---|---|---|
| 1세대 BI | 자체 임베디드 시멘틱 모델로 비기술자 차트 | MicroStrategy 등 |
| OLAP 큐브 | 사전 집계 테이블 — 컴퓨팅 비쌌던 시기의 해법 | Oracle Essbase |
| 중앙 IT/BI 시멘틱 | 거버넌스 ↑, 민첩성 ↓ | 사내 BI 팀의 카탈로그 |
| **Semantic-as-Code** | YAML 중심, 버전 관리·배포 가능. **최초**: Looker의 LookML | LookML, [[cube\|Cube]], dbt Semantic Layer |
| **Headless BI** | 프레젠테이션 레이어 없는 BI = 어그노스틱 시멘틱 레이어 | (개념) |

소비자도 변해 왔다 — BI 컨설턴트/데이터 분석가 → 노트북 분석자 → **AI 에이전트**.

## 본질에 대한 한 가지 비판

벤더들은 ontology / knowledge graph / context graph / digital twin(Palantir) 등 다양한 용어로 차별화를 주장하지만, **본질은 메타데이터** — 데이터 잘 활용하기 위한 데이터에 대한 데이터일 뿐. 정말 중요한 것은:

1. **소비자가 누구인가** (사람 분석가? BI 도구? AI 에이전트?)
2. **거버넌스를 누가 책임지는가** (그렇지 않으면 6개월 후 아무도 안 쓰게 됨)

## 작동 방식 — 어떻게 결정론적인가

전형적인 시멘틱 레이어의 작동:

1. 사용자/에이전트가 의미 단위(매트릭·디멘션·필터)로 질문 표현.
2. 시멘틱 레이어는 그 의미를 **규칙 기반으로 컴파일**해 SELECT/WHERE/GROUP BY 등을 채운 SQL 생성.
3. 실행 결과는 **확률 기반이 아니라 결정론적** — 동일 질문에 동일 답변 보장.
4. 시멘틱 레이어를 거쳤으므로 **리니지/감사 추적(audit trail)** 이 자연스럽게 축적.

이 결정론성 덕분에, AI 에이전트의 환각이 들어올 자리가 좁아진다.

## AI 에이전트와의 결합 — Semantic MCP

[[2026-05-10-heartcount-decision-agent-semantic-mcp|HEARTCOUNT]]는 시멘틱 레이어를 **MCP 서버**로 노출하는 접근(=**Semantic MCP**)을 제시한다. 에이전트는 MCP 툴로 시멘틱 메타를 탐색해 **슈도 SQL(시멘틱 쿼리 플랜)** 을 만들고, [[cube|Cube]] 같은 도구가 이를 SQL로 컴파일해 실행한다. 자세한 구조는 [[decision-support-agent]]에서 다룸.

## 유지보수의 어려움 — 반자동화가 현실적

시멘틱 레이어는 만들기도 유지하기도 어렵다는 점이 전문가 사이에서도 인정되는 사실. 현실적 접근:

- 기존 자산(DW DDL · 대시보드 · BI · SQL 히스토리 · 지표 정의서)에서 **반자동 초안 생성**.
- 현업/데이터 팀의 **Human-in-the-loop 컨펌** 필수 — 완전 자동은 불가능.
- **컨텍스트 레이어 + 피드백 루프**로 운영 중에 점진적으로 확장.

## 출처

- [[2026-05-10-heartcount-decision-agent-semantic-mcp]] — HEARTCOUNT 웨비나(2026-05-08, 양승준 대표).
