---
title: 인피니언 (Infineon)
date: 2026-05-10
tags: [infineon, semiconductor, mcu, automotive, aurix, risc-v, physical-ai, humanoid, sensor-bridge, sdv]
type: reference
status: active
source: n/a
related: ["[[sensor-architecture]]", "[[nvidia]]", "[[physical-ai]]", "[[sdv-software-defined-vehicle]]", "[[shift-left-development]]", "[[risc-v]]", "[[embedded-bringup]]", "[[2026-05-10-physical-ai-sensors-1-architecture]]", "[[2026-05-14-infineon-risc-v-shift-left-sdv]]"]
---

# 인피니언 (Infineon)

독일계 반도체 회사. 본 위키 안에서는 두 도메인의 부품 공급자로 등장한다:

1. **휴머노이드/피지컬 AI** — [[nvidia|NVIDIA]] Holoscan 센서 브리지와 통합되는 MCU·에너지 관리·안전 부품 공급, [[sensor-architecture|센서 아키텍처]] '브리지' 계층을 채움.
2. **자동차/SDV** — **AURIX 차량용 MCU 포트폴리오**의 공급사. 향후 수년 내 **RISC-V 라인 추가**로 멀티 아키텍처(TriCore + Arm + RISC-V) 전략을 공식화, [[shift-left-development|시프트-레프트]] 방법론을 같이 제시 ([[2026-05-14-infineon-risc-v-shift-left-sdv]]).

## 차량용 MCU 사업 — AURIX 포트폴리오

[[2026-05-14-infineon-risc-v-shift-left-sdv]] 발표에 정리된 AURIX 멀티 아키텍처 라인업.

| 코어 | 라인 | 비고 |
|---|---|---|
| **TriCore** | AURIX TC | 기존 주력 |
| **Arm** | TRAVEO, PSOC | 기존 라인 |
| **[[risc-v|RISC-V]]** | AURIX 신규 라인 | **향후 수년 내 출시 예정** (2026-05 발표) |

세 ISA를 병행 — 단독 대체가 아니라 **추가 라인**이라는 점이 핵심. 고객이 ISA 선택지를 가지면서도 같은 AURIX 패밀리 안에서 작업할 수 있게 한다.

## RISC-V 도입 — "코어를 바꾸는 일이 아니라 개발 순서를 바꾸는 일"

[[2026-05-14-infineon-risc-v-shift-left-sdv]] 발표의 핵심 명제. 본 위키는 이 명제를 두 컨셉 페이지로 분리·심화:

- **[[risc-v]]** — ISA 측 답안 (오픈 표준 + 모듈형 구조로 안전·보안·확장성 대응).
- **[[shift-left-development]]** — 방법론 측 답안 (실리콘 출시 전 가상 프로토타입·디지털 트윈으로 SW 완성도 선행).

### DRIVECORE 소프트웨어 번들 (2026년 3월)

시프트-레프트 도구함을 RISC-V로 확장한 결과. 포함:

- **RISC-V 가상 프로토타입 평가 환경**.
- **iLLDs** (인피니언 로우레벨 드라이버).
- **VDK** (Virtual Development Kit).
- **LLVM 기반 컴파일러**.
- **디버그·트레이스 솔루션**.

### 디지털 트윈 로드맵

인피니언은 RISC-V **가상 프로토타입을 디지털 트윈으로 발전**시키겠다는 로드맵을 공식 제시. 파트너가 하드웨어 출시 전부터 RISC-V용 소프트웨어·툴 개발을 시작하도록 돕는 것이 목적 — 시장 출시 시간 단축.

## 휴머노이드/피지컬 AI 사업 — NVIDIA 협력

[[2026-05-10-physical-ai-sensors-1-architecture]]에서 처음 등장. 본지 3월 17일자 '인피니언·엔비디아, 휴머노이드 로봇 개발 협력 확대' 기사 인용.

| 인피니언 | NVIDIA |
|---|---|
| Holoscan 센서 브리지와 **통합되는 MCU** 공급 | **Holoscan Sensor Bridge** + **Jetson Thor** 모듈 |
| 센싱·연산·구동·연결·**에너지 관리** 영역 | 실시간 추론·확장성, **Halos 안전 프레임워크** |

함께 제공되는 결과물:

- **가상 환경에서 센서·액추에이터의 디지털 트윈**을 활용해 HW 제작 이전 단계에서 동작·인지 기능 검증.
- HW/SW 전반의 안전 설계 ([[nvidia|NVIDIA Halos]] 연계).

> 휴머노이드 도메인의 '디지털 트윈으로 HW 제작 이전 검증'과 차량 도메인의 '가상 프로토타입 → 디지털 트윈'은 **같은 사고의 두 도메인 변형**. 인피니언 자체가 두 도메인을 잇는 살아 있는 cross-domain 사례.

## 전략적 메시지

도메인은 다르지만 두 사업에서 같은 패턴이 보인다 — **개별 부품이 아니라 플랫폼·생태계 통합**으로 경쟁한다. 휴머노이드에서는 NVIDIA Holoscan 위 분업으로, 자동차에서는 AURIX + 오픈 ISA(RISC-V) + DRIVECORE 도구함 + AUTOSAR/RTOS 생태계로 자리잡는다.

## 인물

- **토마스 뵘 (Thomas Böhm)** — 인피니언 **차량용 MCU 사업부문 수석부사장**. SDV 시대 요건(실시간 성능·보안·유연성·SW 이식성) + 시프트-레프트 + 디지털 트윈 로드맵을 발표 ([[2026-05-14-infineon-risc-v-shift-left-sdv]]).
- **최재홍** — 인피니언 **코리아 오토모티브 사업부 기술총괄 부사장**. RISC-V 오픈 ISA의 모듈형 구조가 자동차 안전·보안·확장성 요구에 어떻게 대응하는지 설명 ([[2026-05-14-infineon-risc-v-shift-left-sdv]]).

## 본 위키 등장 맥락 (출처)

- [[2026-05-10-physical-ai-sensors-1-architecture]] — e4ds 배종인 기자, '연재기획-피지컬 AI와 센서 ①' (2026). 휴머노이드 도메인 등장.
- [[2026-05-14-infineon-risc-v-shift-left-sdv]] — e4ds 배종인 기자, '모빌리티 그랑프리' (2026). 인피니언 20일 기자간담회. 차량용 MCU + RISC-V + 시프트-레프트.
