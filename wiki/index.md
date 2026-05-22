---
title: Index
date: 2026-05-09
tags: [meta, index]
type: reference
status: active
source: n/a
related: []
---

# Index

Master catalog of every note in the vault. Update on every note creation or rename. See `CLAUDE.md` for the entry format and section ordering.

## Concepts

- [[agentic-ai]] — 단일 응답이 아니라 '계획→도구 선택→호출→검증·재시도' 루프로 일을 완성하는 AI. 워크로드 형태가 바뀌면서 CPU가 오케스트레이터로 재부상, CPU:GPU 1:8→1:1~1:2.
- [[automotive-audio-bus]] — ADI가 설계한 차량용 오디오 전송 버스. "매직 버스는 없다" 설계 철학으로 이더넷과 공존. A²B 2.0(2026)은 4배 대역폭·119채널·62μs 확정적 지연·OASPI 터널링.
- [[embedded-bringup]] — 부팅이 안 되는 보드를 받아 기본 동작 수준까지 드라이버를 살리는 작업. 임베디드 제품 개발 6단계 중 2단계이자 야근 빈도 1위 구간.
- [[embedded-platform]] — 임베디드 제품을 만드는 3구성요소(HW + SW + Tool)의 묶음. CPU = Core + Peripheral, MPU vs MCU, SW 선택 기준(Firmware/RTOS/Non-RTOS), "임베디드 SW = 레지스터 설정 코드". 브링업 1단계의 의사결정 프레임.
- [[decision-support-agent]] — Q&A 챗봇을 넘어 KPI를 움직이는 개선안까지 생성하는 AI 에이전트 클래스. KPI–Driver–Lever + Semantic MCP + 결정론/컨텍스트 2-layer.
- [[hardware-in-the-loop-simulation]] — 가상/실차 데이터로 ECU를 검증하는 표준 방법론. SDV 시대엔 실차 로우 데이터 Direct Injection + Python API 기반 24시간 CI/CD 파이프라인으로 진화.
- [[intelligent-sensor]] — 신호처리·저장·통신·판단을 센서에 내장해 잡음 줄이고 의미 있는 정보만 전송하는 분산 구조 (ETRI 동향).
- [[mipi-d-phy]] — MIPI 물리 계층의 사실상 표준. 클럭/데이터 차동·DDR, LP/HS 모드 칩 내 전환, DSI/CSI-2의 D-PHY는 거의 동일(차이는 DSI Data Lane 0 양방향).
- [[npu-neural-processing-unit]] — 신경망 가속기. 본질은 '범용성과 효율의 동시 달성'. 4축 트레이드오프(범용성·효율·실성능·확장성) + 풀스택 최적화 + "이론 TOPS ≠ 실 성능, 유틸라이제이션이 결정".
- [[on-device-ai]] — 디바이스 위에서 직접 AI 추론을 수행하는 접근. 통신 지연·안정성을 해결하기 위한 모델 경량화·하드웨어 최적화·시스템 SW 포팅.
- [[risc-v]] — 오픈 표준 ISA. 모듈형 구조로 자동차 안전·보안·확장성 대응. 인피니언 AURIX 멀티 아키텍처(TriCore+Arm+RISC-V)로 차량용 MCU 도메인 진입.
- [[persistent-compounding-wiki]] — A wiki the LLM keeps current across sources, so cross-references and synthesis accumulate rather than being re-derived per query.
- [[platform]] — '플랫폼'이라는 단어의 메타 컨셉. 어원(plat+form) → 본질("쉽게/다양하게 이용") → 4도메인 분류(HW/SW/Service/Business) → 비즈니스 플랫폼 두 유형(비즈니스→플랫폼 vs 플랫폼→비즈니스) → 신개척지 명제. 위키 전체에서 같은 단어가 도메인마다 다른 의미로 쓰이는 현상을 한 곳에 모아둠.
- [[physical-ai]] — 인식·판단·행동을 잇는 전 주기 AI. WEF 4구성요소·5계층 스택, ETRI의 시뮬·온디바이스 두 축, e4ds의 인간-기계 상호작용 설계 명제로 다층 정의.
- [[physical-ai-sensors]] — 피지컬 AI의 감각(Perception) 슬롯. 시각·청각·촉각·위치/동작·환경 5범주 + 센서 퓨전 + 도메인별 조합.
- [[sdv-software-defined-vehicle]] — '바퀴 달린 스마트폰'. OTA로 출고 후에도 진화하며, 가치 결정 지점이 도로 위에서 코드 위로 이동. 진짜 병목은 검증.
- [[secure-boot]] — 부팅의 각 단계가 다음 단계 진위·무결성을 암호 키로 검증하는 신뢰 체인. HW 루트(BootROM+퓨즈)→부트로더(PKC/SBK)→UEFI(PK/KEK/db)→커널/initrd→커널 모듈. 부트로더에서 신뢰 루트 종료, OP-TEE가 UEFI와 병행해 키 보관·페이로드 복호·변수 무결성 측정 담당.
- [[shift-left-development]] — 차량용 반도체 개발 순서 재배치. 실리콘 출시 전 가상 프로토타입·디지털 트윈으로 SW 완성도 선행. "코어를 바꾸는 일이 아니라 개발 순서를 바꾸는 일."
- [[semantic-layer]] — 회사 업무 언어를 데이터에 매핑하는 결정론적 메타데이터 계층. 텍스트-투-SQL의 천장을 우회하는 2026년 컨센서스 해법. AI 에이전트가 새 소비자.
- [[sensor-architecture]] — '센서 개수' 시대를 끝내는 시스템 설계 언어. 좌표·시간·지연·품질·안전 5축을 동시에 다룬다. 휴머노이드의 통합 경쟁 기준.
- [[simulation-based-learning]] — 가상 환경에서 강화학습을 반복해 정책을 획득하는 접근. 현실 데이터의 비용·안전·극단 상황 한계를 극복.
- [[tee-trusted-execution-environment]] — 메인 OS와 분리된 HW 격리 실행 환경. Arm Cortex-A에선 TrustZone이 HW 백엔드. GlobalPlatform이 표준화(Internal Core API + Client API). 위키 보안 클러스터의 stub.
- [[world-foundation-model]] — 물리 법칙을 모델 차원에서 학습한 파운데이션 모델 (예: NVIDIA Cosmos). sim-to-real 갭의 모델 측 보완 축.

