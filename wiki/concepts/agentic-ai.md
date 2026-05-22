---
title: 에이전트 AI (Agentic AI)
date: 2026-05-14
tags: [agentic-ai, agent, cpu-orchestration, ai-inference, data-center, agent-loop]
type: concept
status: active
source: n/a
related: ["[[on-device-ai]]", "[[npu-neural-processing-unit]]", "[[physical-ai]]", "[[decision-support-agent]]", "[[mobilint]]", "[[intel]]", "[[netapp]]", "[[2026-05-14-cpu-resurgence-agentic-ai-inference]]", "[[2026-05-14-mobilint-inference-edge-shift]]"]
---

# 에이전트 AI (Agentic AI)

단일 입력-출력 응답을 넘어, **계획·도구 호출·검증을 반복**하며 업무를 완성하는 AI 시스템 구조. 단순 챗봇형 생성형 AI와 워크로드 형태가 다르며, 그 차이가 곧 **AI 인프라 설계의 재배치**를 만든다 ([[2026-05-14-cpu-resurgence-agentic-ai-inference]]).

## 챗봇형 vs 에이전트형 — 워크로드 형태

| 구분 | 워크로드 흐름 |
|---|---|
| 챗봇형 생성형 AI | **입력 정리(CPU) → 답변 생성(GPU) → 후처리(CPU)** — 짧은 직선 구조. |
| 에이전트 AI | **계획 수립 → 도구 선택 → 웹/DB 조회 → API 호출 → 코드 실행 → 결과 검증·재시도** — 반복 루프. |

에이전트형은 한 번의 LLM 추론이 아니라 **루프**다. 각 단계마다 도구 호출과 데이터 이동이 끼어 들고, 단계 사이를 잇는 작업이 워크로드의 큰 비중을 차지한다.

## CPU 오케스트레이터 명제

에이전트 AI 워크로드의 무게중심은 GPU의 행렬 연산이 아니라, **단계 간 조율**에 있다. 다음이 모두 CPU 영역이다 ([[2026-05-14-cpu-resurgence-agentic-ai-inference]]).

- **작업 순서 조율** — 계획에서 다음 단계로의 분기.
- **도구 호출** — 외부 API·DB·코드 실행기 호출.
- **데이터 이동** — 단계 간 컨텍스트 패싱, 메모리·스토리지 I/O.

결과: 병목이 **GPU에서 CPU로 이동할 수 있다**는 관측. AI 반도체 시장에서 한동안 GPU에 가려져 있던 CPU가 다시 '핵심 자원'으로 재평가받는 흐름의 원인.

> "AI=GPU"라는 공식이 굳어졌지만, 에이전트 AI가 본격화될수록 CPU가 AI 서비스의 **지휘자(오케스트레이터)** 로서 수행해야 할 일이 늘어난다. — [[2026-05-14-cpu-resurgence-agentic-ai-inference]] 요지

## CPU:GPU 배치 비율의 이동

같은 출처가 인용한 시장 관측 ([[2026-05-14-cpu-resurgence-agentic-ai-inference]]).

| 시대 | 데이터센터 CPU:GPU 비율 |
|---|---|
| 챗봇 시대 | **1:4 ~ 1:8** |
| 에이전트 시대 | **1:1 ~ 1:2** |

같은 GPU 수를 기준으로 **더 많은 CPU가 필요해진다**는 의미. **TrendForce**의 2026년 4월 리서치는 이 흐름과 함께 **CPU 수급 타이트** 현상·경쟁 구도 변화를 별도 주제로 다룬다고 예고했다.

## 추론 인프라 — 시스템 경쟁

CPU 재부상이 GPU 퇴장을 의미하진 않는다. AI 학습·대규모 추론의 행렬 연산에서 GPU는 여전히 핵심. 단, **추론 인프라**는 다음을 함께 최적화하는 **시스템 경쟁**으로 확장된다 ([[2026-05-14-cpu-resurgence-agentic-ai-inference]]).

- **CPU** — 오케스트레이션·전후처리·벡터 DB·SLLM 추론.
- **GPU** — 대형 모델 행렬 연산.
- **스토리지** — 올플래시·벡터 인덱스·캐시 계층.
- **네트워크** — 저지연·I/O 병목 제거.

