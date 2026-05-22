---
title: "보안 부팅 — NVIDIA Jetson Linux 개발자 가이드"
date: 2026-05-22
tags: [security, secure-boot, chain-of-trust, fuse, pkc, sbk, uefi, op-tee, jetson, nvidia]
type: ingest
status: active
source: raw/보안 부팅 — NVIDIA Jetson Linux 개발자 가이드.md
related: ["[[secure-boot]]", "[[tee-trusted-execution-environment]]", "[[op-tee]]", "[[embedded-bringup]]", "[[nvidia]]"]
---

# 보안 부팅 — NVIDIA Jetson Linux 개발자 가이드

원문: NVIDIA Jetson Linux Developer Guide r38.4, "Secure Boot" 페이지. `https://docs.nvidia.com/jetson/archives/r38.4/DeveloperGuide/SD/Security/SecureBoot.html#prerequisites-secure-boot` . `raw/보안 부팅 — NVIDIA Jetson Linux 개발자 가이드.md`. 한국어 기계 번역본(원문은 영어이며 일부 문장이 영문 그대로 남아 있음). 게시일·저자 미상(NVIDIA 공식 문서).

## Summary

NVIDIA Jetson 플랫폼(Thor T264·Orin T234 시리즈)에서 **신뢰 체인(chain of trust)을 통해 승인되지 않은 부팅 코드 실행을 방지**하는 메커니즘 전체를 다룬 공식 문서. 신뢰 루트가 칩 내장 BootROM과 일회성 쓰기 퓨즈에서 출발해, BCT → 부트로더 → UEFI → 커널/initrd/dtb → 커널 모듈까지 단계별로 다음 단계의 무결성·진위를 검증한다.

본 출처의 무게는 그 단계 분할이 매우 명확하다는 데 있다: **(a) 부트로더까지의 신뢰 루트는 NVIDIA SoC 퓨즈 + PKC/SBK 키** 기반이고, **부트로더에서 UEFI로 넘어간 뒤부터는 UEFI 자체의 키 위계(PK → KEK → db, dbx)가 별도로 적용**된다. 그리고 **OP-TEE가 UEFI와 병행 실행**되어, UEFI 페이로드 암복호화·UEFI 변수 무결성 측정 같은 보안 부가 기능을 Trusted Application으로 제공한다 — 어제 들어온 [[op-tee]] stub이 실제 산업 채택 컨텍스트(NVIDIA Jetson)에서 어떻게 쓰이는지의 첫 출처.

본 ingest는 NVIDIA 절차 디테일(XML 형식·CLI 옵션·키 생성 명령) 대신 **아키텍처와 단계 간 권한 분리에 집중**해 정리. 위키의 보안 클러스터를 stub에서 실제 컨셉 페이지로 끌어올리는 역할을 한다.

## Key points

### 신뢰 체인의 두 구간 — 부트로더가 경계선

> NVIDIA SoC의 퓨즈를 사용하여 부팅 코드를 인증하는 신뢰 루트는 부트로더에서 끝납니다. 그 후, 현재의 부트로더(UEFI)는 UEFI의 보안 키 체계를 사용하여 페이로드를 인증합니다.

| 구간 | 인증 기반 | 키 위계 | 대상 |
| --- | --- | --- | --- |
| **HW 루트 → 부트로더** | NVIDIA SoC 퓨즈 + PKC 키 | PublicKeyHash 퓨즈 ↔ PKC 키 리스트(최대 16개, Thor 기준) | BCT, 부트로더, 웜 부팅 벡터 |
| **부트로더(UEFI) → 페이로드** | UEFI 자체 키 체계 | PK(Platform Key) → KEK(Key Exchange Key) → db(Signature Database) | L4tLauncher, kernel, kernel-dtb, initrd |

신뢰의 출발점이 칩에 내장된 BootROM 코드와 **쓰기 전용 퓨즈에 저장된 PKC 키**라는 점이 본질. SBK(Secure Boot Key)를 추가로 지원하는 플랫폼에서는 부트로더 이미지를 **암호화**까지 할 수 있고, 이 PKC + SBK 결합 모드를 **SBKPKC**라 부른다.

### 퓨즈는 일방향(one-way) 커밋

- 퓨즈 비트는 **1로 설정되면 0으로 되돌릴 수 없음**. 예: 1(0x01) → 3(0x03), 5(0x05)는 가능하지만 4(0x04)는 불가(비트 0 이미 1).
- `SecurityMode`(또는 `odm_production_mode`)가 0x1로 소손된 후엔 **모든 추가 퓨즈 쓰기가 차단**됨(일부 ODM 퓨즈 예외).
- 도구: `fskp_fuseburn.py` + XML 퓨즈 구성 파일(MagicId 고정 `0x45535546`).
- **종속성 순서 주의**: 도구가 종속성을 확인하지 않으므로, 의존 퓨즈를 의존 대상보다 먼저 지정하면 **장치가 작동 불능(brick)** 될 수 있음.

