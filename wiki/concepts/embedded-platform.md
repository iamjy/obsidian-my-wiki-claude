---
title: 임베디드 플랫폼
date: 2026-05-21
tags: [embedded, platform, cpu, mcu, mpu, rtos, firmware, peripheral, register]
type: concept
status: active
source: n/a
related: ["[[platform]]", "[[embedded-bringup]]", "[[risc-v]]", "[[on-device-ai]]", "[[mipi-d-phy]]", "[[2026-05-21-embedded-platform-cpu]]", "[[2026-05-21-platform-meaning-types]]"]
---

# 임베디드 플랫폼

**임베디드 플랫폼**: 임베디드 제품을 만들기 위해 조합하는 세 구성요소의 묶음.

```
임베디드 플랫폼 = 하드웨어(CPU) + 소프트웨어(Firmware or OS) + 개발환경(Tool)
```

비용 중심으로 세 가지를 적절히 갖춰야 한다. 선택한 CPU에 따라 SW가 Firmware 형태가 될지 OS 위에서 돌지가 결정되고, OS를 쓰더라도 RTOS·Non-RTOS의 선택이 또 갈린다 ([[2026-05-21-embedded-platform-cpu]]).

본 위키 내 위치: [[embedded-bringup]]의 **1단계 "부품 산정"이 가리키는 의사결정의 골격**. 브링업 페이지가 "고르고 나서 부팅을 살리는 일"을 다룬다면, 본 페이지는 그 직전 단계의 **선택 프레임**. 더 상위 추상으로는 [[platform]] 메타 컨셉의 분류에서 **HW 플랫폼 + SW 플랫폼이 결합한 한 사례** — "공통 실행 환경"(SW 플랫폼) 측에 가까움 ([[2026-05-21-platform-meaning-types]]).

## 소프트웨어 선택 기준

| 기준 | 소프트웨어 종류 |
| --- | --- |
| Task 수가 많지 않음 / Task들 간 자원 공유 없음 / Task 간 우선순위 불필요 | **Firmware** |
| Task 수는 적지만 **우선순위 보장 필요** | **RTOS** |
| **같은 자원에 여러 Task가 접근** | **Non-RTOS** |

같은 OS 카테고리 안에서도 결정의 축이 두 개라는 점 — 우선순위 보장이 필요한가, 자원 공유가 필요한가 — 가 핵심.

## CPU = CPU Core + CPU Peripherals

CPU(마이크로프로세서)는 두 부분으로 나뉜다.

```
CPU = CPU Core + CPU Peripherals
```

- **CPU Core**: 연산 단위. ISA(ARM·x86·[[risc-v|RISC-V]] 등)와 비트수(8/16/32/64)로 정의.
- **CPU Peripherals**: 주변장치 **Controller**. USB Controller, Ethernet MAC Controller 등이 USB·이더넷 같은 주변장치와 CPU Core 사이를 연결. 즉 CPU의 연산 결과로 주변 HW를 제어하는 일을 담당.

### HW 관점에서 본 선정

회로 구성이 까다로운 주변장치에 대한 Controller가 칩 내부에 내장돼 있으면, 보드에 별도 회로를 구성하지 않아도 돼 **비용을 절감**할 수 있다. 따라서 HW 관점의 CPU 선정 = 어떤 Peripheral이 내장돼 있는가의 점검.

### SW 관점에서 본 선정

CPU가 몇 bit 프로세서인가가 중요. 예: **임베디드 리눅스 OS를 쓰려면 32bit 연산 지원 Core가 필요**. 따라서 SW 관점의 CPU 선정 = Core의 비트수와 연산 능력 점검.

## MPU vs MCU

구직사이트나 자료에서 혼용되는 두 단어의 명확한 구분:

| 구분 | 중심 | 정의 |
| --- | --- | --- |
| **MPU** (Micro **Processor** Unit) | CPU **Core** | CPU의 연산처리능력이 주를 이루는 CPU |
| **MCU** (Micro **Controller** Unit) | CPU **Peripheral** | CPU Core와 주변장치들 간의 회로가 CPU 내부에 잘 설계된 CPU |

