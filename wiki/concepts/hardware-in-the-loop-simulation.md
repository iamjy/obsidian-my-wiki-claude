---
title: HIL (Hardware-in-the-Loop Simulation)
date: 2026-05-09
tags: [hil, verification, simulation, automotive, ci-cd, fault-injection, sdv]
type: concept
status: active
source: n/a
related: ["[[sdv-software-defined-vehicle]]", "[[national-instruments]]", "[[embedded-bringup]]", "[[physical-ai-sensors]]", "[[mipi-d-phy]]", "[[sensor-architecture]]", "[[shift-left-development]]", "[[infineon]]", "[[2026-05-09-sdv-hil-verification-pipeline]]", "[[2026-05-10-physical-ai-sensors-1-architecture]]", "[[2026-05-14-infineon-risc-v-shift-left-sdv]]"]
---

# HIL (Hardware-in-the-Loop Simulation)

실제 차량(또는 로봇·산업장비) 대신 **모델링된 환경**을 제어기에 입력해 그 반응을 검증하는 방식. 자동차 ECU 검증 시장에서 수십 년간 표준 방법론으로 자리잡았다 ([[2026-05-09-sdv-hil-verification-pipeline]]).

## 기존 HIL의 한계

가상 데이터는 실제 도로의 **미세한 변수와 센서 노이즈**를 완벽히 재현하지 못한다. 결과:

1. HIL 단계에서는 통과한 제어기가 실차 테스트에서 결함을 드러낸다.
2. 결함 발견이 늦어 **개발 기간 연장과 비용 상승**으로 이어진다.

이 가상-현실 갭이 [[sdv-software-defined-vehicle|SDV]] 시대에는 더 치명적이다 — OTA로 자주 갱신되는 코드를 매번 실차로 검증할 수 없기 때문.

## '실전형 HIL' — Direct Injection

NI와 테크웨이즈가 제시한 해법. 모델링된 가상 데이터 대신, **실차가 도로에서 기록한 로우 데이터(Raw Data)** 를 그대로 주입한다.

핵심 메커니즘 — **다이렉트 인젝션(Direct Injection)**:

- 카메라와 제어기 사이의 데이터 패스를 완전히 장악.
- 제어기가 "지금 가상 환경이 아니라 실제 도로 위에 있다"고 착각하도록 함.
- 데이터 변형·컨버전 과정에서 발생하는 오차를 **원천적으로 차단**, 실제와 100% 동일한 신호 주입.

대표 사례: **인캐빈(In-cabin) 모니터링 유닛 HIL**. 카메라 → 제어기 데이터 패스를 직접 가로채 실차 로우 영상을 흘려준다. 이 지점에서 [[mipi-d-phy|MIPI CSI-2]] 같은 카메라 인터페이스 지식이 그대로 활용된다.

## 24시간 자동 CI/CD 검증 파이프라인

SDV는 SW가 빈번히 수정되므로, 사람이 테스트 케이스를 수동 입력하는 방식으로는 개발 주기를 못 따라간다. NI [[national-instruments|VeriStand]]의 **Python API** 기반 자동화가 해법:

```
1. 개발자가 서버에 코드 커밋(Commit)
2. HIL 장비가 감지 → Python 스크립트 자동 구동
3. 24시간 무인으로 수만 가지 테스트 수행
4. 결과 리포트를 서버로 자동 전송
```

폐쇄적 타사 장비와 달리 **개방형 플랫폼**이라는 점이 이 자동화의 전제 조건.

## 적용 영역의 확장 — 오프하이웨이

승용차에 국한되지 않는다. 지게차·굴착기 같은 **오프하이웨이(Off-Highway)** 차량에서도 NI **PXI 리얼타임 플랫폼**이 활약 — 복잡한 유압 물리 모델을 실시간 연산하고 고전류 피드백 신호를 제어기에 주입함으로써, **실제 장비 없이 사무실 책상 위에서 거대 건설 기계의 동작을 모사**.

