---
title: "[Comprehensive Explanation] MIPI is not difficult! Newbies learn the MIPI standard from scratch ~ Basics Part 1: What is D-PHY? ~"
date: 2026-05-09
tags: [mipi, d-phy, dsi, csi-2, lvds, hardware, interface, fpga]
type: ingest
status: active
source: raw/Comprehensive Explanation MIPI is not difficult! Newbies learn the MIPI standard from scratch ~ Basics Part 1 What is D-PHY ~ - Semiconductor Business.md
related: ["[[mipi-d-phy]]", "[[embedded-bringup]]", "[[physical-ai-sensors]]"]
---

# MIPI D-PHY 기초 (Macnica Lattice Terakoya, Basics Part 1)

원문: Macnica(일본 Lattice FPGA 디스트리뷰터) 블로그, "Lattice Terakoya" 시리즈. 신입 FAE Hiromin이 학습 과정을 정리한 입문 글. `raw/Comprehensive Explanation MIPI is not difficult! ... Basics Part 1 What is D-PHY ~ - Semiconductor Business.md`.

## Summary

**MIPI(Mobile Industry Processor Interface)**는 2005년 MIPI Alliance가 표준화한 인터페이스로, 스마트폰을 비롯해 산업·자동차 분야의 **카메라·디스플레이 주변**에서 광범위하게 쓰인다. MIPI는 **물리 계층(D-PHY, M-PHY, C-PHY, A-PHY)**과 **프로토콜 계층(DSI, CSI-2)**으로 나뉘며, 본 글은 그중 가장 보편적인 **D-PHY**에 초점을 둔다.

핵심 메시지는 "**D-PHY 자체는 DSI(디스플레이용)와 CSI-2(카메라용)에서 거의 동일하다**"는 것. 둘 다 1개의 클럭 레인 + 1·2·4개의 데이터 레인, 차동 신호, DDR 클럭 구조를 공유한다. 단 하나의 차이는 **DSI의 Data Lane 0가 양방향**(슬레이브 디바이스와의 양방향 통신용)이라는 점이다.

D-PHY는 두 가지 전송 모드를 칩 내부에서 스위칭한다. **LP(Low Power) 모드**는 1.2 V 싱글엔디드, 최대 10 Mbps. **HS(High Speed) 모드**는 ±200 mV 차동, 최대 2.5 Gbps. 전송 거리는 30 cm 수준. 비교 대상으로 LVDS는 거리 10 m·속도 655 Mbps로, "**MIPI는 거리는 짧지만 LVDS보다 훨씬 빠르다**"는 결론이 자연스럽게 도출된다.

## Key points

- **MIPI 정의**: Mobile Industry Processor Interface. 2005년 MIPI Alliance 표준화. 주 사용처는 스마트폰·산업장비·자동차의 **카메라/디스플레이** 주변.
- **계층 구조**:
  - 물리 계층: D-PHY, M-PHY, C-PHY, A-PHY.
  - 프로토콜 계층: **DSI**(Display Serial Interface, 디스플레이용), **CSI-2**(Camera Serial Interface 2, 카메라용).
- **D-PHY 기본 구성**: 클럭 1 레인 + 데이터 1·2·4 레인. 모두 **차동 신호**. 클럭은 **DDR**.
- **DSI vs CSI-2 — D-PHY 관점의 유일한 차이**: DSI는 **Data Lane 0가 양방향(bi-directional)**으로, 슬레이브 디바이스와 양방향 통신이 가능. CSI-2는 단방향. 그 외 D-PHY 구성은 동일.
- **두 가지 전송 모드 (칩 내부에서 스위칭)**:
  - **LP(Low Power)**: 싱글엔디드 1.2 V, 최대 **10 Mbps**.
  - **HS(High Speed)**: 차동 ±200 mV, 최대 **2.5 Gbps**.
  - 한 전송 안에서 LP↔HS를 토글하며 진행 (본문 파형 그림 참조).
- **공통 전압**: HS 330 mV, LP 0.6 V. 정전류원 2.0 mA.
- **전송 거리**: 약 **30 cm** (단거리).
- **MIPI D-PHY vs LVDS 비교표**:

  | 항목 | MIPI D-PHY | LVDS |
  |---|---|---|
  | 전송 거리 | Max 30 cm | Max 10 m |
  | 레인당 전송 속도 | HS 2.5 Gbps / LP 10 Mbps | Max 655 Mbps |
  | 신호 진폭 | HS 차동 200 mV / LP 싱글엔디드 1.2 V | 차동 350 mV |
  | 공통 전압 | HS 330 mV / LP 0.6 V | 0.2–2.2 V |
  | 정전류원 | 2.0 mA | 3.5 mA |
  | 클럭 방식 | DDR source-sync | DDR source-sync |
  | 특징 | 클럭/데이터 분리, **HS↔LP 모드 전환** | 클럭/데이터 분리, 단일 모드 |

- **결론**: MIPI는 거리는 짧지만 LVDS보다 훨씬 빠르다. D-PHY의 식별 포인트는 "**LP·HS 모드 스위칭이 칩 안에서 일어난다**"는 것.

## Quotes

> The configuration of D-PHY is DSI/CSI-2 Basically the configuration is the same, the only difference is that Data Lane 0 becomes bi-directional communication in DSI!

> Data is output as a single-ended output with 1.2V amplitude in LP Mode and as a differential output with ±200mV amplitude in HS Mode.

> From the table above, we can see that MIPI can communicate faster than LVDS even though the transmission distance is shorter!

## Connections

- [[mipi-d-phy]] — 본 ingest에서 추출한 D-PHY 정의·DSI/CSI-2 차이·LP/HS 모드·LVDS 비교를 정리한 신규 컨셉 페이지.
- [[embedded-bringup]] — 카메라(CSI-2)·디스플레이(DSI) 인터페이스는 보드 브링업에서 가장 흔히 마주치는 고속 인터페이스 중 하나. 데이터 레인 수·레인 매핑·LP/HS 타이밍 파라미터가 부품 산정 단계 ([[embedded-bringup#1단계 부품 산정 — 브링업의 운명을 결정하는 단계|1단계 부품 산정]])의 데이터시트 리뷰 항목.
- [[physical-ai-sensors]] — 카메라는 [[physical-ai-sensors|피지컬 AI의 시각 슬롯]]에서 가장 보편적인 센서이며, 그 SoC 연결 인터페이스의 사실상 표준이 MIPI **CSI-2**. 즉 MIPI는 "센서 데이터가 SoC로 들어오는 통로" 그 자체.