### PKC 키 — 알고리즘 선택지와 취소(revocation)

- 지원 알고리즘: **RSA-3K (RSA-3072)**, **ECDSA P-256**, **ECDSA P-521**, **XMSS**(Thor 한정, post-quantum 서명 스킴).
- Jetson Thor 시리즈 주요 차별점:
  - 최대 **16개의 PKC 키** 지원. `PublicKeyHash` 퓨즈는 16개 공개키 해시 전체의 해시.
  - **처음 15개는 취소 가능**, 어느 키든 부트 이미지 서명에 사용 가능.
  - 인증 방식이 더 이상 `BootSecurityInfo` 퓨즈에 명시되지 않고, 이미지 서명 시 키 유형에 따라 결정돼 PCP(Public Cryptography Parameter)에 저장.

### UEFI Secure Boot — 별도 키 위계

UEFI 보안 부팅은 디지털 서명(RSA)으로 로딩 코드의 진위·무결성을 검증.

```
PK (Platform Key, 최상위)
 └─ signs ──> KEK (Key Exchange Key)
              └─ signs ──> db (Signature Database)
                           └─ signs ──> UEFI payloads (kernel, initrd, dtb)
              ⊕ dbx (revocation list — db에는 있지만 dbx에는 없어야 통과)
```

활성화 경로 셋:

1. **플래싱 시점**: `--uefi-keys <keys_conf>` 옵션으로 한 번에. 활성화 후엔 **재플래시 없이 비활성화 불가**.
2. **플래싱 후 Capsule update**: dtbo 생성 → Capsule 페이로드 → 다운로드/설치 → 트리거 → 상태 확인. db/dbx 갱신도 Capsule update로.
3. **플래싱 후 Ubuntu 프롬프트에서 UEFI 유틸리티**: auth 파일 생성 → 페이로드 서명 → KEK/db 등록 → 페이로드 기록 → PK 등록. 이 경로로 활성화한 경우 UEFI 메뉴의 **Reset Secure Boot Keys** 또는 `noPK.auth` 등록으로 비활성화 가능.

### OP-TEE 협력 — UEFI 부가 보안 기능의 런타임

본 문서에서 [[op-tee|OP-TEE]]는 단순 언급이 아니라 **명시적 의존 부품**으로 등장:

- **UEFI Payload 암호화** (`--uefi-enc`): UEFI Secure Boot이 활성화된 전제 위에서만 활성. 사용자 정의 256비트 키를 **EKB(Encrypted Key Blob)** 에 저장 → 시스템이 OP-TEE로 부팅하면 user key PTA가 EKB에서 키 추출 → L4tLauncher(OS Loader)가 **Trusted Application(TA)** 을 호출해 페이로드를 복호화·인증. 실패 시 부팅 중단. 대상 페이로드: initrd, kernel(rootfs+kernel+recovery), kernel-dtb(rootfs+kernel-dtb+recovery-dtb).
- **UEFI 변수 보호**: 사용자 정의 128비트 인증 키를 EKB에 저장 → TA가 UEFI 변수에 대한 측정값을 계산 → UEFI가 측정 결과를 비교해 변조 감지 시 부팅 중단.

> "비록 UEFI Secure Boot이 로우레벨 부트로더 Secure Boot과 별도로 활성화될 수 있지만, **신뢰 루트가 BootROM에서 시작되도록 로우레벨 부트로더 Secure Boot을 활성화할 것을 강력히 권장.**"

### 플랫폼 벤더(PV) 키 — 신뢰 체인 내 권한 위임

T234(Orin NX, AGX Orin)에서 secure boot이 활성화된 경우, 솔루션 공급자(SoC 측 PKC 소유자)와 플랫폼 벤더(UEFI 측)를 **분리된 키 도메인**으로 운영 가능:

- 솔루션 공급자가 PV 인증 키를 받아 **MB2 부트 컴포넌트에 PV 공개키를 빌트인**.
- 이후 PV는 자체 키로 UEFI를 독립적으로 서명·업데이트 가능 — PKC 퓨즈를 소유하지 않은 채로.
- 지원 알고리즘: RSA-3072, ECDSA-P256, ECDSA-P521. PV 키의 알고리즘은 **로우레벨 부트 컴포넌트 서명용 PKC 키의 알고리즘과 일치해야 함**.

