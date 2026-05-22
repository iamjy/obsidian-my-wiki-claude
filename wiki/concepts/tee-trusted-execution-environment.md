---
title: TEE (Trusted Execution Environment)
date: 2026-05-22
tags: [security, tee, trustzone, arm, secure-world, globalplatform, embedded]
type: concept
status: active
source: n/a
related: ["[[op-tee]]", "[[secure-boot]]", "[[embedded-bringup]]", "[[embedded-platform]]", "[[risc-v]]", "[[sdv-software-defined-vehicle]]", "[[nvidia]]", "[[2026-05-22-op-tee]]", "[[2026-05-22-jetson-linux-secure-boot]]"]
---

# TEE (Trusted Execution Environment)

**TEE**: 메인 OS(통상 Linux 같은 비보안 "rich OS")와 분리된, **HW로 격리된 실행 환경**. 키/자격 증명/지문 같은 민감 자산과 그것을 다루는 코드를 rich OS의 침해로부터 보호하기 위한 보안 영역. Arm A-profile(Cortex-A) 계열에서는 **TrustZone**이 그 HW 격리를 제공한다 ([[2026-05-22-op-tee]]).

본 페이지는 위키 보안 클러스터의 **추상 정의 층**이다. 인접 컨셉 [[secure-boot]]가 부팅 체인 측을 다루고, 본 페이지는 그 체인의 마지막 검증 단 이후에도 런타임에서 보호되는 **격리된 실행 환경**의 면을 다룬다. 첫 출처([[2026-05-22-op-tee]], 1문단 블러브) 이후 [[2026-05-22-jetson-linux-secure-boot]] (NVIDIA Jetson Linux 통합)로 산업 채택 컨텍스트가 보강됨.

## 구조 — 두 세계 모델

| 측 | 통상적 구성 |
| --- | --- |
| **Non-secure 측 (rich OS)** | Linux 같은 범용 OS. 애플리케이션·드라이버 대부분이 이쪽에서 동작. |
| **Secure 측 (TEE)** | TrustZone으로 격리된 보안 OS 위에서 **Trusted Application(TA)** 들이 동작. 키 저장·암호 연산·인증·DRM 같은 민감 작업 담당. |

두 측은 동일한 CPU 코어를 시분할로 사용하되, **HW가 보호하는 경계**(TrustZone)를 통해 메모리·페리페럴 접근이 격리된다.

## 표준 — GlobalPlatform

GlobalPlatform이 TEE의 사실상 표준화 주체. 본 위키가 인용 가능한 명세 두 가지:

- **TEE Internal Core API v1.1.x** — Trusted Application 측이 호출하는 API. TA 개발자가 보는 면.
- **TEE Client API v1.0** — non-secure 측이 TEE와 통신하는 방법을 기술하는 API. rich OS 측 클라이언트가 보는 면.

이 두 API 쌍이 "non-secure ↔ secure 호출 규약"의 표면을 정한다. OP-TEE는 이 두 API를 모두 구현한 reference 구현체 ([[op-tee]]).

## HW 의존성 — TrustZone

- 현 시점 출처 기준, TEE 구현은 **Arm Cortex-A의 TrustZone**을 1차 HW 백엔드로 가정.
- Cortex-M(MCU 클래스)에는 별도의 TrustZone-M이 존재(본 위키 미커버, 출처 들어오면 추가).
- **[[risc-v]]** 도메인에는 TrustZone이 없고 PMP(Physical Memory Protection)·Keystone 등 별도 보안 접근이 존재 — 본 위키의 RISC-V/AURIX 트랙이 자동차 보안 명제에 닿을 때 분기 지점이 됨(향후 출처 대기).

## 본 위키 내 위치 — 보안 클러스터의 추상 정의 층

본 페이지가 갖는 역할은 정의·API 표면·HW 의존 사실의 정리. **부팅 체인 측은 [[secure-boot]]** 가 별도로 다룬다. 두 페이지의 관계:

- **본 페이지 (TEE)** — *어디에서 보안 작업이 일어나는가*. HW로 격리된 실행 환경의 정의·표준·HW 의존.
- **[[secure-boot]]** — *어떻게 신뢰가 단계 사이로 전달되는가*. 부팅 체인의 검증 흐름.

