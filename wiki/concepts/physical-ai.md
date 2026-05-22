---
title: 피지컬 AI (Physical AI)
date: 2026-05-09
tags: [physical-ai, robotics, embodied-ai]
type: concept
status: active
source: n/a
related: ["[[simulation-based-learning]]", "[[on-device-ai]]", "[[physical-ai-sensors]]", "[[sensor-architecture]]", "[[world-foundation-model]]", "[[npu-neural-processing-unit]]", "[[agentic-ai]]", "[[etri]]", "[[nvidia]]", "[[infineon]]", "[[mobilint]]", "[[sdv-software-defined-vehicle]]", "[[hardware-in-the-loop-simulation]]", "[[2026-05-09-physical-ai-simulation-on-device]]", "[[2026-05-09-physical-ai-industry-future-1-human-machine-interaction]]", "[[2026-05-09-physical-ai-industry-future-3-sensors]]", "[[2026-05-09-sdv-hil-verification-pipeline]]", "[[2026-05-10-physical-ai-sensors-1-architecture]]", "[[2026-05-14-mobilint-inference-edge-shift]]", "[[2026-05-14-cpu-resurgence-agentic-ai-inference]]"]
---

# 피지컬 AI (Physical AI)

물리 세계에서 인식하고 판단해 행동으로 연결되는 **전 주기 AI**. 이미지·텍스트만 다루는 인식 AI와 달리, 센서 입력 → 모델 추론 → 액추에이터 출력의 폐쇄 루프 안에서 작동해야 한다.

## 공식 정의 (WEF / SPRi)

세계경제포럼(WEF)과 소프트웨어정책연구소(SPRi)는 피지컬 AI를 **"인간처럼 현실 세계를 인식하고 자율적으로 판단·행동하며 환경과 유기적으로 상호작용하는 지능형 시스템"**으로 정의한다 ([[2026-05-09-physical-ai-industry-future-1-human-machine-interaction]]). 단순히 AI를 기계에 탑재하는 수준을 넘어, 지능이 물리적 형태를 갖추고 현실을 움직이는 단계로의 진화를 의미한다.

## 정의의 범위

- **인식·판단·행동의 통합.** 단일 모듈이 아니라 시스템 차원의 문제.
- **물리적 제약 하의 실행.** 통신 지연, 배터리, 안전, 실시간성 같은 비-AI 제약이 설계의 1차 요건이 된다.
- **하드웨어·소프트웨어·모델의 동시 진화.** "AI 모델 + 반도체 + 시스템 SW가 함께 움직여야 한다." 한 축이라도 부족하면 전체 시스템이 무너진다 — [[etri]] 정영준 본부장 ([[2026-05-09-physical-ai-simulation-on-device]]).

## 구성요소 4가지

[[2026-05-09-physical-ai-industry-future-1-human-machine-interaction]]에 정리된 분해.

| 요소 | 역할 | 본 위키의 깊이 페이지 |
|---|---|---|
| 두뇌 (Cognitive Control) | 상황 이해·작업 계획. LLM/VLM 기반(아래 별도 섹션). | — |
| 감각 (Perception) | 컴퓨터 비전·LiDAR·촉각 센서로 환경 인식. | [[physical-ai-sensors]] |
| 신경망 (Connectivity) | 엣지 컴퓨팅·온디바이스 AI로 실시간 반응성 확보. | [[on-device-ai]] |
| 행동 (Mobility) | AI 판단에 따라 물리적 움직임을 실행하는 제어 시스템. | — |

## 기술 진화 3단계

피지컬 AI의 등장은 로봇 기술을 다음 3단계로 재배치한다 ([[2026-05-09-physical-ai-industry-future-1-human-machine-interaction]]). **세 단계는 상호 대체가 아닌 보완 관계**이며, 피지컬 AI는 기존 자동화 툴킷을 확장해 이전에는 불가능했던 영역까지 지능화를 실현한다.

1. **규칙 기반 자동화** — 정형화된 작업 반복 수행. 예: 자동차 조립 라인의 용접 로봇.
2. **훈련 기반 자동화** — 시뮬레이션·실제 데이터로 학습. 예: 물류센터 부품 세트화.
3. **상황 기반 피지컬 AI** — 제로샷 학습으로 새로운 환경에 자율 대응. 예: 자율주행, 인간 협업.

## 5계층 기술 스택

WEF의 분석 ([[2026-05-09-physical-ai-industry-future-1-human-machine-interaction]] 인용).

