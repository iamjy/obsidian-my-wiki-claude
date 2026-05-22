---
title: "01 임베디드 플랫폼 : CPU"
date: 2026-05-21
tags: [embedded, platform, cpu, mcu, mpu, rtos, firmware, peripheral]
type: ingest
status: active
source: raw/01 임베디드 플랫폼  CPU.md
related: ["[[embedded-platform]]", "[[embedded-bringup]]"]
---

# 01 임베디드 플랫폼 : CPU

원문: devsophia, 「01 임베디드 플랫폼 : CPU」, 티스토리 블로그 (2019-05-03). `raw/01 임베디드 플랫폼  CPU.md`. 참고 도서로 유명환 『Fun + Fun 뻔뻔하게 배우는 임베디드 리눅스』(지앤선, 2010)를 명시.

## Summary

임베디드 시스템 입문자를 대상으로, **임베디드 플랫폼 = HW(CPU) + SW(Firmware/OS) + 개발환경(Tool)** 이라는 정의에서 출발해 (a) 어떤 소프트웨어를 고를지(Firmware/RTOS/Non-RTOS), (b) 어떤 CPU를 고를지(MPU vs MCU), (c) 임베디드 SW가 결국 무엇을 하는 코드인지를 한 페이지로 정리한 글. **CPU = CPU Core + CPU Peripherals** 라는 분해 위에서, HW 선정은 Peripheral을, SW 선정은 Core(연산 비트수)를 본다는 관점을 제시. 마지막에는 "임베디드 SW란 CPU Peripheral 내 특정 레지스터의 값을 설정하는 실행 코드"라는 두괄식 정의로 닫는다.

본 위키에서는 [[embedded-bringup]]의 "1단계 부품 산정"이 가리키는 의사결정의 골격 — 무엇을 보고 무엇을 고르는가 — 을 제공한다. 브링업 페이지가 "고르고 나서 부팅을 살리는 일"이라면, 본 글은 그 직전 단계의 선택 프레임.

## Key points

### 임베디드 플랫폼의 3구성요소

**임베디드 플랫폼 = HW(CPU) + SW(Firmware or OS) + 개발환경(Tool)**. 원하는 제품을 완성하기 위해 비용 중심으로 위 세 가지를 적절히 조합. 선택한 CPU에 따라 SW가 Firmware 형태가 될지 OS 위에서 돌지가 갈리고, OS를 쓰더라도 RTOS·Non-RTOS의 선택이 또 갈린다.

### 소프트웨어 선택 기준

| 기준 | 소프트웨어 종류 |
| --- | --- |
| Task 수가 많지 않음 / 자원 공유 없음 / 우선순위 불필요 | **Firmware** |
| Task 수는 적지만 우선순위 보장 필요 | **RTOS** |
| 같은 자원에 여러 Task가 접근 | **Non-RTOS** |

### CPU = CPU Core + CPU Peripherals

- **CPU Peripheral**: 주변장치 Controller. USB Controller·Ethernet MAC Controller 등. CPU 연산 결과로 주변 HW를 제어하는 일을 담당.
- HW 관점: 회로 구성이 까다로운 주변장치에 대한 Controller가 칩 내부에 내장돼 있으면 별도 회로를 구성하지 않아도 돼 **비용 절감**.
- SW 관점: CPU가 몇 bit 프로세서인지, 즉 연산 처리 능력이 중요. **임베디드 리눅스 OS를 쓰려면 32bit 연산 지원 Core가 필요**.

### MPU vs MCU

구직사이트에서 혼용되는 두 단어의 본 글의 정의:

- **MPU (Micro Processor Unit)**: CPU Core가 중심이 되어 **CPU 연산처리능력이 주를 이루는** CPU.
- **MCU (Micro Controller Unit)**: CPU Peripheral이 중심이 되어 **CPU Core와 주변장치들 간의 회로가 CPU 내부에 잘 설계된** CPU.

### 임베디드 SW의 본질 — 레지스터 설정 코드

CPU Core로 하여금 주변장치(HW)를 제어하게 하려면? 두괄식 결론: **C 같은 프로그래밍 언어를 사용해 레지스터의 값을 설정하는 것**.

- 주변장치 내에 레지스터(기억소자)가 **있는 경우**: 주변장치 내 레지스터를 직접 설정.
- **없는 경우**: 기억소자를 갖춘 HW(CPU Peripheral의 I/O Controller 같은)에 연결해 그쪽 레지스터를 설정.

→ 즉, **임베디드 소프트웨어란 CPU Peripheral 내에 존재하는 특정 레지스터들의 값을 설정하는 실행 코드**.

## Quotes

> 임베디드 플랫폼 = 하드웨어(CPU) + 소프트웨어(Firmware or OS) + 개발환경(Tool)

> MPU (Micro Processor Unit)은 CPU Core가 중심이 되어 CPU의 연산처리능력이 주를 이루는 CPU를 의미하고, MCU (Micro Controller Unit)은 CPU Peripheral이 중심이 되어 CPU Core와 주변장치들간의 회로가 CPU내부에 잘 설계되어있는 CPU를 의미한다.

> 즉, 임베디드 소프트웨어란 CPU Peripheral 내에 존재하는 특정 레지스터들의 값을 설정하는 실행 코드이다.

## Connections

- [[embedded-platform]] — 본 ingest의 본문 거의 전부가 이 신규 concept에 흡수됨. 본 글이 위키의 임베디드 클러스터에 깔리는 **정의 층위(layer 0)** 를 제공.
- [[embedded-bringup]] — 본 ingest가 정의한 'CPU·SW·Tool 선정' 의사결정이 [[embedded-bringup]] 6단계의 **1단계 "부품 산정"의 골격**. 본 ingest = 어떤 기준으로 고르느냐(framework), bringup 페이지 = 그 선택의 부실이 어떤 사고로 이어지는가(비트 플립 등). 두 페이지가 시간축으로 직전·직후로 연결됨.
- [[risc-v]] — 본 글은 ARM/x86 이전의 일반 CPU 분류 프레임(Core vs Peripheral, MPU vs MCU)을 제시. RISC-V는 그 Core 자리에 들어갈 ISA 선택지의 새 항목으로, 본 글의 분류 프레임은 ISA 중립.
- [[on-device-ai]] — "임베디드 리눅스 OS에는 32bit Core가 필요" 같은 비트수 ↔ OS 매칭 명제가 본 글의 핵심. 온디바이스 AI 스택의 시스템 SW 포팅도 같은 매칭 위에서 돌아간다.