둘은 OP-TEE의 실제 채택 사례에서 한 쌍으로 만난다 — TEE가 secure boot의 일부 단(EKB 키 추출·UEFI 페이로드 복호·변수 측정)을 맡는 형태 ([[2026-05-22-jetson-linux-secure-boot]]).

### 시점·사용 패턴 — Jetson Linux 사례

본 페이지의 정의에 시점·사용 패턴 두 슬롯을 채워 넣음:

- **TEE 초기화 시점**: 부트로더가 UEFI로 제어를 넘긴 뒤 **OP-TEE가 UEFI와 병행 실행**된다(NVIDIA Jetson). 즉 [[embedded-bringup]] 2단계(Reset → 부트로더 → 커널)의 부트로더 직후 단에 끼어드는 사이드라인.
- **TEE Client API 사용 패턴**: non-secure 측의 UEFI(L4tLauncher)가 **TA를 호출**해 UEFI 페이로드 복호화·인증, UEFI 변수 무결성 측정 같은 보안 부가 기능을 위임. 키는 EKB(Encrypted Key Blob)에서 user key PTA가 추출.

### 후속 출처를 기다리는 슬롯

- [[sdv-software-defined-vehicle]]의 ISO 21434 / secure OTA 요구가 TEE 위에서 어떻게 충족되는지.
- [[on-device-ai]]의 모델·키 보호가 TEE 안으로 들어가는 패턴(예: 모델 가중치 봉인, 추론 결과 서명).
- [[risc-v]] 도메인의 비-TrustZone 답안(PMP·Keystone 등).
- Cortex-M의 TrustZone-M(MCU 클래스 TEE).

## 다른 영역과의 연결

- **[[secure-boot]]** — 자매 컨셉. 본 페이지가 *어디에서*(격리된 환경), [[secure-boot]]가 *어떻게*(단계 간 신뢰 전달). 두 페이지가 OP-TEE의 Jetson Linux 통합에서 한 쌍으로 만남.
- **[[op-tee]]** — 본 컨셉의 첫 reference 구현. 표준 두 API 모두 구현, Arm Cortex-A + TrustZone 위에서 Linux companion으로 동작. NVIDIA Jetson에서 산업 채택.
- **[[embedded-bringup]]** — Reset 벡터 → 어셈블리 스타트업 → 부트로더 흐름의 **후속**에 secure boot/TEE 초기화가 얹힌다. Jetson Linux 출처로 그 후속의 시점이 확정됨(부트로더 → UEFI 전이 직후 OP-TEE가 사이드라인으로 가동).
- **[[embedded-platform]]** — TEE는 [[platform]] 분류상 "공통 실행 환경"(SW 플랫폼)의 보안 측 분신. embedded-platform이 정의한 "CPU = Core + Peripheral"의 Core 측에 TrustZone이 모드 비트로 얹히는 구조.
- **[[nvidia]]** — Jetson 라인업(Thor·Orin)이 본 컨셉의 첫 산업 채택 사례 제공자.
- **[[risc-v]]** — 본 페이지의 HW 의존성 단락 참조. Arm 종속을 명시하고 RISC-V 분기를 후속 출처 슬롯으로 남겨 둠.
- **[[sdv-software-defined-vehicle]]** — 차량 ISO 21434 사이버보안·보안 OTA가 TEE 위에서 구현되는 도메인(향후 출처 슬롯).

## 출처

- [[2026-05-22-op-tee]] — Trusted Firmware 「OP-TEE」 프로젝트 페이지. 본 페이지 정의·API·HW 의존 사실의 1차 출처. 1문단짜리 블러브이므로 stub 수준.
- [[2026-05-22-jetson-linux-secure-boot]] — NVIDIA Jetson Linux Developer Guide r38.4 "Secure Boot" 페이지. TEE/OP-TEE의 시점(부트로더 → UEFI 직후 병행)·사용 패턴(UEFI Payload 암호화·UEFI 변수 보호의 TA 호출)을 본 페이지에 보강한 출처.