같은 "CPU"라는 단어 안에 두 가지 설계 철학이 들어 있다 — 연산 우위(MPU) vs 통합 우위(MCU). 자동차 도메인의 [[risc-v|AURIX 같은 차량용 MCU]]는 후자의 극단, 데이터센터 CPU(예: 인텔 제온)는 전자의 극단에 가깝다.

## 임베디드 SW의 본질 — 레지스터 설정 코드

CPU Core로 하여금 주변장치(HW)를 제어하게 하려면? 두괄식 결론:

> C 같은 프로그래밍 언어를 사용해 **레지스터의 값을 설정하는 것**.

주변장치 내에 레지스터(기억소자)가 있는지 여부에 따라 두 경로:

- **있는 경우**: 주변장치 내 레지스터를 직접 설정.
- **없는 경우**: 기억소자를 갖춘 HW(CPU Peripheral의 I/O Controller 같은)에 연결해 그쪽 레지스터를 설정.

→ **임베디드 소프트웨어란 CPU Peripheral 내에 존재하는 특정 레지스터들의 값을 설정하는 실행 코드** ([[2026-05-21-embedded-platform-cpu]]).

이 정의는 [[embedded-bringup]]에서 어셈블리 스타트업 코드가 Reset 벡터 이후 가장 먼저 하는 일(레지스터 초기화)과 동일한 본질을 가리킨다. 부트로더·드라이버 모두 이 정의의 시간축 위에 있다.

## 다른 영역과의 연결

- **[[platform]]** — 본 페이지의 상위 메타 컨셉. "플랫폼"이라는 단어가 HW·SW·서비스·비즈니스 네 도메인에서 누적적으로 사용되어 온 역사 위에 본 페이지의 **임베디드 플랫폼** 정의가 위치. 본 페이지가 "임베디드 도메인에서 부품 산정 시 무엇을 보나"라면, [[platform]]은 "그 위 모든 도메인에서 '플랫폼'이라는 단어가 무엇을 의미해 왔나".
- **[[embedded-bringup]]** — 본 페이지(선정 프레임) → 브링업 1단계(부품 산정 점검) → 2단계(첫 부팅) 의 시간 순서. 본 페이지의 SW 선택 기준 표가 갈리는 지점에 따라 브링업에서 부트로더·커널 빌드 구성이 달라진다. 브링업 페이지가 보고한 "1단계 부실 → 비트 플립 같은 중반 사고"의 출발점이 본 페이지의 데이터시트 항목들.
- **[[risc-v]]** — 본 페이지의 CPU Core 자리에 들어갈 ISA 선택지의 새 항목. MPU/MCU 분류 프레임은 ISA 중립이므로, ARM 기준으로 쓰인 본 글의 분류는 RISC-V로 그대로 이식 가능. AURIX의 TriCore+Arm+RISC-V 멀티 아키텍처는 MCU 측 사례.
- **[[on-device-ai]]** — "임베디드 리눅스 OS에는 32bit Core가 필요"의 일반화: 온디바이스 AI 스택의 **시스템 SW 포팅**은 본 페이지의 비트수 ↔ OS 매칭 위에서 동작. NPU/GPU 같은 가속기는 본 페이지 용어로는 CPU Peripheral 카테고리의 한 종류(또는 SoC 내 별도 도메인).
- **[[mipi-d-phy]]** — 카메라·디스플레이를 위한 고속 인터페이스. 본 페이지 용어로는 CPU Peripheral의 한 형태(MIPI CSI-2/DSI Controller). 본 페이지 SW 본질 정의("레지스터 설정 코드")가 MIPI 레인 설정·LP/HS 모드 전환에서 그대로 적용됨.

## 출처

- [[2026-05-21-embedded-platform-cpu]] — devsophia, 「01 임베디드 플랫폼 : CPU」 (티스토리, 2019-05-03). 참고 도서: 유명환, 『Fun + Fun 뻔뻔하게 배우는 임베디드 리눅스』(지앤선, 2010).
- [[2026-05-21-platform-meaning-types]] — Karen, 「개발자의 삶 - 플랫폼이란」 (OKKY, 2018). 본 페이지가 어느 상위 분류에 속하는지의 출처.
