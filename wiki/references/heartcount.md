---
title: HEARTCOUNT (하트카운트)
date: 2026-05-10
tags: [heartcount, ai-analytics, bi, semantic-layer, decision-agent]
type: reference
status: active
source: n/a
related: ["[[semantic-layer]]", "[[decision-support-agent]]", "[[cube]]", "[[2026-05-10-heartcount-decision-agent-semantic-mcp]]"]
---

# HEARTCOUNT (하트카운트)

실무자의 데이터 분석을 돕는 **셀프 서비스 AI 데이터 분석 도구** 회사. 본 위키 안에서는 [[semantic-layer|시멘틱 레이어]]를 기반으로 **KPI를 움직이는 [[decision-support-agent|의사결정 지원 AI 에이전트]]** 를 설계·제품화한 1차 사례로 등장한다 ([[2026-05-10-heartcount-decision-agent-semantic-mcp]]).

## 제품 라인

| 제품 | 성격 |
|---|---|
| **HEARTCOUNT (벡터 버전)** | 셀프 서비스 AI 데이터 분석 툴. 모든 기능 무제한 무료. |
| **HEARTCOUNT ABI** | AI 분석 + 대시보드 통합 솔루션. 지표 모니터링을 넘어 실무자가 데이터에서 직접 답을 찾는 조직 지향. |
| **HEARTCOUNT Decision Agent (ODA)** | 본 ingest의 핵심. KPI–Driver–Lever + Semantic MCP 기반의 의사결정 지원 에이전트. 사업 막 시작 단계. |

## 본 위키 등장 인물

- **양승준** — 대표. 웨비나 세션 1 발표자. Semantic Layer / Semantic MCP / Decision Agent 설계 전략 발표.
- **부답인** — Decision Agent PM. 웨비나 세션 2의 보험 '과지급률' 데모 진행.
- **정선화** — 웨비나 진행자.

## 핵심 기술 선택

- **시멘틱 레이어 도구**: [[cube|Cube]]를 실험적으로 채택 (오픈소스 시멘틱 도구).
- **에이전트 인터페이스**: **Semantic MCP** — 시멘틱 레이어를 MCP 서버로 노출.
- **분석 경로 모델**: **KPI–Driver–Lever** (회사 고유 프레임).
- **모델**: 인하우스 환경 가정 — 데모는 OpenAI GPT 미니 모델 수준.

## 회사가 던지는 메시지

> "Q&A 챗봇을 넘어 KPI를 움직이는 의사결정 AI 에이전트로."

> "비전문 실무자에게는 모르면 안 하는 AI가 모르면 틀린 답 내놓는 AI보다 낫다." — 양승준 (디시전 에이전트의 결정론적 좌-층 설계 원칙)

## 출처

- [[2026-05-10-heartcount-decision-agent-semantic-mcp]] — HEARTCOUNT 웨비나(2026-05-08, YouTube).