### 커널 모듈 서명 — 체인을 런타임까지 연장

- `CONFIG_MODULE_SIG`로 활성화, `CONFIG_MODULE_SIG_FORCE`로 모드 선택:
  - **off** (permissive): 서명 있으면 신뢰 검증, 없으면 로드 가능하나 커널 "tainted" 마킹.
  - **on** (restrictive): 신뢰 서명이 있어야만 로드, 그 외는 에러.
- 기본 동작: 검증은 활성화돼도 **빌드 시점 자동 서명은 비활성**. `CONFIG_MODULE_SIG_ALL`로 빌드 시 자동 서명 활성화.
- 기본 키 경로 `certs/signing_key.pem`. `CONFIG_MODULE_SIG_KEY`로 사용자 키 지정 가능.

### HSM 권장

키 생성 시(SBK, K1/K2/KDK1, EKB 인증 키) NVIDIA는 일관되게 **Hardware Security Module(HSM)** 을 사용해 "진정한 난수"를 얻을 것을 권장. 본 위키는 별도 HSM 페이지를 만들지 않고 본 컨셉 페이지 본문에 메모로 남김(후속 출처 슬롯).

## Quotes

> 보안 부팅은 신뢰 체인을 통해 승인되지 않은 부팅 코드의 실행을 방지합니다. 루트 오브 트러스트는 칩에 내장된 BootROM 코드로, 쓰기 전용 퓨즈 장치에 저장된 공개 키 암호화(PKC) 키를 사용하여 BCT, 부트로더, 웜 부팅 벡터와 같은 부팅 코드를 인증합니다.

> NVIDIA SoC의 퓨즈를 사용하여 부팅 코드를 인증하는 신뢰 루트는 부트로더에서 끝납니다. 그 후, 현재의 부트로더(UEFI)는 UEFI의 보안 키 체계를 사용하여 페이로드를 인증합니다.

> When the system boots into OP-TEE, the user key PTA extracts this key from EKB. When the system boots to UEFI, the L4tLauncher (OS Loader) calls the trusted application to decrypt and load the encrypted UEFI payloads.

> Although UEFI secure boot can be enabled separately from the low-level bootloader secure boot, we strongly recommend enabling bootloader secure boot to ensure the root-of-trust begins at the BootROM.

> 퓨즈 fskp_fuseburn.py 소각 도구는 종속성을 확인하지 않으므로, 종속 퓨즈를 해당 퓨즈가 의존하는 퓨즈보다 먼저 지정하면 대상 장치가 작동 불능 상태가 될 수 있습니다.

## Connections

- [[secure-boot]] — 본 ingest로 처음 만들어지는 메인 컨셉 페이지. 신뢰 체인의 두 구간(HW 루트 ↔ 부트로더 / UEFI ↔ 페이로드), PKC/SBK/PK-KEK-db 키 위계, 퓨즈 일방향성, 취소(revocation), OP-TEE 협력, PV 키, 커널 모듈 서명까지의 전체 그림을 흡수.
- [[tee-trusted-execution-environment]] — 어제 stub으로 남겨둔 **"후속 출처 슬롯 4개" 중 두 개를 본 ingest가 정면으로 채움**: (a) "TEE가 [[embedded-bringup]]의 어느 시점에서 초기화되는가" → 부트로더가 UEFI로 넘긴 뒤 UEFI와 **병행** 실행, 키 추출(EKB→PTA)·페이로드 복호(TA)·변수 무결성 측정(TA) 담당. (b) "TEE Client API의 실제 사용 패턴" → L4tLauncher(UEFI)가 OP-TEE의 TA를 호출하는 형태.
- [[op-tee]] — 본 ingest가 OP-TEE의 **첫 산업 채택 사례**(NVIDIA Jetson Linux 통합)를 위키에 들여놓음. 어제 reference 페이지에 "산업 채택 사례는 후속 출처 대기"로 남겨둔 슬롯이 채워짐.
- [[embedded-bringup]] — 본 ingest는 [[embedded-bringup]] 2단계(Reset 벡터 → 어셈블리 스타트업 → 부트로더 → 커널 → 유저 공간)의 **각 전이에 보안 검증 단이 얹히는 방식**을 처음으로 구체화. 본 ingest 이후로 브링업 페이지가 "부팅을 살리는 일"이라면, [[secure-boot]]는 "부팅을 신뢰할 수 있게 잠그는 일"의 한 축.
- [[nvidia]] — Jetson 라인업의 보안 스택. Thor T264(16 PKC, XMSS, KDK 키)와 Orin T234(PV 키 지원, K1/K2 키) 간 차이를 위키가 처음으로 기록.
