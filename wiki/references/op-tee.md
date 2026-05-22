---
title: OP-TEE
date: 2026-05-22
tags: [security, tee, trustzone, arm, linux, globalplatform, open-source, trusted-firmware]
type: reference
status: active
source: https://www.trustedfirmware.org/projects/op-tee/
related: ["[[tee-trusted-execution-environment]]", "[[secure-boot]]", "[[nvidia]]", "[[2026-05-22-op-tee]]", "[[2026-05-22-jetson-linux-secure-boot]]"]
---

# OP-TEE

**OP-TEE**: 오픈소스 [[tee-trusted-execution-environment|TEE]] 구현체. Arm A-profile(Cortex-A, Armv8-A·Armv7-A) 시스템의 **TrustZone** 기술을 사용해, Linux 같은 비보안 커널의 **companion**으로 동작 ([[2026-05-22-op-tee]]).

## 요약 표

| 항목 | 값 |
| --- | --- |
| 분류 | TEE 구현체(오픈소스) |
| 대상 HW | Arm Cortex-A (Armv8-A, Armv7-A) |
| HW 보안 확장 | TrustZone |
| 짝(companion) OS | Linux (비보안 측 rich OS) |
| 표준 준거 | GlobalPlatform — TEE Internal Core API v1.1.x, TEE Client API v1.0 |
| 거버넌스 | Trusted Firmware 우산 |
| 공식 페이지 | https://www.trustedfirmware.org/projects/op-tee/ |

## API 구현 두 면

- **TEE Internal Core API v1.1.x** — Trusted Application 측이 호출하는 API. TA 개발자가 보는 면.
- **TEE Client API v1.0** — non-secure 측이 TEE와 통신하는 방법을 기술하는 API. rich OS 측 클라이언트가 보는 면.

이 두 API 쌍을 모두 구현한다는 점이 OP-TEE를 reference 구현 위치로 끌어올린다.

## 본 위키 내 등장 맥락

- [[tee-trusted-execution-environment]] 컨셉의 **첫 reference 구현체**. 컨셉 페이지의 정의·표준·HW 의존 단락 모두가 본 프로젝트의 자체 소개 문단으로부터 도출됨.
- [[secure-boot]] 컨셉이 정리한 **NVIDIA Jetson Linux의 보안 부팅 후 런타임 단**에서 사이드라인으로 가동되는 TEE 구현체.

## 산업 채택 사례 — NVIDIA Jetson Linux

NVIDIA Jetson Linux Developer Guide r38.4의 Secure Boot 페이지 ([[2026-05-22-jetson-linux-secure-boot]])는 OP-TEE를 **명시적 의존 부품**으로 사용한다. 두 가지 협력 패턴이 위키에 첫 출처로 들어옴:

| 기능 | OP-TEE 측 역할 |
| --- | --- |
| **UEFI Payload 암호화** | 사용자 정의 256비트 키를 EKB(Encrypted Key Blob)에 저장 → 시스템이 OP-TEE로 부팅하면 **user key PTA**가 EKB에서 키 추출 → UEFI(L4tLauncher)가 **TA를 호출**해 페이로드 복호화·인증. 실패 시 부팅 중단. |
| **UEFI 변수 보호** | 사용자 정의 128비트 인증 키를 EKB에 저장 → TA가 UEFI 변수에 대한 측정값을 계산 → UEFI가 측정 결과로 변조 감지 시 부팅 중단. |

요지: OP-TEE는 **secure boot의 정적 단계가 끝난 뒤에도 키 보관·런타임 검증을 분리된 보안 측에서 계속 수행**하는 부품으로 자리. NVIDIA Jetson은 Thor·Orin 양 시리즈에서 OP-TEE 통합을 공식 가이드한다.

## 후속 출처 슬롯

- AUTOSAR Adaptive·SDV 보안 OTA에서의 OP-TEE 채택.
- 온디바이스 AI 모델·키 보호 활용 사례(모델 가중치 봉인·추론 결과 서명).
- OP-TEE 자체의 인물·릴리스 이력·기여 구조.

## 출처

- [[2026-05-22-op-tee]] — Trusted Firmware 「OP-TEE」 프로젝트 페이지. 정의·API·HW 의존 사실의 1차 출처.
- [[2026-05-22-jetson-linux-secure-boot]] — NVIDIA Jetson Linux Developer Guide r38.4. OP-TEE의 첫 산업 채택 사례 출처.
