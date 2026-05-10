---
title: SDV (Software Defined Vehicle)
date: 2026-05-09
tags: [sdv, automotive, ota, software-centric, verification]
type: concept
status: active
source: n/a
related: ["[[hardware-in-the-loop-simulation]]", "[[on-device-ai]]", "[[physical-ai]]", "[[2026-05-09-sdv-hil-verification-pipeline]]"]
---

# SDV (Software Defined Vehicle)

자동차의 핵심 가치가 기계공학적 사양(엔진·서스펜션 등)에서 **소프트웨어**로 이동한 차량 패러다임. 출고 후에도 OTA(Over-the-Air) 업데이트로 계속 기능이 추가되고 성능이 개선되는, "**바퀴 달린 스마트폰**"으로 표현된다 ([[2026-05-09-sdv-hil-verification-pipeline]]).

## 무엇이 달라졌는가

| 구분 | 과거 자동차 | SDV |
|---|---|---|
| 가치 결정 시점 | 출고 직전 | 출고 후에도 계속 |
| 기능 추가 방식 | 다음 모델로 | OTA 업데이트 |
| 핵심 자산 | 기계 부품 | 소프트웨어 코드 |
| 차별화 영역 | 도로 위 (주행성능) | **코드 위** (SW 신뢰성) |

> "도로 위가 아닌 코드 위에서 결정되는 자동차의 가치." ([[2026-05-09-sdv-hil-verification-pipeline]])

테슬라가 OTA 업데이트로 기능 추가·주행 성능 개선을 일상화하면서 OTA는 자동차 산업의 **선택이 아닌 필수**가 되었다.

## SDV 시대의 진짜 병목 — 검증

화려한 OTA의 이면에는 **검증 전쟁**이 있다.

- 수천만 줄의 코드가 수정될 때마다 그 코드가 도로 위 사람의 생명을 위협하지 않을지 확인해야 함.
- 검증 난도가 **개별 기업이 독자적으로 해결하기 어려운 수준**에 도달 (NI 김남규 과장).
- 결과: 누가 더 많은 코드를 짜느냐가 아니라, **누가 더 빠르고 정확하게 그 코드의 신뢰성을 확보하느냐**가 승패를 가른다.

이 병목을 푸는 도구가 [[hardware-in-the-loop-simulation|HIL]] — 특히 실차 로우 데이터를 주입하는 '실전형 HIL'과 24시간 자동 CI/CD 검증 파이프라인이다.

## 부수 요건 — 안전·보안 표준

SDV의 SW 비중이 커질수록 따라붙는 규제:

- **ISO 26262** — 차량 기능 안전(Functional Safety).
- **ISO 21434** — 차량 사이버 보안(Cybersecurity).

제어기가 복잡해질수록 **고장 주입 테스트(Fault Injection)** 가짓수가 수천 단위로 늘고, 통신 암호화(예: **MACsec**)와 **퍼징 테스트(Fuzzing)** 가 검증 항목에 추가된다.

## 다른 영역과의 연결

- **[[hardware-in-the-loop-simulation]]** — SDV의 검증 병목을 푸는 핵심 도구. 본 페이지의 "병목" 섹션이 곧 HIL 페이지의 존재 이유.
- **[[on-device-ai]]** — SDV의 자율주행·ADAS 제어기는 차량 위에서 돌아가는 전형적인 온디바이스 AI 시스템.
- **[[physical-ai]]** — 자율주행은 [[physical-ai]]의 모빌리티 응용 도메인이며, SDV는 그 SW 갱신 메커니즘.

## 출처

- [[2026-05-09-sdv-hil-verification-pipeline]] — e4ds 명세환 기자의 SDV 테크 리포트(NI/테크웨이즈 웨비나 소개).