1. **응용** — 자율주행, 휴머노이드, 산업 자동화 등 실제 사용 사례.
2. **시뮬레이션 / 훈련** — 가상 환경에서의 학습. [[simulation-based-learning]], [[world-foundation-model]].
3. **운영체제** — 로봇/디바이스 OS, 미들웨어.
4. **엣지 하드웨어** — [[on-device-ai]] 가속기 (예: [[nvidia]] Jetson Thor, 퀄컴 QCS, [[mobilint]] ARIES/REGULUS 같은 [[npu-neural-processing-unit|NPU]]).
5. **로봇 하드웨어** — 액추에이터·메커니즘.

## 인지 코어 — LLM과 VLM

피지컬 AI의 두뇌 자리에는 대규모 언어 모델(LLM)과 비전 언어 모델(VLM)이 들어선다. 이들은 단순 챗봇을 넘어 로봇이 인간 언어를 이해하고 시각 정보를 해석하며 복잡 작업을 수행하게 한다 ([[2026-05-09-physical-ai-industry-future-1-human-machine-interaction]]).

주요 학습 방식: 언어 기반 모방학습, 언어 지원 강화학습, 인-컨텍스트 학습(ICL), 단계별 사고(CoT).

LLM/VLM 위에 한 단 더 얹는 흐름이 [[agentic-ai|에이전트 AI]]다 — 로봇이 단일 응답을 내놓는 것이 아니라 '계획 → 도구 선택 → 검증·재시도'의 루프로 일을 완성하는 단계. 모빌린트 신동주 대표가 같은 시점에 "딥러닝 → 생성형 AI → 에이전트 AI" 흐름으로 자리잡고 있다고 정리했고 ([[2026-05-14-mobilint-inference-edge-shift]]), 같은 흐름이 데이터센터 측에서 CPU 재부상을 만들고 있다 ([[2026-05-14-cpu-resurgence-agentic-ai-inference]]).

## 성패를 가르는 두 축 (ETRI 관점)

[[2026-05-09-physical-ai-simulation-on-device]]에 따르면 피지컬 AI의 성패는 모델 크기·알고리즘이 아니라 다음 두 축에 달려 있다.

1. [[simulation-based-learning]] — 현실 데이터의 한계(비용·안전·극단 상황 데이터 부재)를 시뮬레이터 안에서 메우는 강화학습 파이프라인.
2. [[on-device-ai]] — 클라우드 의존을 줄이고 디바이스 위에서 지연 없이 실행되는 추론 스택.

두 축은 상호 보완적이다. 시뮬레이션만으로는 실제 환경의 즉각 반응성이 보장되지 않고, 온디바이스 최적화만으로는 학습 데이터 부족이 해결되지 않는다.

## 성공의 사회·조직 차원 (e4ds 편집자 관점)

ETRI의 기술적 두 축(시뮬·온디바이스)과 **층위가 다른** 명제. 기술이 갖춰진 뒤에도 성공을 결정하는 것은 사회·조직 차원의 설계라는 주장이다.

> "피지컬 AI 시대의 성공은 기술 도입의 속도가 아니라, 인간과 지능형 기계의 상호작용을 어떻게 설계하고 조직의 운영 모델을 혁신하는지에 달려 있다." ([[2026-05-09-physical-ai-industry-future-1-human-machine-interaction]])

병행 과제: 데이터 프라이버시, 노동 시장의 변화, 글로벌 기술 패권 경쟁.

## 응용 도메인

- 로봇 (사족 보행, 매니퓰레이터, 자율 이동체, 휴머노이드)
- 웨어러블 (보조 수트, 외골격, 헬스케어 디바이스)
- 모빌리티 (자율주행, 드론) — 자율주행 영역은 OTA로 끊임없이 진화하는 [[sdv-software-defined-vehicle|SDV]] 패러다임으로 빠르게 이동 중이며, 그 검증 인프라가 [[hardware-in-the-loop-simulation|HIL]].

## 출처

- [[2026-05-09-physical-ai-simulation-on-device]] — ETRI 발표 기반(기술적 성공 조건).
- [[2026-05-09-physical-ai-industry-future-1-human-machine-interaction]] — e4ds 연재 ①편(공식 정의·구성요소·진화 단계·스택·인간-기계 상호작용 명제).
- [[2026-05-09-physical-ai-industry-future-3-sensors]] — e4ds 연재 ③편(감각 슬롯의 깊이 페이지 [[physical-ai-sensors]]를 통해 연결).
