---
title: 온디바이스 AI
date: 2026-05-09
tags: [on-device-ai, edge-ai, model-compression, latency, physical-ai]
type: concept
status: active
source: n/a
related: ["[[physical-ai]]", "[[simulation-based-learning]]", "[[etri]]", "[[nvidia]]", "[[stmicroelectronics]]", "[[mobilint]]", "[[npu-neural-processing-unit]]", "[[agentic-ai]]", "[[embedded-bringup]]", "[[sdv-software-defined-vehicle]]", "[[hardware-in-the-loop-simulation]]", "[[intelligent-sensor]]", "[[sensor-architecture]]", "[[2026-05-09-physical-ai-simulation-on-device]]", "[[2026-05-09-physical-ai-industry-future-1-human-machine-interaction]]", "[[2026-05-09-embedded-bringup-process]]", "[[2026-05-09-sdv-hil-verification-pipeline]]", "[[2026-05-10-physical-ai-sensors-2-environment-edge]]", "[[2026-05-14-mobilint-inference-edge-shift]]", "[[2026-05-14-cpu-resurgence-agentic-ai-inference]]"]
---

# 온디바이스 AI

AI 추론을 클라우드가 아닌 디바이스(로봇·웨어러블·모바일) 위에서 직접 수행하도록 설계하는 접근. [[physical-ai]]의 두 핵심 축 중 하나.

## 왜 필요한가

대형 모델 시대에 클라우드 의존도가 높아졌으나, 로봇·이동형 기기에서는 다음이 치명적이다:

- **통신 지연.** 네트워크 왕복 시간이 곧 행동 지연이 되어, 실시간성이 요구되는 제어 루프를 깨뜨림.
- **안정성.** 무선 네트워크는 끊길 수 있고, 끊긴 순간 시스템이 멈추거나 오작동.
- (프라이버시·전력 측면도 일반적으로 거론되나, 본 출처에서는 통신 지연과 안정성을 핵심 동기로 제시.)

### 시장 측 동기 — 학습에서 추론으로

기술적 동기와는 다른 층위에서 같은 방향을 가리키는 시장 명제가 추가로 들어왔다 ([[2026-05-14-mobilint-inference-edge-shift]]). 신동주 [[mobilint|모빌린트]] 대표는 **지난 10년간 데이터센터 학습 중심이던 AI 반도체 경쟁이, 지난해 기준 학습 ≈ 추론 시장 규모로 균형 도달했고, 가치 생성이 산업 현장 추론 단계로 이동했다**고 정리한다. 생성형 AI → [[agentic-ai|에이전트 AI]] 흐름이 이 이동을 가속한다. 즉 본 페이지의 기술적 동기(지연·안정성)와 시장 동기(추론으로의 가치 이동)가 같은 결론 — **추론은 엣지·온디바이스로 내려온다** — 으로 수렴한다.

추론 이동이 만든 무게중심 변화는 **두 방향으로 갈라진다**: (1) 본 페이지가 다루는 **엣지·온디바이스 추론**(NPU·전용 가속기), (2) 그 보완 축인 **데이터센터 추론**([[agentic-ai|에이전트 AI]] 오케스트레이션 = CPU + AMX 같은 행렬 명령어셋 + 시스템 경쟁). 두 답안은 같은 시장 명제의 두 면이며, 후자는 [[agentic-ai]] 페이지가 깊이 다룬다 ([[2026-05-14-cpu-resurgence-agentic-ai-inference]]).

## 구현 요소

[[2026-05-09-physical-ai-simulation-on-device]]에 따르면 [[etri]]는 다음 세 가지를 병행한다.

1. **모델 경량화** — 대형 모델을 디바이스에 맞게 압축·증류·양자화.
2. **하드웨어별 최적화** — 타깃 NPU/AP에 맞춘 커널·연산자 매핑.
3. **시스템 소프트웨어 포팅** — OS·드라이버·런타임 레벨 통합. 이 작업은 보드가 일단 살아 있어야 가능하므로, 그 전제 단계인 [[embedded-bringup]]이 온디바이스 AI 스택의 최하층 인프라가 된다.

## 엣지 AI 하드웨어 사례

[[2026-05-09-physical-ai-industry-future-1-human-machine-interaction]]이 저전력·고성능 엣지 플랫폼으로 제시한 사례.

