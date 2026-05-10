---
title: ST (STMicroelectronics)
date: 2026-05-10
tags: [st, stmicroelectronics, semiconductor, mcu, humanoid, kai, edge-ai, functional-safety]
type: reference
status: active
source: n/a
related: ["[[on-device-ai]]", "[[sensor-architecture]]", "[[intelligent-sensor]]", "[[nvidia]]", "[[2026-05-10-physical-ai-sensors-2-environment-edge]]"]
---

# ST (STMicroelectronics)

프랑스-이탈리아 반도체 회사. 본 위키 안에서는 휴머노이드의 **엣지 추론·신경계 통합 설계**의 단적인 사례 — 자체 데모 휴머노이드 **'카이(Kai)'** 와 멀티센서 비전 모듈로 등장 ([[2026-05-10-physical-ai-sensors-2-environment-edge]]).

## '카이(Kai)' 휴머노이드 데모

본지 3월 9일자 르포 기사 인용.

- **500개 이상 ST 부품**으로 구성: MCU·센서·모터 드라이버·전력 관리 IC 등.
- **모든 연산을 엣지에서 처리** → 외부 서버나 추가 장치 없이 실시간 AI 추론.
- 동작 방식: 카메라로 사람 움직임 실시간 인식 → **17개 관절 랜드마크** 분석 → **듀얼 암 제어**로 즉시 연결.
- 핵심 메시지 (현장 ST 엔지니어): **"휴머노이드는 지연 시간이 곧 안전과 직결된다 — 엣지 AI 성능 자체가 핵심 경쟁력."**

## ST가 정의하는 휴머노이드 '신경계'의 다축 요건

ST 인터뷰 기준, 엣지화는 더 빠른 칩만의 문제가 아니라 다섯 축의 동시 설계 문제다.

| 축 | 내용 |
|---|---|
| 성능 | 비전·음성 AI 모델의 엣지 실시간 처리 |
| 전력 | 고성능 연산을 유지하면서 소비 전력 최소화 |
| 인터페이스 | 산업 설비 연동을 위한 **기가비트 이더넷·CAN·RS-485** |
| 안전 | **기능 안전 인증 MCU** |
| 보안 | 강력한 보안 솔루션 |

추가로 **센싱 데이터 처리와 모터 제어를 병렬로 수행**하는 제어 구성을 강조 — '현장 투입'을 전제로 한 구조 설계.

## ST + Leopard Imaging 멀티센서 비전 모듈

- 한 모듈에 **RGB-IR 이미지 센서 + 6축 IMU + dToF LiDAR** 탑재.
- 2D 인식·3D 심도·동작 감지를 단일 모듈에서 처리.
- **NVIDIA Holoscan Sensor Bridge**로 NVIDIA Jetson에 **플러그앤플레이** 연결.
- **NVIDIA Isaac 로봇 개발 플랫폼**과 연동.

[[sensor-architecture|센서 아키텍처]] 관점에서 의미: '눈'과 '신경'을 모듈 단에서 묶어 휴머노이드 개발자의 통합 부담을 줄이려는 시도.

## 전략적 메시지

"센서는 데이터 발생 장치가 아니다." 즉 ST는 센서·MCU·모터 제어·전원·보안을 묶은 **풀 스택 부품 공급자**로서 휴머노이드의 신경계 전체를 한 번에 책임지는 포지션을 취한다.

## 출처

- [[2026-05-10-physical-ai-sensors-2-environment-edge]] — e4ds 배종인 기자, '연재기획-피지컬 AI와 센서 ②' (2026).
