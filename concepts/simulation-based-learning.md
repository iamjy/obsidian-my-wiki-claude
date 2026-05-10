---
title: 시뮬레이션 기반 학습
date: 2026-05-09
tags: [simulation, reinforcement-learning, sim-to-real, physical-ai]
type: concept
status: active
source: n/a
related: ["[[physical-ai]]", "[[on-device-ai]]", "[[world-foundation-model]]", "[[etri]]", "[[nvidia]]", "[[2026-05-09-physical-ai-simulation-on-device]]", "[[2026-05-09-physical-ai-industry-future-1-human-machine-interaction]]"]
---

# 시뮬레이션 기반 학습

물리 세계의 모델을 가상 환경에 옮긴 뒤, 그 안에서 강화학습이나 모방학습을 반복해 정책을 획득하는 접근. [[physical-ai]]의 두 핵심 축 중 하나.

## 왜 필요한가

현실 데이터만으로 [[physical-ai]]를 학습시키려 할 때 발생하는 한계:

- **비용 문제.** 실제 로봇·웨어러블 장비를 동원한 반복 실험은 인적·물적 비용이 큼.
- **안전 문제.** 사람의 넘어짐, 충돌, 추락 같은 상황은 그 자체로 위험해 반복 수집이 불가능.
- **극단 상황 데이터 부재.** 정상 동작 데이터는 풍부하지만, 실패 케이스 데이터는 본질적으로 희소함.

> "사람이 넘어지는 상황을 실제로 반복 실험할 수는 없다. 시뮬레이션은 피지컬 AI에서 선택이 아닌 필수다." — [[etri]] 정영준 본부장 ([[2026-05-09-physical-ai-simulation-on-device]])

## ETRI 웨어러블 보조 수트 사례

- 실제 인체 데이터를 기반으로 가상 환경 구축.
- 시뮬레이터 안에서 수천 회 강화학습 반복.
- 결과: 사용자의 움직임 의도를 예측해 적절한 타이밍·방향으로 보조력을 제공하는 제어 모델.

## 시뮬레이션 플랫폼 사례 ([[nvidia]])

[[2026-05-09-physical-ai-industry-future-1-human-machine-interaction]]에 따르면 현실 세계에서 AI를 직접 훈련시키는 것은 비용·위험이 크기 때문에 시뮬레이션 플랫폼이 핵심 도구가 된다.

- **Omniverse** — 산업 디지털 트윈·시뮬레이션 플랫폼.
- **Isaac Sim** — 로봇 학습·검증용 시뮬레이터.
- **Cosmos** — 물리 법칙을 이해하는 [[world-foundation-model]]. 가상 훈련 결과가 현실에서도 정확히 작동하도록 돕는 sim-to-real 보완 축.

## 한계

시뮬레이션만으로는 실제 환경에서의 즉각 반응성이 보장되지 않는다. 따라서 [[on-device-ai]]와 결합되어야 의미를 갖는다 (sim-to-real 갭 문제). 모델 차원의 보완 축은 [[world-foundation-model]]이 담당.

## 출처

- [[2026-05-09-physical-ai-simulation-on-device]] — ETRI 웨어러블 보조 수트 사례.
- [[2026-05-09-physical-ai-industry-future-1-human-machine-interaction]] — Omniverse / Isaac Sim / Cosmos 플랫폼 사례.