- **[[nvidia]] Jetson Thor** — 로봇용 고성능 엣지 AI 가속기.
- **퀄컴 QCS 시리즈** — 로봇·드론용 저전력 SoC 라인.
- **[[mobilint]] ARIES / REGULUS** — 한국 팹리스 NPU. ARIES는 호스트 CPU에 붙는 가속기, REGULUS는 NPU+CPU+ISP+코덱+DSP+I/O를 통합한 스탠드얼론 SoC. AICC 음성 워크로드에서 GPU 대비 성능 4∼배 개선·관제 CCTV·산불 감시·사족 로봇 순찰 등 응용 ([[2026-05-14-mobilint-inference-edge-shift]]).

이들은 LLM/VLM 같은 큰 모델을 디바이스 위에서 실행해야 하는 [[physical-ai]]의 신경망(Connectivity) 슬롯을 채운다. 칩 자체의 설계 원리는 [[npu-neural-processing-unit]] 페이지가 깊이 다룬다 — 본 페이지의 구현 요소 3가지(모델 경량화·하드웨어별 최적화·시스템 SW 포팅)와 같은 사고를 **공급자 측 풀스택 최적화**로 정리한 자매 페이지.

## ETRI 시각장애인 안내 사족 보행 로봇 사례

- 비전-언어 모델로 주변 환경 인식 + 사용자에게 필요한 정보만 선별해 전달.
- 초기에는 응답까지 수 초 소요.
- 온디바이스 최적화 적용 후 실시간성 점진적 개선.

## ST 휴머노이드 '카이(Kai)' 사례

[[2026-05-10-physical-ai-sensors-2-environment-edge]]가 소개한 [[stmicroelectronics|ST]] 데모 휴머노이드 '카이(Kai)'.

- **500개 이상 ST 부품**(MCU·센서·모터 드라이버·PMIC) 으로 구성.
- **모든 연산을 엣지에서 처리** → 외부 서버 없이 실시간 AI 추론.
- 카메라 → **17개 관절 랜드마크** 분석 → **듀얼 암 즉시 제어**.
- ST 엔지니어 멘트: **"휴머노이드는 지연 시간이 곧 안전과 직결된다 — 엣지 AI 성능 자체가 핵심 경쟁력."**

본 페이지가 "통신 지연·안정성"으로 제시했던 동기가 휴머노이드 도메인의 안전 명제로 직결되는 사례. 동시에, 엣지화는 더 빠른 칩 한 개의 문제가 아니라 **성능·전력·인터페이스·기능안전·보안의 다축 동시 설계** 문제임을 ST 인터뷰가 분명히 한다.

연관 흐름: 추론을 보드 너머 센서 안까지 밀어내는 [[intelligent-sensor|지능형 센서]] 변형, 그리고 5축 시스템 설계 언어로서의 [[sensor-architecture|센서 아키텍처]].

## 시스템적 함의

모터 제어보다 AI 연산이 배터리 소모의 주요 원인이 되는 사례가 보고됨 ([[2026-05-09-physical-ai-simulation-on-device]]). 더 강한 하드웨어 투입만으로는 해결되지 않으며, AI 연산·전력·열·실시간성을 함께 고려한 **시스템 설계**가 필요.

## 출처

- [[2026-05-09-physical-ai-simulation-on-device]] — ETRI 시각장애인 안내 사족 보행 로봇 사례.
- [[2026-05-09-physical-ai-industry-future-1-human-machine-interaction]] — NVIDIA Jetson Thor / 퀄컴 QCS 사례.
- [[2026-05-10-physical-ai-sensors-2-environment-edge]] — ST 카이 휴머노이드 사례, 엣지화의 다축 요건.
- [[2026-05-14-mobilint-inference-edge-shift]] — 시장 측 동기(학습 → 추론, 가치 생성의 엣지 이동), 모빌린트 ARIES/REGULUS 하드웨어 사례, 풀스택 최적화 명제의 [[npu-neural-processing-unit|NPU]] 자매 페이지 연결.
- [[2026-05-14-cpu-resurgence-agentic-ai-inference]] — 같은 추론 전환 명제의 **데이터센터 측 답안**(CPU + AMX, [[agentic-ai]] 오케스트레이션). 본 페이지(엣지 답안)와 짝.
