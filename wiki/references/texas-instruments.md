---
title: TI (Texas Instruments)
date: 2026-05-10
tags: [ti, texas-instruments, semiconductor, mmwave, sitara, physical-ai, sensor-fusion]
type: reference
status: active
source: n/a
related: ["[[sensor-architecture]]", "[[physical-ai-sensors]]", "[[nvidia]]", "[[2026-05-10-physical-ai-sensors-2-environment-edge]]"]
---

# TI (Texas Instruments)

미국 반도체 회사. 본 위키 안에서는 휴머노이드/피지컬 AI의 **환경 인식 센서 융합** 축에서 mmWave 레이더 + Sitara 산업 프로세서 라인의 공급자로 등장한다 ([[2026-05-10-physical-ai-sensors-2-environment-edge]]).

## 본 위키 등장 맥락

| 제품 | 역할 |
|---|---|
| **mmWave 레이더** | 휴머노이드/로봇용 환경 인식 센서. **3D 물체 검출 + 투명 물체 감지**. 비·먼지·연기·조명 영향 적음. 보조 센서가 아니라 **충돌 회피·실시간 속도 감속/정지 결정 입력**. |
| **Sitara** | 산업용 프로세서 라인. mmWave와 결합해 추가 인텔리전스 제공. |

## 엔비디아 협력 구조

본지 3월 9일자 'TI·엔비디아, 피지컬 AI 협력 휴머노이드 로봇 상용화 가속' 기사 인용.

- TI **mmWave 레이더** ↔ NVIDIA **Jetson Thor** 플랫폼 연동.
- **NVIDIA Holoscan Sensor Bridge** 활용 → 저지연 3차원 인식·안전 감지.
- 카메라 + mmWave 데이터 결합 → 객체 인식 정확도 ↑, 오탐 ↓.
- 투명 장애물·조명 불리 환경에서도 안정적 인식 → 휴머노이드의 실내외 활용 범위 확장.

## 전략적 위치

피지컬 AI 시대의 **'환경 인식 센서 융합'** 축에서 카메라의 약점(악조건·투명 물체)을 보완하는 핵심 보완재. [[infineon|인피니언]]이 ['브리지 + 안전']의 한 축을 채웠다면, TI는 ['센서 자체의 물리적 다양성']의 한 축을 채운다.

## 출처

- [[2026-05-10-physical-ai-sensors-2-environment-edge]] — e4ds 배종인 기자, '연재기획-피지컬 AI와 센서 ②' (2026).
