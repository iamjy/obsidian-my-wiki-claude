---
title: Index
date: 2026-05-09
tags: [meta, index]
type: reference
status: active
source: n/a
related: []
---

# Index

Master catalog of every note in the vault. Update on every note creation or rename. See `CLAUDE.md` for the entry format and section ordering.

## Concepts

- [[embedded-bringup]] — 부팅이 안 되는 보드를 받아 기본 동작 수준까지 드라이버를 살리는 작업. 임베디드 제품 개발 6단계 중 2단계이자 야근 빈도 1위 구간.
- [[decision-support-agent]] — Q&A 챗봇을 넘어 KPI를 움직이는 개선안까지 생성하는 AI 에이전트 클래스. KPI–Driver–Lever + Semantic MCP + 결정론/컨텍스트 2-layer.
- [[hardware-in-the-loop-simulation]] — 가상/실차 데이터로 ECU를 검증하는 표준 방법론. SDV 시대엔 실차 로우 데이터 Direct Injection + Python API 기반 24시간 CI/CD 파이프라인으로 진화.
- [[intelligent-sensor]] — 신호처리·저장·통신·판단을 센서에 내장해 잡음 줄이고 의미 있는 정보만 전송하는 분산 구조 (ETRI 동향).
- [[mipi-d-phy]] — MIPI 물리 계층의 사실상 표준. 클럭/데이터 차동·DDR, LP/HS 모드 칩 내 전환, DSI/CSI-2의 D-PHY는 거의 동일(차이는 DSI Data Lane 0 양방향).
- [[on-device-ai]] — 디바이스 위에서 직접 AI 추론을 수행하는 접근. 통신 지연·안정성을 해결하기 위한 모델 경량화·하드웨어 최적화·시스템 SW 포팅.
- [[persistent-compounding-wiki]] — A wiki the LLM keeps current across sources, so cross-references and synthesis accumulate rather than being re-derived per query.
- [[physical-ai]] — 인식·판단·행동을 잇는 전 주기 AI. WEF 4구성요소·5계층 스택, ETRI의 시뮬·온디바이스 두 축, e4ds의 인간-기계 상호작용 설계 명제로 다층 정의.
- [[physical-ai-sensors]] — 피지컬 AI의 감각(Perception) 슬롯. 시각·청각·촉각·위치/동작·환경 5범주 + 센서 퓨전 + 도메인별 조합.
- [[sdv-software-defined-vehicle]] — '바퀴 달린 스마트폰'. OTA로 출고 후에도 진화하며, 가치 결정 지점이 도로 위에서 코드 위로 이동. 진짜 병목은 검증.
- [[semantic-layer]] — 회사 업무 언어를 데이터에 매핑하는 결정론적 메타데이터 계층. 텍스트-투-SQL의 천장을 우회하는 2026년 컨센서스 해법. AI 에이전트가 새 소비자.
- [[sensor-architecture]] — '센서 개수' 시대를 끝내는 시스템 설계 언어. 좌표·시간·지연·품질·안전 5축을 동시에 다룬다. 휴머노이드의 통합 경쟁 기준.
- [[simulation-based-learning]] — 가상 환경에서 강화학습을 반복해 정책을 획득하는 접근. 현실 데이터의 비용·안전·극단 상황 한계를 극복.
- [[world-foundation-model]] — 물리 법칙을 모델 차원에서 학습한 파운데이션 모델 (예: NVIDIA Cosmos). sim-to-real 갭의 모델 측 보완 축.

## References

