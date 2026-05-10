---
title: MIPI D-PHY
date: 2026-05-09
tags: [mipi, d-phy, dsi, csi-2, lvds, hardware, interface, physical-layer]
type: concept
status: active
source: n/a
related: ["[[embedded-bringup]]", "[[physical-ai-sensors]]", "[[on-device-ai]]", "[[2026-05-09-mipi-d-phy-basics]]"]
---

# MIPI D-PHY

**MIPI**(Mobile Industry Processor Interface)의 가장 보편적인 **물리 계층** 표준. 2005년 MIPI Alliance가 표준화한 MIPI 규격군 중 하나로, 스마트폰·산업장비·자동차의 카메라/디스플레이 주변에서 사실상 표준 인터페이스로 쓰인다 ([[2026-05-09-mipi-d-phy-basics]]).

## MIPI 규격 지도에서의 위치

MIPI는 두 층으로 갈라진다.

| 계층 | 구성원 |
|---|---|
| **물리 계층** | **D-PHY**, M-PHY, C-PHY, A-PHY |
| **프로토콜 계층** | **DSI** (Display Serial Interface, 디스플레이) / **CSI-2** (Camera Serial Interface 2, 카메라) |

D-PHY는 물리 계층이고, 그 위에 DSI 또는 CSI-2 프로토콜이 얹힌다.

## D-PHY 구성

- **레인 구성**: 클럭 1 레인 + 데이터 1·2·4 레인.
- **신호**: 모두 **차동(differential)** 신호.
- **클럭**: **DDR**(Double Data Rate), source-sync 방식.

### DSI vs CSI-2 — D-PHY 관점에서의 차이

D-PHY 차원에서 둘은 거의 동일하다. **유일한 차이**는:

- **DSI**: Data Lane 0가 **양방향(bi-directional)** — 슬레이브 디바이스(디스플레이 패널)와 양방향 통신 가능.
- **CSI-2**: 단방향 — 카메라 → 호스트로만 흐름.

## 두 가지 전송 모드 — LP / HS

D-PHY의 식별 포인트는 **LP↔HS 모드를 칩 내부에서 전환**한다는 것이다.

| 모드 | 신호 | 진폭 | 최대 속도 | 용도 |
|---|---|---|---|---|
| **LP** (Low Power) | 싱글엔디드 | 1.2 V | 10 Mbps | 진입·종료, 제어, 저전력 구간 |
| **HS** (High Speed) | 차동 | ±200 mV | 2.5 Gbps | 본 데이터 전송 |

전송이 진행되는 동안 같은 레인에서 LP↔HS가 토글되며 진행된다 (전송 시작/종료 부근은 LP, 본문 데이터 구간은 HS).

기타 전기적 특성: 공통 전압 HS 330 mV / LP 0.6 V, 정전류원 2.0 mA, 전송 거리 약 **30 cm**.

## LVDS와의 비교

같은 차동·DDR source-sync 클럭 방식이지만 위치가 다르다.

| 항목 | MIPI D-PHY | LVDS |
|---|---|---|
| 전송 거리 | 30 cm | 10 m |
| 레인당 속도 | HS 2.5 Gbps / LP 10 Mbps | 655 Mbps |
| 신호 진폭 | HS 200 mV / LP 1.2 V | 350 mV |
| 공통 전압 | HS 330 mV / LP 0.6 V | 0.2–2.2 V |
| 정전류원 | 2.0 mA | 3.5 mA |
| 모드 전환 | **HS↔LP 가능** | 단일 모드 |

요약: **거리는 짧지만 훨씬 빠르고, LP 모드 덕분에 모바일·소형 기기의 전력 예산에 적합**. LVDS는 길이가 필요한 산업용·디스플레이 백플레인에 강점.

## 다른 영역과의 연결

- **[[embedded-bringup]]** — CSI-2 카메라, DSI 디스플레이는 보드 브링업에서 가장 자주 손대는 고속 인터페이스 중 하나. 데이터 레인 수·레인 매핑·LP/HS 타이밍 파라미터·전원 시퀀스가 [[embedded-bringup#1단계 부품 산정 — 브링업의 운명을 결정하는 단계|1단계 부품 산정]]의 데이터시트 리뷰 항목으로 들어간다. 30 cm 제약은 보드 레이아웃에 직접 영향.
- **[[physical-ai-sensors]]** — 피지컬 AI의 시각 슬롯에서 카메라가 SoC로 데이터를 보내는 사실상 표준 인터페이스가 **MIPI CSI-2**. 즉 D-PHY는 "센서 데이터가 SoC로 들어오는 통로".
- **[[on-device-ai]]** — 엣지 AI 보드(Jetson·QCS 류)에서 카메라 입력은 거의 항상 MIPI CSI-2를 통한다. D-PHY 레인 폭과 속도가 동시 입력 가능한 카메라 수·해상도·프레임레이트의 상한선을 규정한다.

## 출처

- [[2026-05-09-mipi-d-phy-basics]] — Macnica Lattice Terakoya 시리즈, "Basics Part 1: What is D-PHY?" (Hiromin).
