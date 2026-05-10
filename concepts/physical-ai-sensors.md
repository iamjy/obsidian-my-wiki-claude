---
title: 피지컬 AI 센서와 센서 퓨전
date: 2026-05-09
tags: [physical-ai, sensors, sensor-fusion, perception, lidar, imu]
type: concept
status: active
source: n/a
related: ["[[physical-ai]]", "[[on-device-ai]]", "[[mipi-d-phy]]", "[[sensor-architecture]]", "[[intelligent-sensor]]", "[[2026-05-09-physical-ai-industry-future-3-sensors]]", "[[2026-05-09-physical-ai-industry-future-1-human-machine-interaction]]", "[[2026-05-09-mipi-d-phy-basics]]", "[[2026-05-10-physical-ai-sensors-1-architecture]]", "[[2026-05-10-physical-ai-sensors-2-environment-edge]]"]
---

# 피지컬 AI 센서와 센서 퓨전

[[physical-ai]]의 4구성요소 중 **감각(Perception)** 슬롯을 담당하는 영역. 센서는 단순 데이터 수집 장치가 아니라 피지컬 AI가 자율성과 적응성을 확보하는 **출발점**이다. 인간의 오감에 대응해 외부 자극을 전기 신호로 변환하고, AI가 처리·학습할 수 있는 형태로 만든다.

## 5범주 분류

[[2026-05-09-physical-ai-industry-future-3-sensors]] 기준.

| 범주 | 대표 센서 | 주요 용도 |
|---|---|---|
| 시각 | 카메라 / LiDAR / **mmWave 레이더** / 적외선 | 차선·객체 인식, 3D 지도·거리 측정, 속도 감지. mmWave는 [[texas-instruments\|TI]] 사례에서 **투명 물체 검출 + 비·먼지·연기·조명 영향 적음**의 보조 이상 역할로 부각 ([[2026-05-10-physical-ai-sensors-2-environment-edge]]). |
| 청각 | 마이크 / 초음파 | 음성 인식·방향 추적, 근거리 장애물 회피 |
| 촉각 | 압력 / 진동 / 힘(Force-Torque) | 섬세한 물체 조작, 안전한 인간-로봇 상호작용 |
| 위치·동작 | IMU(가속도계·자이로) / GPS / 자기 | 균형 유지, 항로 추적 |
| 환경 | 온도 / 습도 / 가스 / 광 | 작업 환경 변화 감지 |

## 센서 퓨전

여러 센서 데이터를 결합해 단일 센서가 줄 수 없는 종합 판단을 만드는 기법. 자율주행차의 충돌 회피, 드론의 고도 유지, 로봇의 균형 제어 같은 실시간 제어 루프는 센서 퓨전 없이는 성립하지 않는다.

자율주행차의 카메라·LiDAR·레이더·GPS 동시 활용이 대표적이다. 각 센서가 보완적 정보(시각 인식 / 정밀 거리 / 속도 / 절대 위치)를 제공하므로, 단일 센서의 약점(예: 카메라의 야간·악천후 취약, LiDAR의 의미 인식 부족)을 다른 센서가 메운다.

## 도메인별 센서 조합

| 도메인 | 조합 |
|---|---|
| 자율주행차 | 카메라 + LiDAR + 레이더 + GPS + 초음파 |
| 드론 | IMU + GPS + 비전 + 초음파 |
| 휴머노이드 로봇 | IMU + RGB-D 카메라 + Force-Torque + 촉각 + 마이크 |

## 센서 → SoC 인터페이스

센서가 만든 전기 신호는 결국 SoC로 들어가야 AI가 다룰 수 있다. 그 통로의 사실상 표준은 시각 카테고리(특히 카메라)에서 **MIPI [[mipi-d-phy|D-PHY]] 위의 CSI-2** 프로토콜이다. 데이터 레인 수와 LP/HS 모드의 속도 상한이 동시 입력 가능한 카메라 수·해상도·프레임레이트의 천장을 정한다. ([[2026-05-09-mipi-d-phy-basics]])

## 분류를 넘어 — 센서 아키텍처

위 5범주·퓨전·도메인 조합은 센서를 **무엇을 쓸지**의 관점에서 정리한 분류다. 그러나 [[2026-05-10-physical-ai-sensors-1-architecture]]는 휴머노이드 단계에 들어서면서 경쟁의 무게중심이 **'센서 개수'에서 '센서 아키텍처'로** 이동했다고 진단한다. 좌표·시간·지연·품질·안전을 한 번에 다루는 시스템 설계 언어가 새 경쟁 기준이며, 그 디테일은 [[sensor-architecture]] 페이지에서 다룬다.

같은 시리즈 ②편([[2026-05-10-physical-ai-sensors-2-environment-edge]])은 다시 한 단계 깊이 들어가 센서 자체에 신호처리·판단 기능을 내장하는 [[intelligent-sensor|지능형 센서]] 흐름까지 짚는다 — 분류(범주) → 설계(아키텍처) → 부품 속성(지능형)의 3단 구조.

## 전략적 위치

[[2026-05-09-physical-ai-industry-future-3-sensors]]에 따르면 센서 기술은 국가 경쟁력과 직결되며, 자율주행차·로봇 산업에서 센서의 **국산화와 고도화**는 필수 과제로 꼽힌다. 주요국은 이를 전략 기술로 지정해 R&D·투자를 확대하고 있다.

## 출처

- [[2026-05-09-physical-ai-industry-future-3-sensors]] — 본 페이지의 1차 출처(센서 5범주·센서 퓨전·도메인별 조합·전략적 명제).
- [[2026-05-09-physical-ai-industry-future-1-human-machine-interaction]] — 4구성요소 프레임의 '감각' 슬롯을 정의한 글.
- [[2026-05-10-physical-ai-sensors-1-architecture]] — '센서 개수 → 센서 아키텍처' 전환 명제. [[sensor-architecture]] 페이지로 분리.
- [[2026-05-10-physical-ai-sensors-2-environment-edge]] — mmWave/투명 물체 검출, 지능형 센서 분산 구조 등 시각 카테고리·지능형 센서 항목의 추가 출처.
