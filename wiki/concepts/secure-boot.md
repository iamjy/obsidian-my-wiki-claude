---
title: 보안 부팅 (Secure Boot)
date: 2026-05-22
tags: [security, secure-boot, chain-of-trust, fuse, pkc, sbk, uefi, op-tee, revocation, post-quantum]
type: concept
status: active
source: n/a
related: ["[[tee-trusted-execution-environment]]", "[[op-tee]]", "[[embedded-bringup]]", "[[embedded-platform]]", "[[nvidia]]", "[[sdv-software-defined-vehicle]]", "[[risc-v]]", "[[2026-05-22-jetson-linux-secure-boot]]"]
---

# 보안 부팅 (Secure Boot)

**보안 부팅**: 부팅 과정의 각 단계가 다음 단계의 진위·무결성을 암호 키로 검증해, **승인되지 않은 코드의 실행을 막는 신뢰 체인(chain of trust)**. 신뢰의 출발점(root-of-trust)은 칩에 내장된 BootROM 코드와 **일회성 쓰기(write-once) 퓨즈에 박힌 공개키 해시**다 ([[2026-05-22-jetson-linux-secure-boot]]).

본 페이지는 [[embedded-bringup]] 2단계 부팅 흐름이 **보안 측면에서 어떻게 확장되는지**를 정리하는 자리. 동시에 [[tee-trusted-execution-environment]] 위에서 OP-TEE 같은 TEE가 어느 시점에 끼어드는지를 함께 명시한다.

## 신뢰 체인의 단계

부팅 체인은 통상 다음 단계로 굳어진다(NVIDIA Jetson 사례 기준, 다른 SoC도 큰 그림은 동일).

```
1. HW 루트                : 칩 내 BootROM + 일회성 쓰기 퓨즈 (공개키 해시 박힘)
2. 부트로더(BCT, MB, ...) : 퓨즈의 PKC로 인증, 선택적으로 SBK로 암호화
3. UEFI                  : (이때부터 키 위계가 바뀜) PK → KEK → db
4. UEFI 페이로드          : kernel, initrd, kernel-dtb를 db 키로 서명·검증
5. 커널 모듈              : CONFIG_MODULE_SIG로 신뢰 서명 검증
```

각 단계는 직전 단계가 검증한 채로 넘겨받은 코드만 실행한다. 어느 단계의 검증이 깨지면 그 아래 전부 무효 — "n+1단의 진위는 n단의 진위에 의존"하는 의존 그래프.

## 두 구간 — 신뢰 루트는 부트로더에서 끝난다

본 컨셉의 핵심 명제 하나는 **신뢰 루트가 부트로더에서 끝난다**는 점이다 ([[2026-05-22-jetson-linux-secure-boot]]). 부트로더가 UEFI로 제어를 넘긴 뒤부터는 **UEFI 자체의 별도 키 체계**가 적용된다.

| 구간 | 인증 기반 | 키 위계 | 적용 대상 |
| --- | --- | --- | --- |
| **HW 루트 → 부트로더** | SoC 퓨즈 + PKC 키 (선택: SBK 암호화) | PublicKeyHash 퓨즈 ↔ PKC 키 리스트 | BCT, 부트로더, 웜 부팅 벡터 |
| **UEFI → 페이로드** | UEFI 자체 키 체계 | PK → KEK → db (+ dbx 취소 리스트) | OS Loader, kernel, kernel-dtb, initrd |

권장 운영: **둘을 함께 활성화**해 신뢰 루트가 BootROM에서 시작되도록 해야 의미가 있다. UEFI 측만 활성화하면 그 아래의 부트로더 단이 보장되지 않는다.

## 퓨즈는 일방향(one-way) 커밋

- **퓨즈 비트는 1 → 0 불가**. 0x01에서 0x03·0x05로의 변경은 가능하지만 0x04로는 불가(비트 0이 이미 1).
- 마스터 스위치인 `SecurityMode`(또는 `odm_production_mode`)가 0x1로 소손되면 **이후 모든 퓨즈 쓰기 차단**(일부 ODM 퓨즈 예외).
- 도구는 종속성을 확인하지 않음 — **의존 퓨즈를 의존 대상보다 먼저 지정하면 장치를 브릭(brick)** 시킨다. 부품 산정 단계의 데이터시트 리뷰가 부실하면 [[embedded-bringup]]에서 비트 플립으로 피를 보듯, 보안 활성화 단계에선 퓨즈 순서가 같은 무게의 사고 원인.

이 일방향성은 사고가 아니라 **설계 본질**: "이 칩은 이 공개키만 신뢰한다"는 사실을 칩 내부에 영구히 박아둬야 BootROM이 외부 변조 없이 검증할 수 있다.

## PKC 키 — 알고리즘과 취소(revocation)

지원되는 서명 알고리즘:

