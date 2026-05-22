---
title: NI (National Instruments)
date: 2026-05-09
tags: [ni, national-instruments, automotive, verification, hil, test-equipment]
type: reference
status: active
source: n/a
related: ["[[hardware-in-the-loop-simulation]]", "[[sdv-software-defined-vehicle]]", "[[2026-05-09-sdv-hil-verification-pipeline]]"]
---

# NI (National Instruments)

자동차 제어기 검증 시장을 수십 년간 이끌어온 글로벌 계측·검증 장비 회사. 본 위키 안에서는 [[sdv-software-defined-vehicle|SDV]] 시대 [[hardware-in-the-loop-simulation|HIL]] 솔루션의 핵심 플랫폼 공급자로 등장한다 ([[2026-05-09-sdv-hil-verification-pipeline]]).

## 본 위키에 등장하는 NI 플랫폼

| 플랫폼 | 역할 |
|---|---|
| **VeriStand** | NI 핵심 SW. **Python API** 기반 개방형 플랫폼. 코드 커밋 → 자동 스크립트 구동의 24시간 CI/CD 검증 파이프라인 토대. |
| **PXI 리얼타임** | 복잡 시스템 실시간 시뮬레이션 HW. 차량은 물론 지게차·굴착기 같은 **오프하이웨이(Off-Highway)** 차량의 유압 모델 실시간 연산·고전류 피드백 신호 주입에 사용. |
| **SLSC** | 고장 주입(Fault Injection) 자동화 HW. 신호선 단선·쇼트 같은 수천 가지 테스트를 자동 수행하고, 요구사항 관리 도구 연동으로 **인증 레포트 자동 생성**. ISO 26262/21434 준수의 핵심 인프라. **MACsec** 통신 암호화 HW 레벨 지원, 퍼징 테스트도 가능. |

## 한국 시장 파트너십

- 한국 NI + **테크웨이즈**(국내 시스템 통합 파트너) 분업 구조.
  - NI: 글로벌 표준 HW 아키텍처.
  - 테크웨이즈: 한국 고객의 까다로운 요구를 현장에서 해결해온 노하우.
  - 결합 형태: **턴키(Turn-key) 솔루션**.
- 본 위키 등장 인물: NI **김남규 과장**, **허관회 책임** (2026-04-07 웨비나 발표자).

## 전략적 포지션

- 핵심 차별점: **개방형 플랫폼**. Python API 등 외부 자동화와의 결합이 자유로워, 폐쇄적 타사 장비와 구분된다.
- 타깃 메시지: "엔지니어가 검증 환경을 처음부터 구축하지 말고, 검증된 NI 플랫폼 위에 시간을 아껴 혁신적인 차를 만드는 데 집중하라."

## 출처

- [[2026-05-09-sdv-hil-verification-pipeline]] — e4ds SDV 테크 리포트.