## References

- [[adi]] — 아나로그디바이스. A²B(Automotive Audio Bus)의 설계·표준화 주체. A²B 2.0(ADAA245x 시리즈) 양산 단계. 앤디 랜피어 자동차 오디오·네트워킹 전략 총괄.
- [[cube]] — 대표적인 오픈소스 시멘틱 레이어 도구. YAML 코드형(Cube + View). HEARTCOUNT 디시전 에이전트의 시멘틱 백엔드.
- [[etri]] — 한국전자통신연구원. 본 위키에 기록된 피지컬 AI 사례 두 건의 주체.
- [[heartcount]] — 하트카운트. 셀프 서비스 AI 데이터 분석 도구 회사. KPI–Driver–Lever + Semantic MCP 기반 디시전 에이전트(ODA)를 제품화.
- [[infineon]] — 인피니언. 두 도메인 사업: (1) NVIDIA Holoscan 센서 브리지 + 휴머노이드/피지컬 AI, (2) AURIX 차량용 MCU(TriCore+Arm+RISC-V 멀티 아키텍처) + DRIVECORE 시프트-레프트 도구함. 인물 토마스 뵘·최재홍.
- [[intel]] — 인텔. 데이터센터 CPU의 전통 강자. 제온 6 + AMX(Advanced Matrix Extensions)가 에이전트 AI 시대 'CPU 재부상' 흐름의 핵심 부품. NetApp AIPod Mini 협력.
- [[mobilint]] — 모빌린트. 한국 팹리스 NPU(2019 설립·1000억원). 가속기 ARIES + 스탠드얼론 SoC REGULUS 듀얼 제품, 400+ 오픈소스 모델·70+ PoC, AICC·관제·산불·사족 로봇 응용. 신동주 대표.
- [[national-instruments]] — NI(National Instruments). 자동차 ECU 검증 시장의 글로벌 표준. VeriStand·PXI·SLSC 플랫폼으로 SDV HIL 솔루션 제공.
- [[netapp]] — 넷앱. 데이터 관리·올플래시 스토리지 기업. Intel 협력 'AIPod Mini with Intel'을 통해 CPU 중심 로컬 추론 어플라이언스 카테고리의 첫 제품 사례.
- [[nvidia]] — Jetson Thor·Omniverse·Isaac(+Sim)·Cosmos·Holoscan Sensor Bridge·Halos를 통해 피지컬 AI 스택 전 영역의 백본. 인피니언/TI/ST 등 부품사들의 공통 통합 플랫폼. Jetson Linux Secure Boot로 OP-TEE의 첫 산업 채택 사례 제공.
- [[op-tee]] — 오픈소스 TEE 구현체. Arm Cortex-A + TrustZone 위에서 Linux companion으로 동작. GlobalPlatform 두 API(Internal Core + Client) 구현. Trusted Firmware 우산.
- [[stmicroelectronics]] — ST마이크로일렉트로닉스. 휴머노이드 데모 '카이(Kai)'와 멀티센서 비전 모듈로 휴머노이드의 엣지 추론·신경계 통합 설계의 단적인 사례.
- [[texas-instruments]] — TI. mmWave 레이더 + Sitara 산업 프로세서로 환경 인식 센서 융합의 카메라 보완재 공급.

