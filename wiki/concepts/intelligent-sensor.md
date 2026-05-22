---
title: 지능형 센서 (Intelligent Sensor)
date: 2026-05-10
tags: [intelligent-sensor, sensors, edge-ai, distributed-architecture, physical-ai]
type: concept
status: active
source: n/a
related: ["[[sensor-architecture]]", "[[physical-ai-sensors]]", "[[on-device-ai]]", "[[etri]]", "[[2026-05-10-physical-ai-sensors-2-environment-edge]]"]
---

# 지능형 센서 (Intelligent Sensor)

센서에 **신호처리·저장·통신·판단** 기능을 결합해 원시 데이터의 잡음을 줄이고 의미 있는 정보만 추출·전송하는 센서 부류. ETRI 동향 보고서가 제시한 분산 구조 개념을 e4ds 시리즈 ②편이 인용해 본 위키에 들어왔다 ([[2026-05-10-physical-ai-sensors-2-environment-edge]]).

## 무엇이 '지능'인가

전통 센서는 원시 데이터를 그대로 송출한다. 지능형 센서는 그 안에 다음 4가지를 묶는다.

| 기능 | 역할 |
|---|---|
| 신호처리 | 잡음 제거·필터링 |
| 저장 | 일시적 버퍼링·이력 보존 |
| 통신 | 결과만 외부로 전송 |
| 판단 | 임계치·이벤트 검출 등 1차 결정 |

## 분산 구조의 효과

지능형 센서를 도입하면 시스템 구조가 바뀐다.

- **'필요할 때만 전송'** — 매 샘플을 송출하지 않으니 대역폭·전력 절감.
- **중앙 처리 부담 ↓** — 1차 판단이 센서단에서 끝남.
- **현장 반응성 ↑** — 센서가 곧바로 의미 있는 신호를 내보냄.

이 구조는 [[on-device-ai|온디바이스 AI]]의 주변부 확장이라고 볼 수 있다 — 추론을 보드 밖, 센서 안까지 밀어내는 변형.

## 센서 아키텍처 안에서의 위치

[[sensor-architecture|센서 아키텍처]]의 5축(좌표·시간·지연·품질·안전) 관점에서 지능형 센서는 두 축을 동시에 풀어 준다.

- **지연** — 1차 판단을 센서단에서 처리해 반응 경로를 단축.
- **품질(QoS)** — 잡음을 줄여 다운스트림으로 들어가는 데이터의 신뢰도 향상.

즉 지능형 센서는 센서 아키텍처의 **물리 계층 솔루션** 중 하나다.

## 다른 페이지와의 관계

- **[[physical-ai-sensors]]** — 분류 페이지. 지능형 센서는 5범주 위에 얹는 **속성**이다(어느 범주든 '지능형'화될 수 있음).
- **[[sensor-architecture]]** — 설계 페이지. 지능형 센서는 그 설계 언어가 사용할 수 있는 부품 옵션.
- **[[on-device-ai]]** — 추론 위치를 디바이스로 옮기는 흐름의 가장 극단(센서 안까지)에 해당.

## 출처

- [[2026-05-10-physical-ai-sensors-2-environment-edge]] — e4ds 배종인 기자, '연재기획-피지컬 AI와 센서 ②' (2026). ETRI 동향 보고서를 인용한 부분.