- **RSA-3K (RSA-3072)** — 전통적 RSA.
- **ECDSA P-256**, **ECDSA P-521** — 타원곡선.
- **XMSS** — 해시 기반 stateful 서명, **post-quantum** 안전성을 목표로 한 옵션(Jetson Thor에서 지원).

**취소(revocation)** 가 가능하다는 점이 본 컨셉의 또 다른 핵심:

- Jetson Thor: 최대 **16개 PKC 키** 등록 가능. `PublicKeyHash` 퓨즈는 16개 공개키 해시의 통합 해시. **앞 15개는 취소 가능**, 어느 키든 부트 이미지 서명에 사용 가능.
- UEFI 측: **dbx**가 db에서 빼고 싶은 키들의 리스트. db에는 있으나 dbx에 동시에 들어간 키로 서명된 페이로드는 거부됨.

취소가 가능해야 "노출된 키를 폐기하고 다음 부팅부터 다른 키만 신뢰"하는 운영이 성립한다.

## UEFI 측 키 위계 — PK / KEK / db

UEFI 보안 부팅은 디지털 서명(RSA)으로 로딩 코드의 진위·무결성을 검증.

```
PK (Platform Key, 최상위)
 └─ signs ──> KEK (Key Exchange Key)
              └─ signs ──> db (Signature Database)
                           └─ signs ──> UEFI payloads
              ⊕ dbx (revocation list)
```

- **PK**: 최상위. 보통 RSA-2048. 플랫폼 소유자(OEM/시스템 제공자)가 관리.
- **KEK**: db를 서명. PK가 KEK를 등록·취소.
- **db**: 실제 UEFI 페이로드(OS Loader·kernel·initrd·dtb)에 서명하는 키 모음.
- **dbx**: 폐기된 인증서/해시 리스트.

활성화 경로는 (a) 플래싱 시점, (b) 플래싱 후 Capsule update, (c) Ubuntu 프롬프트에서 UEFI 유틸리티 — 세 가지. **(a)로 활성화하면 재플래시 없이는 비활성화 불가**라는 단방향성 주의.

## OP-TEE 협력 — UEFI 부가 보안 기능의 런타임

[[op-tee]]를 비롯한 [[tee-trusted-execution-environment|TEE]]는 본 컨셉에서 **부팅 검증의 정적 단계가 끝난 뒤에도 런타임에서 보안 자산을 보호**하는 역할로 끼어든다. NVIDIA Jetson 통합 ([[2026-05-22-jetson-linux-secure-boot]]) 기준의 두 가지 협력 패턴:

| 기능 | 패턴 |
| --- | --- |
| **UEFI Payload 암호화** | 사용자 정의 256비트 키를 EKB(Encrypted Key Blob)에 저장 → 시스템이 OP-TEE로 부팅하면 user key PTA가 EKB에서 키 추출 → UEFI(L4tLauncher)가 **TA를 호출**해 페이로드 복호화·인증. UEFI Secure Boot이 활성화돼야만 동시에 활성화 가능. |
| **UEFI 변수 보호** | 사용자 정의 128비트 인증 키를 EKB에 저장 → TA가 UEFI 변수에 대한 측정값을 계산 → UEFI가 측정 결과로 변조 감지 시 부팅 중단. |

요지: **정적 검증(서명)** 은 부트 시점에 끝나지만, **민감 키의 보관·런타임 사용**은 부트 후에도 TEE 측에 격리돼 유지된다. 이로써 "신뢰 루트 → 부트로더 → UEFI" 라인과 "OP-TEE 사이드라인"이 부팅 후 런타임에서 한 쌍으로 동작한다.

## 플랫폼 벤더(PV) 키 — 권한 위임

대형 SoC 제공자(솔루션 공급자)와 플랫폼 벤더가 분리된 조직일 때, **PV가 자체 키로 UEFI를 독립 서명**할 수 있게 해주는 메커니즘. 흐름:

1. PV가 자체 PV 키 쌍 생성(RSA-3072 / ECDSA P-256 / ECDSA P-521 중 하나).
2. PV가 공개키 인증서를 솔루션 공급자에게 전달.
3. 솔루션 공급자가 **MB2 부트 컴포넌트에 PV 공개키를 빌트인**해 빌드.
4. 이후 PV는 자체 키로 UEFI를 서명·OTA 업데이트 — PKC 퓨즈를 소유하지 않은 채로.

알고리즘 제약: **PV 키 알고리즘은 로우레벨 PKC 알고리즘과 일치해야 함**. T234(Orin) 계열에서 secure boot 활성화 전제로 지원.

이 패턴은 "체인의 한 노드의 신뢰를 위임된 키로 분할"이라는 점에서, 위키의 [[platform]] 분류상 "비즈니스 플랫폼"에서 PV와 솔루션 공급자가 같은 HW 위에서 분업하는 구조와 닿는다.

## 커널 모듈 서명 — 체인을 런타임까지 연장

UEFI가 커널을 검증하는 데서 끝나는 게 아니라, **런타임에 로드되는 커널 모듈까지** 서명 검증의 대상이 된다.