## 안전·보안 자동화 — Fault Injection / Fuzzing

[[sdv-software-defined-vehicle|SDV]]에 따라붙는 **ISO 26262**(기능 안전), **ISO 21434**(사이버 보안) 준수도 HIL의 영역으로 들어온다.

- **고장 주입(Fault Injection)** — 신호선을 물리적으로 끊거나 쇼트시키는 테스트. 제어기 복잡도 증가에 따라 가짓수가 수천 단위. NI **SLSC** 하드웨어 플랫폼이 자동화하며 인적 오류를 막고 인증 레포트까지 자동 생성.
- **MACsec 통신 암호화** — HW 레벨에서 지원.
- **퍼징 테스트(Fuzzing)** — 무작위 데이터 주입으로 취약점 발굴.

## 임베디드 개발 사이클에서의 위치

[[embedded-bringup#제품 개발 사이클에서의 위치|임베디드 6단계]] 관점에서 보면, HIL은 다음 두 단계의 **산업 규모 자동화 형태**다.

| 임베디드 6단계 | HIL의 역할 |
|---|---|
| 3단계: SW 안정성 확보 | 실전형 HIL + 24시간 CI/CD 파이프라인 |
| 4단계: 인증 테스트 통과 | Fault Injection + 인증 레포트 자동 생성 (ISO 26262/21434) |

즉 HIL은 자동차 도메인에서 임베디드 6단계의 후반부를 산업 표준 인프라로 굳혀 놓은 결과물이다.

## 휴머노이드 도메인으로의 이식

같은 사고가 자동차를 넘어 [[sensor-architecture|휴머노이드/피지컬 AI]]로 이식되고 있다. 인피니언–엔비디아의 협력에서 **가상 환경의 센서·액추에이터 디지털 트윈으로 HW 제작 이전 단계에서 동작·인지 기능을 검증**하는 흐름이 같은 형식이다 ([[2026-05-10-physical-ai-sensors-1-architecture]]). 자동차의 ECU HIL과 휴머노이드의 디지털 트윈 검증은 도메인이 다를 뿐 **"실물 이전에 검증을 마친다"**는 같은 사고를 공유한다.

## 시프트-레프트와의 짝 관계

[[infineon|인피니언]]이 RISC-V MCU 발표와 함께 제시한 [[shift-left-development|시프트-레프트(Shift-Left)]] 방법론 ([[2026-05-14-infineon-risc-v-shift-left-sdv]])은 본 페이지와 **시간축이 보완적**이다.

| 단계 | 도구 | 데이터 원천 |
|---|---|---|
| **실리콘 출시 전 (전반)** | 시프트-레프트 — 가상 프로토타입·디지털 트윈 | 시뮬레이션 모델 |
| **실리콘 출시 후 (후반)** | 본 페이지 — 실전형 HIL + 24시간 CI/CD | **실차 로우 데이터 Direct Injection** |

두 흐름이 만나면 SDV의 개발·검증 파이프라인이 **양방향으로 닫힌다** — 가상에서 시작해 실차에서 끝나는 단방향이 아니라, 실차 데이터가 다시 가상 모델을 보정하는 디지털 트윈 진화까지 포함한 폐쇄 루프. 인피니언이 RISC-V 가상 프로토타입을 디지털 트윈으로 발전시키겠다는 로드맵은 이 폐쇄 루프를 의식한 설계.

## 출처

- [[2026-05-09-sdv-hil-verification-pipeline]] — e4ds 명세환 기자의 SDV 테크 리포트(NI/테크웨이즈 웨비나).
- [[2026-05-10-physical-ai-sensors-1-architecture]] — 휴머노이드 도메인의 디지털 트윈 검증 사례(인피니언–엔비디아).
- [[2026-05-14-infineon-risc-v-shift-left-sdv]] — 인피니언 RISC-V + 시프트-레프트. 본 페이지의 후반 검증 흐름과 짝을 이루는 전반 개발 흐름.
