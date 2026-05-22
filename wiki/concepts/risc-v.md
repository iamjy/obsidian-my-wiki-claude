---
title: RISC-V
date: 2026-05-14
tags: [risc-v, isa, open-standard, mcu, automotive, modular-architecture]
type: concept
status: active
source: n/a
related: ["[[sdv-software-defined-vehicle]]", "[[shift-left-development]]", "[[embedded-bringup]]", "[[infineon]]", "[[2026-05-14-infineon-risc-v-shift-left-sdv]]"]
---

# RISC-V

오픈 표준 명령어 집합 구조(ISA). 본 위키에는 [[infineon|인피니언]]이 차세대 차량용 MCU에 RISC-V를 도입한다는 발표를 통해 처음 등록 ([[2026-05-14-infineon-risc-v-shift-left-sdv]]).

## 본 위키에서의 위치

RISC-V 자체보다 **자동차 도메인이 RISC-V를 채택할 때 따라오는 결과**가 본 위키의 1차 관심사. 핵심 결과는 두 가지:

1. **벤더 종속의 완화** — 폐쇄 ISA(예: Arm·Tricore)에 비해 ISA 자체에 라이선스 종속이 없음.
2. **모듈형 구조** — 필요한 기능만 선택해 결합. 자동차의 **안전(Safety)·보안(Security)·확장성** 요구에 맞춰 자르고 키울 수 있음 — 최재홍 [[infineon|인피니언 코리아]] 오토모티브 사업부 기술총괄 부사장 발표 ([[2026-05-14-infineon-risc-v-shift-left-sdv]]).

## 인피니언 AURIX 멀티 아키텍처 안에서의 위치

[[infineon|인피니언]]은 RISC-V를 **단독 대체**가 아니라 **AURIX 포트폴리오의 추가 라인**으로 도입한다 ([[2026-05-14-infineon-risc-v-shift-left-sdv]]).

| 코어 | 인피니언 라인 |
|---|---|
| **TriCore** | AURIX TC (기존) |
| **Arm** | TRAVEO, PSOC (기존) |
| **RISC-V** | AURIX 신규 라인 (향후 수년 내 출시) |

세 아키텍처 병행. 토마스 뵘 인피니언 차량용 MCU 사업부문 수석부사장은 RISC-V MCU가 **실시간 성능 / 보안 강화 컴퓨팅 / 유연성·확장성 / 소프트웨어 이식성**의 SDV 요건을 충족하면서 차량 설계 복잡도를 낮추고 출시 기간을 단축할 것이라고 강조한 바 있다.

## 코어를 바꾸는 일이 아니라 개발 순서를 바꾸는 일

핵심 명제 ([[2026-05-14-infineon-risc-v-shift-left-sdv]]):

> RISC-V 도입의 핵심은 "코어를 바꾸는 일"이 아니라 "**개발 순서를 바꾸는 일**"이다.

이 명제 위에 [[shift-left-development|시프트-레프트]] 방법론이 올라간다. 즉 RISC-V는 그 자체가 목적이 아니라, **개발 순서 재배치**(SW가 실리콘을 기다리지 않는 구조)를 가능하게 하는 **수단**이다 — 오픈 ISA이기에 시뮬레이터·가상 프로토타입 생태계가 빠르게 만들어지고, 다양한 벤더가 같은 ISA 위에서 도구·라이브러리를 공유할 수 있기 때문.

## 장기 효과

같은 발표에서 정리된 RISC-V 전환의 산업적 효과 ([[2026-05-14-infineon-risc-v-shift-left-sdv]]):

- **단기**: 포팅·검증 부담 ↑ (기존 TriCore/Arm 자산을 다시 짜야 함).
- **장기**:
  - **벤더 종속 ↓**.
  - **확장 워크로드 대응** — 데이터 처리·고대역 통신·**향후 AI 기능** 같은 새 워크로드가 차량 MCU 위로 올라올 때 ISA 자체가 막지 않음.

## 다른 영역과의 연결

- **[[shift-left-development]]** — RISC-V 채택의 실무 결과는 곧 시프트-레프트 방법론. 오픈 ISA가 가상 프로토타입·디지털 트윈을 빠르게 만들 수 있게 한다.
- **[[sdv-software-defined-vehicle]]** — RISC-V는 SDV 요건(실시간·보안·유연성·이식성)에 응답하는 ISA 옵션. SDV가 차량 SW의 갱신 메커니즘이라면, RISC-V는 그 SW가 올라가는 ISA 기반.
- **[[embedded-bringup]]** — 브링업의 ARM 중심 기술 흐름(부트로더+커널+시스템 빌드)이 RISC-V 도메인으로도 동형 이식되며, 시프트-레프트 흐름에서는 그 작업이 가상 프로토타입 단계로 앞당겨진다.
- **[[infineon]]** — 본 위키에 등록된 RISC-V 차량용 MCU 채택 주체. 제품 라인·인물·DRIVECORE 번들 등 회사 정보는 그쪽에서 본다.

## 출처

- [[2026-05-14-infineon-risc-v-shift-left-sdv]] — e4ds 배종인 기자, '모빌리티 그랑프리' 코너 (2026). 인피니언 20일 기자간담회 보도. 본 페이지의 모든 명제(오픈 ISA·모듈형·AURIX 라인업·개발 순서 명제·장기 효과)의 출처.
