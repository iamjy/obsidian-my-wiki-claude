---
title: SDV (Software Defined Vehicle)
date: 2026-05-11
tags: [sdv, automotive, ota, software-centric, verification, in-vehicle-network]
type: concept
status: active
source: n/a
related: ["[[hardware-in-the-loop-simulation]]", "[[on-device-ai]]", "[[physical-ai]]", "[[automotive-audio-bus]]", "[[adi]]", "[[shift-left-development]]", "[[risc-v]]", "[[infineon]]", "[[embedded-bringup]]", "[[2026-05-09-sdv-hil-verification-pipeline]]", "[[2026-05-11-adi-a2b-2-ethernet-tunneling-sdv]]", "[[2026-05-14-infineon-risc-v-shift-left-sdv]]"]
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

## SDV 네트워크 — "매직 버스는 없다"

SDV 전환은 차량 내부 네트워크에도 새 압력을 만든다. 진단·OTA·텔레메트리 같은 비동기 데이터는 이더넷이 효율적이지만, **오디오·센서·제어 신호 — 동기·타이밍·피드백 루프가 중요한 도메인** — 은 확정적 저지연을 요구한다. 두 요구를 한 줄의 버스에 강제로 몰면 둘 다 못 하게 된다.

ADI 자동차 사업부 앤디 랜피어의 정리 ([[2026-05-11-adi-a2b-2-ethernet-tunneling-sdv]]):

> **하나의 버스로 모든 문제를 해결하는 '매직 버스'는 없다.** 각 버스가 잘하는 역할을 살려 설계를 최적화해야 한다.

[[automotive-audio-bus|A²B 2.0]]이 제시하는 답안 — **공존 + 터널링**:

| 트래픽 종류 | 담당 버스 | 통합 방식 |
|---|---|---|
| 비동기 데이터 (진단·OTA·텔레메트리) | 차량 이더넷 | 기간 네트워크 |
| 동기 오디오·마이크·RNC·PSZ | A²B 2.0 (확정적 62μs) | **OASPI 터널링**으로 이더넷에 얹힘 |

핵심 함의는 오디오 전용망이 더 이상 '고립된 섬'이 아니라 **차량 이더넷 아키텍처의 일부**로 동작한다는 점이다 — SDV가 요구하는 진단·OTA 업데이트 경로를 자연스럽게 흡수한다. 그러면서도 오디오 도메인의 확정적 지연·동기 성능은 보존된다. SDV가 단순히 "이더넷으로 다 합치는" 것이 아님을 보여 주는 구체 사례.

## 개발 방법론 — 시프트-레프트

검증(후반)과 네트워크(런타임) 못지않게 SDV가 압박하는 영역이 **개발 순서**다. 차량 플랫폼 개발 주기가 **3~4년**으로 짧아지면서(일부는 더 빠른 주기 요구), 실리콘이 나오길 기다리는 직렬 일정으론 SDV 요건(실시간·보안·유연성·SW 이식성)을 못 맞춘다 — [[infineon|인피니언]] 토마스 뵘 차량용 MCU 사업부문 수석부사장 발표 ([[2026-05-14-infineon-risc-v-shift-left-sdv]]).

답안은 [[shift-left-development|**시프트-레프트(Shift-Left)**]] — 가상 프로토타입과 디지털 트윈 위에서 **실리콘이 나오기 전** SW 개발·벤치마킹·프로파일링을 끝내는 방법론. 인피니언이 이를 위해 차세대 차량용 MCU에 오픈 ISA [[risc-v|**RISC-V**]]를 추가(AURIX 라인업의 TriCore·Arm과 병행)하고, DRIVECORE 번들에 RISC-V 가상 프로토타입 평가 환경·iLLDs·VDK·LLVM 컴파일러·디버그·트레이스 솔루션을 통합해 공급한다.

> 코어를 바꾸는 일이 아니라 **개발 순서를 바꾸는 일**. — 토마스 뵘 ([[2026-05-14-infineon-risc-v-shift-left-sdv]])

> '하드웨어를 기다리는 조직'에서 '가상 환경에서 먼저 완성도를 끌어올리는 조직'으로 바뀌는 것이다. 그 전환 속도가 곧 SDV 시대 경쟁력이 된다.

[[hardware-in-the-loop-simulation|HIL]]과의 관계는 보완 — HIL = 실차 데이터 후반 검증, 시프트-레프트 = 실리콘 출시 전 전반 개발. 두 흐름이 만나면 SDV의 검증·개발 파이프라인이 **양방향(가상 ↔ 실차)** 으로 닫힌다. 자세한 방법론·4가지 개발팀 준비 사항은 [[shift-left-development]] 페이지가 다룬다.

## 부수 요건 — 안전·보안 표준

SDV의 SW 비중이 커질수록 따라붙는 규제:

- **ISO 26262** — 차량 기능 안전(Functional Safety).
- **ISO 21434** — 차량 사이버 보안(Cybersecurity).

제어기가 복잡해질수록 **고장 주입 테스트(Fault Injection)** 가짓수가 수천 단위로 늘고, 통신 암호화(예: **MACsec**)와 **퍼징 테스트(Fuzzing)** 가 검증 항목에 추가된다.

## 다른 영역과의 연결

- **[[hardware-in-the-loop-simulation]]** — SDV의 검증 병목을 푸는 핵심 도구. 본 페이지의 "병목" 섹션이 곧 HIL 페이지의 존재 이유.
- **[[on-device-ai]]** — SDV의 자율주행·ADAS 제어기는 차량 위에서 돌아가는 전형적인 온디바이스 AI 시스템.
- **[[physical-ai]]** — 자율주행은 [[physical-ai]]의 모빌리티 응용 도메인이며, SDV는 그 SW 갱신 메커니즘.
- **[[automotive-audio-bus]]** — SDV 네트워크 통합의 구체 사례. "매직 버스는 없다 → 역할별 버스 분리 + 이더넷 터널링" 설계 철학.
- **[[adi]]** — A²B 2.0의 설계·표준화 주체. SDV 시대 차량 내부 네트워크 설계의 한 축.
- **[[shift-left-development]]** — SDV 개발 방법론 차원. 가상 프로토타입·디지털 트윈으로 실리콘 전 SW 완성도 선행. 본 페이지의 '검증' 후반과 짝.
- **[[risc-v]]** — SDV 요건(실시간·보안·유연성·이식성)에 응답하는 ISA 옵션. 시프트-레프트의 ISA 측 수단.
- **[[infineon]]** — AURIX 차량용 MCU 포트폴리오 공급사. RISC-V 추가 + DRIVECORE 번들 + 디지털 트윈 로드맵으로 SDV 개발 방법론 전환의 사례를 만든 주체.

## 출처

- [[2026-05-09-sdv-hil-verification-pipeline]] — e4ds 명세환 기자의 SDV 테크 리포트(NI/테크웨이즈 웨비나 소개).
- [[2026-05-11-adi-a2b-2-ethernet-tunneling-sdv]] — e4ds 배종인 기자, ADI A²B 2.0 발표 보도. SDV 네트워크 통합 사례.
- [[2026-05-14-infineon-risc-v-shift-left-sdv]] — e4ds 배종인 기자, 인피니언 기자간담회 보도. SDV 개발 방법론 차원(시프트-레프트 + RISC-V) 추가.