## Projects

_(none yet)_

## Ingests

- [[2026-05-22-jetson-linux-secure-boot]] — NVIDIA Jetson Linux Developer Guide r38.4 "Secure Boot"(공식 문서, 한국어 기계 번역). HW 루트(BootROM+퓨즈)→부트로더→UEFI→커널→모듈 신뢰 체인 전체. Thor 16 PKC + XMSS + KDK, Orin PV 키, OP-TEE 통합(EKB→PTA→TA)으로 어제 stub들에 실체 보강.
- [[2026-05-22-op-tee]] — Trusted Firmware 「OP-TEE」 프로젝트 페이지(1문단 블러브). Arm Cortex-A + TrustZone 위 Linux companion TEE, GlobalPlatform 두 API 구현. 위키 보안 클러스터의 첫 출처.
- [[2026-05-21-platform-meaning-types]] — Karen, OKKY(2018-08-14, 원소스 김수보·세아향 2012). '플랫폼'의 4도메인 분류(HW/SW/Service/Business)와 비즈니스 플랫폼 두 유형 명제. 메타 컨셉 [[platform]] 페이지의 출처.
- [[2026-05-21-embedded-platform-cpu]] — devsophia 티스토리(2019-05-03). 임베디드 입문서 격 글. 플랫폼 = HW+SW+Tool, CPU = Core+Peripheral, MPU vs MCU 명확화, SW 선택 기준 표, "임베디드 SW = CPU Peripheral 레지스터 설정 코드" 두괄식 정의.
- [[2026-05-14-infineon-risc-v-shift-left-sdv]] — e4ds 배종인 기자, '모빌리티 그랑프리'. 인피니언 20일 기자간담회 — 차세대 차량용 MCU에 RISC-V 도입(AURIX 멀티 아키텍처), 시프트-레프트 + 가상 프로토타입 → 디지털 트윈, 개발팀 4가지 준비. "코어가 아니라 개발 순서를 바꾸는 일."
- [[2026-05-14-cpu-resurgence-agentic-ai-inference]] — e4ds 배종인 기자, 'IT 인사이트'. 같은 추론 전환 명제의 **데이터센터 측 답안** — 에이전트 AI 워크로드(루프)가 CPU를 오케스트레이터로 재호명. CPU:GPU 1:8→1:1~1:2, Intel 제온 6+AMX, NetApp AIPod Mini, TrendForce 인용.
- [[2026-05-14-mobilint-inference-edge-shift]] — e4ds 배종인 기자. 신동주 모빌린트 대표 'AI 반도체 기술과 시장 동향' 발표. 학습 ≈ 추론 시장 규모, 가치 생성이 데이터센터→산업 현장 추론으로 이동. NPU 본질은 '범용성+효율 동시 달성', "이론 TOPS ≠ 실 성능".
- [[2026-05-11-adi-a2b-2-ethernet-tunneling-sdv]] — e4ds 배종인 기자. ADI가 미국시간 28일 공개한 A²B 2.0 — 4배 대역폭·119채널·62μs 확정적 지연 + OASPI 이더넷 터널링. "매직 버스는 없다"는 SDV 시대 버스 역할 분리 명제.
- [[2026-05-10-heartcount-decision-agent-semantic-mcp]] — HEARTCOUNT 웨비나(2026-05-08, 양승준 대표·부답인 PM). Q&A 챗봇을 넘어 KPI를 움직이는 의사결정 AI 에이전트(ODA) 설계 전략 + 보험 '과지급률' 데모.
- [[2026-05-10-physical-ai-sensors-2-environment-edge]] — e4ds 배종인 기자. 시리즈 ②편. 환경 인식 센서 융합(TI mmWave+엔비디아) + 엣지 추론(ST 카이) + 지능형 센서(ETRI 동향). 새 공식: '센서(퓨전)→엣지 추론→즉시 제어'.
- [[2026-05-10-physical-ai-sensors-1-architecture]] — e4ds 배종인 기자. 새 시리즈 '피지컬 AI와 센서' ①편. 휴머노이드를 통합 성적표로 보고 '센서 개수 → 센서 아키텍처' 전환을 선언. 인피니언+엔비디아 사례.
- [[2026-05-09-sdv-hil-verification-pipeline]] — e4ds 명세환 기자. 한국 NI/테크웨이즈의 '실전형 HIL' — Direct Injection·Python API 24시간 CI/CD·SLSC Fault Injection·ISO 26262/21434 자동화.
- [[2026-05-09-mipi-d-phy-basics]] — Macnica Lattice Terakoya. MIPI D-PHY의 구성·DSI/CSI-2 차이(Data Lane 0 양방향)·LP/HS 모드·LVDS 비교.
- [[2026-05-09-embedded-bringup-process]] — Austin Kim 블로그. 임베디드 제품 개발 6단계와 보드 브링업의 정의·ARM 기반 기술 흐름·첫 부팅 성공률 < 10%.
- [[2026-05-09-physical-ai-industry-future-1-human-machine-interaction]] — e4ds 연재 ①편. 피지컬 AI 정의·4구성요소·5계층 스택과 인간-기계 상호작용 설계 명제.
- [[2026-05-09-physical-ai-industry-future-3-sensors]] — e4ds 연재 ③편. 센서를 피지컬 AI의 감각 기관으로 분류·해부.
- [[2026-05-09-physical-ai-simulation-on-device]] — ETRI 정영준 본부장이 'Physical AI Frontier 2026'에서 발표한 피지컬 AI의 두 축(시뮬레이션·온디바이스) 논의.
- [[2026-05-09-llm-wiki-core-idea]] — The core idea section of `llm-wiki.md`: an LLM-maintained wiki as a persistent, compounding artifact that sits between the user and raw sources.

## Logs

- [[log]] — Chronological activity record (`wiki/logs/log.md`).
