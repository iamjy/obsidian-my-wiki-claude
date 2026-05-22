---
title: NVIDIA
date: 2026-05-09
tags: [nvidia, gpu, ai-hardware, simulation, edge-ai, physical-ai]
type: reference
status: active
source: n/a
related: ["[[physical-ai]]", "[[simulation-based-learning]]", "[[on-device-ai]]", "[[world-foundation-model]]", "[[sensor-architecture]]", "[[infineon]]", "[[texas-instruments]]", "[[stmicroelectronics]]", "[[secure-boot]]", "[[tee-trusted-execution-environment]]", "[[op-tee]]", "[[2026-05-09-physical-ai-industry-future-1-human-machine-interaction]]", "[[2026-05-10-physical-ai-sensors-1-architecture]]", "[[2026-05-10-physical-ai-sensors-2-environment-edge]]", "[[2026-05-22-jetson-linux-secure-boot]]"]
---

# NVIDIA

GPU·AI 가속 컴퓨팅 분야의 글로벌 기업. 본 위키에서는 [[physical-ai]] 스택의 시뮬레이션·엣지 HW·월드 모델 전 영역에 걸쳐 등장한다.

## 본 위키 등장 맥락

[[2026-05-09-physical-ai-industry-future-1-human-machine-interaction]](e4ds 연재 ①편)에서 NVIDIA의 4가지 제품과 1명의 인물이 동시에 언급됨.

| 제품 / 인물 | 역할 | 위키 페이지 |
|---|---|---|
| Jetson Thor | 엣지·온디바이스 AI HW (저전력·고성능) | [[on-device-ai]] |
| Omniverse | 산업 디지털 트윈·시뮬레이션 플랫폼 | [[simulation-based-learning]] |
| Isaac Sim | 로봇 학습용 시뮬레이터 | [[simulation-based-learning]] |
| Cosmos | 물리 법칙을 이해하는 월드 파운데이션 모델 | [[world-foundation-model]] |
| **Holoscan Sensor Bridge** | 센서와 제어를 잇는 데이터 패스(브리지) 계층. [[infineon]] MCU와 통합. | [[sensor-architecture]] |
| **Halos** | HW/SW 전반의 안전 프레임워크. 휴머노이드 안전 설계의 기둥. | [[sensor-architecture]] |
| **Isaac (로봇 개발 플랫폼)** | Isaac Sim의 상위 우산. 휴머노이드/로봇 개발 통합 플랫폼. ST+Leopard Imaging 멀티센서 비전 모듈도 Isaac과 연동. | [[2026-05-10-physical-ai-sensors-2-environment-edge]] |
| Jensen Huang (CEO) | CES 2025: "AI의 다음 프론티어는 피지컬 AI" 선언 | (별도 인물 페이지 없음) |

## 휴머노이드 협력 — 다자 분업

NVIDIA의 Jetson Thor + Holoscan Sensor Bridge + Halos + Isaac 스택이 휴머노이드 부품사들의 **공통 백본**으로 자리잡는 양상.

| 파트너 | 분업 영역 | 출처 |
|---|---|---|
| [[infineon\|인피니언]] | Holoscan 통합 MCU + 에너지 관리 + 안전 부품, 가상 디지털 트윈 검증 | [[2026-05-10-physical-ai-sensors-1-architecture]] |
| [[texas-instruments\|TI]] | mmWave 레이더 + Sitara 산업 프로세서 — 카메라 약점 보완(투명물체·악조건) | [[2026-05-10-physical-ai-sensors-2-environment-edge]] |
| [[stmicroelectronics\|ST]] (+ Leopard Imaging) | 멀티센서 비전 모듈(RGB-IR+IMU+dToF LiDAR) — Holoscan으로 Jetson에 플러그앤플레이, Isaac 연동 | [[2026-05-10-physical-ai-sensors-2-environment-edge]] |

이 통합 자체가 [[sensor-architecture|센서 아키텍처]] 개념의 단적인 사례 — 부품 단위의 경쟁이 아니라 플랫폼 통합으로 귀결되는 경향.

## Jetson 보안 스택 — Thor vs Orin

NVIDIA Jetson Linux Developer Guide r38.4의 Secure Boot 페이지 ([[2026-05-22-jetson-linux-secure-boot]])가 위키에 두 시리즈의 보안 기능 차이를 처음 들여놓음. [[secure-boot]] 컨셉의 일관된 사례 제공자.

| 항목 | Jetson Thor (T264, chip_id 0x260) | Jetson Orin (T234) |
| --- | --- | --- |
| 지원 PKC 키 개수 | 최대 **16개**, 첫 15개 취소 가능 | 1개 (단일 PKC 페어) |
| 인증 방식 명시 | PCP에 저장(키 유형 따라 결정) | `BootSecurityInfo` 퓨즈 |
| 추가 키 | OemKdk0/Kdk1 | OemK1/OemK2 |
| Post-quantum | **XMSS** 지원 | 미지원 |
| PV 키 기능 | (출처 미명시) | T234에서 secure boot 활성화 시 지원 |
| OP-TEE 통합 | EKB → PTA → TA 경로로 UEFI Payload 암호화·UEFI 변수 보호 (Thor·Orin 공통) |  |

NVIDIA가 본 위키의 [[op-tee]] 첫 산업 채택 사례 제공자.

## 인물

- **Jensen Huang** — NVIDIA CEO. CES 2025 기조연설에서 피지컬 AI를 다음 프론티어로 규정. 별도 인물 페이지는 향후 추가 출처가 등장할 때 분리.

## 출처

- [[2026-05-09-physical-ai-industry-future-1-human-machine-interaction]] — 본 위키에 처음 등장 (Jetson Thor·Omniverse·Isaac Sim·Cosmos).
- [[2026-05-10-physical-ai-sensors-1-architecture]] — Holoscan Sensor Bridge·Halos·인피니언 협력 추가.
- [[2026-05-10-physical-ai-sensors-2-environment-edge]] — Isaac 로봇 개발 플랫폼·TI/ST 협력 추가.
- [[2026-05-22-jetson-linux-secure-boot]] — Jetson Thor·Orin의 보안 부팅 스택 + OP-TEE 통합 출처.
