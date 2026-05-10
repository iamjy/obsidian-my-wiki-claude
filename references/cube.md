---
title: Cube
date: 2026-05-10
tags: [cube, semantic-layer, open-source, headless-bi, semantic-as-code]
type: reference
status: active
source: n/a
related: ["[[semantic-layer]]", "[[decision-support-agent]]", "[[heartcount]]", "[[2026-05-10-heartcount-decision-agent-semantic-mcp]]"]
---

# Cube

대표적인 **오픈소스 시멘틱 레이어** 도구. YAML 중심의 코드형 정의를 사용하는 [[semantic-layer#역사 — 누가 소비자였나|Semantic-as-Code]] 계보(LookML → 현 세대)에 속한다 ([[2026-05-10-heartcount-decision-agent-semantic-mcp]]).

## 개념 구조

| 단위 | 의미 |
|---|---|
| **Cube** | 물리 테이블 1개에 매핑되는 시멘틱 정의 단위 |
| **View** | 외부 소비자(BI / AI 에이전트)에게 노출되는 인터페이스. 어떤 Cube들이 어떻게 결합되어 보이는지 정의 |

각 Cube에는 다음이 정의된다.
- **Joins** — 다른 Cube와 어떤 컬럼으로 조인할지.
- **Dimensions** — 차원 변수.
- **Measures** — 매저(카운트·합계·비율 같은 KPI 공식).
- **Pre-aggregations** — 자주 쓰는 집계를 미리 말아 놓는 캐시 규칙.

[[heartcount|HEARTCOUNT]]의 보험 데모에서는 `Accident`(사고 트랜잭션)·`Payment` 등의 Cube를 정의하고, View로 외부에 노출하는 방식이 시연됐다.

## HEARTCOUNT 데모에서 확인된 강점/약점

- **강점**: 집계 매트릭(KPI) 중심의 시멘틱 정의가 명확. 에이전트가 슈도 쿼리(시멘틱 쿼리 플랜)만 작성하면 결정론적으로 SQL 컴파일·실행. 정확도 100% 수준 달성 (HEARTCOUNT 자체 43문항 실험).
- **약점**: 시멘틱이 **집계 매트릭 중심**이라, **단순 SELECT 조회**(low complexity)에서는 strict accuracy가 오히려 낮게 나오는 경향. HEARTCOUNT는 [[decision-support-agent#4단계 에이전트 루프 (HEARTCOUNT 데모)|에이전트 루프 내 자가 보정·재시도]]로 이를 메움.

## 다른 시멘틱 도구와의 위치

- 같은 계보: dbt Semantic Layer, LookML.
- 비교 실험: **dbt Labs의 2026년 4월 실험**에서 시멘틱 레이어 기반 SQL 생성이 DDL-only TTS(84%)보다 높은 정확도(100%)를 기록 — Cube를 직접 쓴 것은 아니지만 같은 시멘틱 레이어 카테고리를 검증.

## 출처

- [[2026-05-10-heartcount-decision-agent-semantic-mcp]] — HEARTCOUNT 웨비나(2026-05-08).
