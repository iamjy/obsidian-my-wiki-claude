---
title: 아나로그디바이스 (ADI, Analog Devices)
date: 2026-05-11
tags: [adi, semiconductor, automotive-audio, sdv, a2b]
type: reference
status: active
source: n/a
related: ["[[automotive-audio-bus]]", "[[sdv-software-defined-vehicle]]", "[[2026-05-11-adi-a2b-2-ethernet-tunneling-sdv]]"]
---

# 아나로그디바이스 (ADI, Analog Devices)

미국계 아날로그·믹스드시그널 반도체 회사. 본 위키 안에서는 **자동차 오디오 버스 [[automotive-audio-bus|A²B]]의 설계·표준화 주체**로 등장한다. A²B는 지난 10년간 자동차 업계 전반에서 폭넓게 채택돼 다수 완성차에 적용된 사실상의 차량 오디오 버스 표준이며, [[sdv-software-defined-vehicle|SDV]] 전환기를 맞아 ADI는 2026년 [[automotive-audio-bus|A²B 2.0]]을 발표하며 이더넷 통합·저지연·비용 절감을 핵심 메시지로 내세웠다 ([[2026-05-11-adi-a2b-2-ethernet-tunneling-sdv]]).

## 본 위키 등장 맥락

- **A²B 2.0 발표 (미국시간 28일)** — 차량 오디오 버스의 2세대 공개. SDV 네트워크와의 직접 통합을 정조준.
- 제품 라인: **ADAA245x 시리즈** — A²B 2.0 트랜시버 패밀리. 발표 시점에 이미 양산 단계 진입.

## 인물

| 이름 | 직책 | 본 위키 등장 |
|---|---|---|
| **앤디 랜피어 (Andy Lanfear)** | 자동차 사업부, 차량용 오디오 및 네트워킹 전략 총괄 | A²B 2.0 기자간담회. **"매직 버스는 없다"** — 비동기 데이터는 이더넷, 동기·타이밍·피드백 루프가 중요한 도메인은 확정적 저지연 전용 버스라는 **버스 역할 분리** 명제를 제시. |

## 전략적 포지셔닝

ADI가 A²B 2.0으로 던지는 메시지는 단순한 대역폭 업그레이드가 아니라 SDV 시대의 **네트워크 설계 철학**이다 — 모든 트래픽을 이더넷 한 줄에 몰지 말고, **각 버스가 잘하는 역할을 살리되 이더넷으로 통합**(OASPI 터널링)하라는 것. 자동차 OEM과 1차 협력사(Tier 1)의 SDV 아키텍처 전환을 노린 포지셔닝이다.

## 출처

- [[2026-05-11-adi-a2b-2-ethernet-tunneling-sdv]] — e4ds 배종인 기자, A²B 2.0 공식 발표 보도.
