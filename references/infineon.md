---
title: 인피니언 (Infineon)
date: 2026-05-10
tags: [infineon, semiconductor, mcu, physical-ai, humanoid, sensor-bridge]
type: reference
status: active
source: n/a
related: ["[[sensor-architecture]]", "[[nvidia]]", "[[physical-ai]]", "[[2026-05-10-physical-ai-sensors-1-architecture]]"]
---

# 인피니언 (Infineon)

독일계 반도체 회사. 본 위키 안에서는 **휴머노이드/피지컬 AI용 센서 아키텍처**의 핵심 부품 공급자로 등장한다 — 특히 [[nvidia|NVIDIA]] Holoscan 센서 브리지와 통합되는 MCU를 공급해 [[sensor-architecture|센서 아키텍처]]의 '브리지' 계층을 채운다.

## 본 위키 등장 맥락

[[2026-05-10-physical-ai-sensors-1-architecture]]에서 처음 등장. 본지 3월 17일자 '인피니언·엔비디아, 휴머노이드 로봇 개발 협력 확대' 기사를 인용하는 형태.

## 엔비디아 협력 구조

| 인피니언 | NVIDIA |
|---|---|
| Holoscan 센서 브리지와 **통합되는 MCU** 공급 | **Holoscan Sensor Bridge** + **Jetson Thor** 모듈 |
| 센싱·연산·구동·연결·**에너지 관리** 영역 | 실시간 추론·확장성, **Halos 안전 프레임워크** |

함께 제공되는 결과물:
- **가상 환경에서 센서·액추에이터의 디지털 트윈**을 활용해 HW 제작 이전 단계에서 동작·인지 기능 검증.
- HW/SW 전반의 안전 설계 ([[nvidia|NVIDIA Halos]] 연계).

## 전략적 메시지

피지컬 AI 경쟁은 **개별 부품이 아니라 플랫폼 통합**으로 귀결된다는 시각을 인피니언–엔비디아 분업이 단적으로 보여 준다. 인피니언은 센서/제어 사이를 잇는 '브리지' 계층 + 에너지 관리 + 안전 부품의 공급자로 자리잡는다.

## 출처

- [[2026-05-10-physical-ai-sensors-1-architecture]] — e4ds 배종인 기자, '연재기획-피지컬 AI와 센서 ①' (2026).