학습이 '대규모 연산' 중심이었다면, 추론은 **24시간 실시간 응대·저지연·I/O 병목 제거**가 새 우선순위가 된다.

## CPU가 잘하는 영역

같은 출처에서 현장 기술 설명으로 공유된 두 가지 ([[2026-05-14-cpu-resurgence-agentic-ai-inference]]).

- **벡터 DB·벡터 서치** — CPU와 궁합이 좋음.
- **7B~8B급 소형 언어 모델 (SLLM)** — GPU 도움 없이 **CPU만으로도 프로덕션 환경 수행 가능**.

이 두 영역은 추론 인프라에서 CPU의 점유를 정당화하는 구체 사례. 모델 압축·전용 명령어셋(아래 AMX) 흐름이 결합되면서 SLLM의 CPU 실행이 데이터센터 옵션으로 자리잡고 있다.

## 산업 사례 — Intel + NetApp

[[intel|Intel]] 제온 6 프로세서가 **AMX (Advanced Matrix Extensions)** 라는 CPU 내부 행렬 가속 명령어를 갖추면서, [[netapp|NetApp]]은 인텔과 협력해 **'NetApp AIPod Mini with Intel'** 을 국내 출시했다 ([[2026-05-14-cpu-resurgence-agentic-ai-inference]]).

- **하드웨어**: 인텔 제온 6 + Intel AMX.
- **스토리지·데이터**: NetApp 올플래시 + 데이터 관리 기술.
- **오케스트레이션**: 쿠버네티스 통합.
- **포지셔닝**: "과도한 인프라 투자 없이 AI 효율 활용", "불필요한 기술 복잡성 없이 **로컬 AI 추론 환경 간소화**".

이 제품 메시지는 본 페이지의 명제(에이전트 AI ⇒ CPU 재부상 ⇒ 시스템 경쟁)가 실제 제품 카테고리로 굳어지고 있음을 보여 준다.

## 다른 페이지와의 관계

- **[[on-device-ai]]** — 본 페이지가 **데이터센터 추론**(CPU + 시스템) 쪽 답안을 다룬다면, 그 페이지는 **엣지·온디바이스 추론** 쪽 답안. 두 페이지는 같은 시장 명제("추론으로의 무게중심 이동")의 두 면.
- **[[npu-neural-processing-unit]]** — 엣지 추론에서 NPU가 떠올랐다면, 데이터센터 추론에선 **CPU + AMX 같은 행렬 명령어셋**이 떠오른다. 두 흐름은 보완 — 큰 모델은 GPU, 중간 모델은 NPU 또는 CPU+AMX, 엣지는 NPU.
- **[[decision-support-agent]]** — HEARTCOUNT가 만든 의사결정 에이전트는 본 페이지의 일반 명제(에이전트 워크로드 = 반복 루프 + 도구 호출)의 데이터 분석 도메인 구현. 그쪽 페이지의 4단계 루프(Explore → Structure → Execute → Interpret)와 본 페이지의 일반 루프(계획→도구→호출→검증)는 같은 패턴.
- **[[physical-ai]]** — 피지컬 AI의 두뇌(Cognitive Control) 슬롯이 LLM/VLM이라면, 그 위에 한 단 더 얹는 흐름이 에이전트 AI. 로봇이 "한 번 답하는" 것이 아니라 "도구 호출과 검증을 반복하며 일을 완성"하는 단계.
- **[[mobilint]]** — 신동주 대표의 발표 ([[2026-05-14-mobilint-inference-edge-shift]])도 "딥러닝 → 생성형 AI → **에이전트 AI**가 빠르게 자리잡는 흐름"을 명시. 본 페이지는 그 흐름의 **데이터센터 측 함의**(CPU 재부상), 모빌린트 페이지는 **엣지 측 함의**(NPU)로 위치가 분기.

## 출처

- [[2026-05-14-cpu-resurgence-agentic-ai-inference]] — e4ds 배종인 기자, 'IT 인사이트' 코너 (2026). 본 페이지의 모든 명제(챗봇 vs 에이전트 구조 비교, CPU 오케스트레이터, CPU:GPU 비율 이동, 시스템 경쟁, CPU 적합 영역, Intel/NetApp 사례, TrendForce 인용)의 출처.