- `CONFIG_MODULE_SIG` — 활성화.
- `CONFIG_MODULE_SIG_FORCE` — 모드:
  - **off** (permissive): 서명 있으면 신뢰 검증, 없으면 로드 가능하나 커널이 "tainted" 마킹.
  - **on** (restrictive): 신뢰 서명이 있어야만 로드, 그 외는 에러.
- `CONFIG_MODULE_SIG_ALL` — 빌드 시 자동 서명.
- `CONFIG_MODULE_SIG_KEY` — 사용자 키(PEM) 지정. 기본값은 `certs/signing_key.pem`, 변경 없으면 빌드 시 자동 생성.

체인의 마지막 노드. 이 단이 빠지면 부팅이 끝난 뒤 임의 모듈이 커널 공간으로 들어올 수 있어 그 위의 모든 검증이 무력화된다.

## 신뢰 루트의 운영 — HSM 권장

본 위키가 보유한 출처 ([[2026-05-22-jetson-linux-secure-boot]])는 SBK, K1/K2/KDK1, EKB 인증 키 등 모든 비밀 키 생성에 대해 일관되게 **Hardware Security Module(HSM)** 사용을 권장한다 — "진정한 난수"가 필요하기 때문. HSM은 본 위키에서 아직 별도 페이지로 다루지 않는 후속 출처 슬롯.

## 본 위키 내 위치

본 페이지는 [[tee-trusted-execution-environment]] 옆에 나란히 서는 보안 클러스터의 **두 번째 컨셉**. 두 페이지의 관계:

- **[[tee-trusted-execution-environment]]** — *어디에서 보안 작업이 일어나는가*(HW로 격리된 보안 측 실행 환경).
- **[[secure-boot]]** — *어떻게 신뢰가 단계 사이로 전달되는가*(부팅 체인의 검증 흐름).

둘은 OP-TEE의 사례에서 한 쌍으로 만난다 — TEE가 secure boot의 일부 단(EKB 키 추출·UEFI 페이로드 복호·변수 측정)을 맡는 형태.

## 다른 영역과의 연결

- **[[tee-trusted-execution-environment]]** — 본 페이지의 "OP-TEE 협력" 단락이 어제 stub의 후속 출처 슬롯 2개를 채움. TEE 측 컨셉 페이지는 *격리된 실행 환경의 정의*에, 본 페이지는 *부팅 체인의 검증 흐름*에 집중. 둘이 만나는 지점이 EKB·PTA·TA.
- **[[op-tee]]** — NVIDIA Jetson Linux가 본 컨셉을 구현할 때 사용하는 TEE. 본 페이지가 OP-TEE의 **첫 산업 채택 사례**를 위키에 들여놓는 길.
- **[[embedded-bringup]]** — 본 페이지는 브링업 2단계(Reset 벡터 → 어셈블리 스타트업 → 부트로더 → 커널 → 유저 공간)의 **각 전이마다 검증 단이 얹히는 형태**. 브링업이 "부팅을 살리는 일"이라면 본 페이지는 "부팅을 신뢰할 수 있게 잠그는 일". 1단계 부품 산정에서 PKC/SBK/취소 정책을 미리 정해 두지 않으면 본 페이지의 운영이 사후에 까다로워진다.
- **[[embedded-platform]]** — "임베디드 SW = CPU Peripheral 내 레지스터 설정 코드" 정의의 보안 측 확장: 부팅 초기 단계 코드가 설정하는 레지스터 중 일부가 **퓨즈 인터페이스**이고, 이 레지스터에 쓰는 값은 일방향이며 장치 운명을 결정한다.
- **[[risc-v]]** — 본 페이지의 사례는 모두 Arm 코어 + NVIDIA SoC. RISC-V 도메인의 동등 답안(PMP·Keystone·취소 메커니즘)은 후속 출처 슬롯으로 남김.
- **[[sdv-software-defined-vehicle]]** — 차량 ISO 21434 사이버보안 요구의 충족 패턴은 본 페이지의 신뢰 체인 + OTA 업데이트 안전성을 자동차 컨텍스트로 옮긴 형태. UEFI Capsule update 흐름은 SDV의 OTA에 동형으로 적용 가능 — 후속 출처 슬롯.
- **[[nvidia]]** — Jetson Thor(T264·16 PKC·XMSS·KDK 키)와 Orin(T234·PV 키·K1/K2)의 보안 기능 차이가 본 페이지에서 처음으로 정리됨.

## 출처

- [[2026-05-22-jetson-linux-secure-boot]] — NVIDIA Jetson Linux Developer Guide r38.4 "Secure Boot" 페이지(한국어 기계 번역). 본 페이지 거의 전부의 1차 출처. NVIDIA 공식이지만 페이지 차원의 1개 출처이므로 본 컨셉의 일반화는 잠정 — 다른 SoC(Qualcomm·NXP·인피니언 AURIX) 측 secure boot 자료가 들어오면 본 페이지를 재교차 검증.