- [[cube]] — 대표적인 오픈소스 시멘틱 레이어 도구. YAML 코드형(Cube + View). HEARTCOUNT 디시전 에이전트의 시멘틱 백엔드.
- [[etri]] — 한국전자통신연구원. 본 위키에 기록된 피지컬 AI 사례 두 건의 주체.
- [[heartcount]] — 하트카운트. 셀프 서비스 AI 데이터 분석 도구 회사. KPI–Driver–Lever + Semantic MCP 기반 디시전 에이전트(ODA)를 제품화.
- [[infineon]] — 인피니언. NVIDIA Holoscan 센서 브리지와 통합되는 MCU·에너지 관리·안전 부품 공급. 휴머노이드 센서 아키텍처 사례의 한 축.
- [[national-instruments]] — NI(National Instruments). 자동차 ECU 검증 시장의 글로벌 표준. VeriStand·PXI·SLSC 플랫폼으로 SDV HIL 솔루션 제공.
- [[nvidia]] — Jetson Thor·Omniverse·Isaac(+Sim)·Cosmos·Holoscan Sensor Bridge·Halos를 통해 피지컬 AI 스택 전 영역의 백본. 인피니언/TI/ST 등 부품사들의 공통 통합 플랫폼.
- [[stmicroelectronics]] — ST마이크로일렉트로닉스. 휴머노이드 데모 '카이(Kai)'와 멀티센서 비전 모듈로 휴머노이드의 엣지 추론·신경계 통합 설계의 단적인 사례.
- [[texas-instruments]] — TI. mmWave 레이더 + Sitara 산업 프로세서로 환경 인식 센서 융합의 카메라 보완재 공급.

## Projects

_(none yet)_

## Ingests

- [[2026-05-10-heartcount-decision-agent-semantic-mcp]] — HEARTCOUNT 웨비나(2026-05-08, 양승준 대표·부답인 PM). Q&A 챗봇을 넘어 KPI를 움직이는 의사결정 AI 에이전트(ODA) 설계 전략 + 보험 '과지급률' 데모.
- [[2026-05-10-physical-ai-sensors-2-environment-edge]] — e4ds 배종인 기자. 시리즈 ②편. 환경 인식 센서 융합(TI mmWave+엔비디아) + 엣지 추론(ST 카이) + 지능형 센서(ETRI 동향). 새 공식: '센서(퓨전)→엣지 추론→즉시 제어'.
- [[2026-05-10-physical-ai-sensors-1-architecture]] — e4ds 배종인 기자. 새 시리즈 '피지컬 AI와 센서' ①편. 휴머노이드를 통합 성적표로 보고 '센서 개수 → 센서 아키텍처' 전환을 선언. 인피니언+엔비디아 사례.
- [[2026-05-09-sdv-hil-verification-pipeline]] — e4ds 명세환 기자. 한국 NI/테크웨이즈의 '실전형 HIL' — Direct Injection·Python API 24시간 CI/CD·SLSC Fault Injection·ISO 26262/21434 자동화.
- [[2026-05-09-mipi-d-phy-basics]] — Macnica Lattice Terakoya. MIPI D-PHY의 구성·DSI/CSI-2 차이(Data Lane 0 양방향)·LP/HS 모드·LVDS 비교.
- [[2026-05-09-embedded-bringup-process]] — Austin Kim 블로그. 임베디드 제품 개발 6단계와 보드 브링업의 정의·ARM 기반 기술 흐름·첫 부팅 성공률 < 10%.
- [[2026-05-09-physical-ai-industry-future-1-human-machine-interaction]] — e4ds 연재 ①편. 피지컬 AI 정의·4구성요소·5계층 스택과 인간-기계 상호작용 설계 명제.
- [[2026-05-09-physical-ai-industry-future-3-sensors]] — e4ds 연재 ③편. 센서를 피지컬 AI의 감각 기관으로 분류·해부.
- [[2026-05-09-physical-ai-simulation-on-device]] — ETRI 정영준 본부장이 'Physical AI Frontier 2026'에서 발표한 피지컬 AI의 두 축(시뮬레이션·온디바이스) 논의.
- [[2026-05-09-llm-wiki-core-idea]] — The core idea section of `llm-wiki.md`: an LLM-maintained wiki as a persistent, compounding artifact that sits between the user and raw sources.

## Logs

- [[log]] — Chronological activity record (`logs/log.md`).
