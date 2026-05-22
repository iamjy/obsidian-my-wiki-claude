---
title: Log
date: 2026-05-09
tags: [meta, log]
type: log
status: active
source: n/a
related: []
---

# Log

Append-only chronological record of vault activity. Newest entries at the bottom. Entry format: `## [YYYY-MM-DD] <op> | <title>`. See `CLAUDE.md` for the operation vocabulary.

## [2026-05-09] bootstrap | Vault bootstrapped from llm-wiki.md

- Derived schema from `llm-wiki.md` and wrote `CLAUDE.md`.
- Scaffolded folder layout: `logs/`, `ingests/`, `concepts/`, `references/`, `projects/`.
- Created `index.md` with five sections (Concepts, References, Projects, Ingests, Logs).
- Created this log at `logs/log.md`.

## [2026-05-09] ingest | llm-wiki.md — The core idea

- Source: `llm-wiki.md`, "The core idea" section (paragraphs 9–15).
- Created `ingests/2026-05-09-llm-wiki-core-idea.md` (Summary, Key points, Quotes, Connections).
- Extracted concept page `concepts/persistent-compounding-wiki.md` with definition, RAG contrast table, maintenance economics, Memex lineage.
- Updated `index.md` to list both new pages.
- No contradictions to existing wiki content (vault was empty before this ingest).

## [2026-05-09] edit | Schema updates — raw/ folder + Korean slug rule

- Recorded `raw/` as the canonical immutable source folder (Obsidian Web Clipper output, PDFs).
- Added Korean (non-ASCII) slug convention: English meaning-translation in kebab-case, with the original-language title preserved in the `title` frontmatter field.
- Updated CLAUDE.md folder structure block accordingly.

## [2026-05-09] ingest | 피지컬 AI의 성패 가른 핵심, '시뮬레이션과 온디바이스'

- Source: `raw/피지컬 AI의 성패 가른 핵심, '시뮬레이션과 온디바이스'.md` (e4ds.com 기사, ETRI 정영준 본부장 'Physical AI Frontier 2026' 발표 요약).
- Created `ingests/2026-05-09-physical-ai-simulation-on-device.md` (Summary, Key points, Quotes, Connections).
- Created concept pages: `concepts/physical-ai.md`, `concepts/simulation-based-learning.md`, `concepts/on-device-ai.md`.
- Created reference page: `references/etri.md`.
- Updated `index.md` with all five new pages.
- No contradictions with existing wiki content (`persistent-compounding-wiki`와 주제 중첩 없음).

## [2026-05-09] ingest | 연재기획 ① — 피지컬 AI 성공은 인간-기계 상호작용 설계에 달렸다

- Source: `raw/연재기획 - 피지컬 AI, 산업의 미래를 다시 그리다①, '피지컬 AI 성공' 인간과 지능형 기계의 상호작용 설계에 달렸다.md` (e4ds.com 연재 ①편).
- Created `ingests/2026-05-09-physical-ai-industry-future-1-human-machine-interaction.md`.
- Created `concepts/world-foundation-model.md` (NVIDIA Cosmos 기반 신규 개념).
- Created `references/nvidia.md` (Jetson Thor·Omniverse·Isaac Sim·Cosmos·Jensen Huang 통합).
- Updated `concepts/physical-ai.md`: WEF/SPRi 정의·4구성요소·3단계 진화·5계층 스택·LLM/VLM·인간-기계 상호작용 명제 추가. 기존 ETRI 두 축 섹션은 제목만 명확화하고 보존.
- Updated `concepts/simulation-based-learning.md`: NVIDIA Omniverse / Isaac Sim / Cosmos 플랫폼 사례 섹션 추가, 한계 섹션에서 [[world-foundation-model]] 보완 축 명시.
- Updated `concepts/on-device-ai.md`: NVIDIA Jetson Thor / 퀄컴 QCS 엣지 HW 사례 섹션 추가.
- 기존 ETRI 발표(시뮬·온디바이스)와 본 글의 4구성요소·5계층 프레임은 **층위가 다른 보완 관계**임을 `concepts/physical-ai.md` 본문에 명시. 상충 없음.

## [2026-05-09] ingest | 연재기획 ③ — 피지컬 AI 감각 기관 '센서' 경쟁력 좌우

- Source: `raw/연재기획 - 피지컬 AI, 산업의 미래를 다시 그리다③, 피지컬 AI 감각 기관 '센서' 피지컬 AI 경쟁력 좌우.md` (e4ds.com 연재 ③편).
- Created `ingests/2026-05-09-physical-ai-industry-future-3-sensors.md`.
- Created `concepts/physical-ai-sensors.md` — 센서 5범주 + 센서 퓨전 + 도메인별 조합 통합 (사용자 결정에 따라 sensor-fusion 별도 페이지 대신 한 페이지로 통합).
- `concepts/physical-ai.md`의 4구성요소 표 '감각(Perception)' 슬롯에서 본 페이지로 연결.
- `index.md`에 ①편/③편 ingest 2건, `physical-ai-sensors`/`world-foundation-model` 컨셉 2건, `nvidia` reference 1건 일괄 반영.

## [2026-05-09] ingest | [취준생] 임베디드 프로젝트 개발 과정 - 브링업이란

- Source: `raw/취준생 임베디드 프로젝트 개발 과정 - 브링업이란.md` (Austin Kim, 네이버 블로그, 2020-05-05).
- Created `ingests/2026-05-09-embedded-bringup-process.md` (Summary, Key points, Quotes, Connections).
- Created `concepts/embedded-bringup.md` — 브링업 정의, 제품 개발 6단계 내 위치, 1단계 부품 산정의 점검 항목과 비트 플립 사례, 2단계 ARM 기반 기술 흐름(부트로더+커널+시스템 빌드 → SoC 툴/TRACE32 다운로드 → Reset 벡터 → 어셈블리 스타트업 → 부트로더 → 커널 → 유저 공간), UART/TRACE32 디버깅, 첫 부팅 성공률 < 10%.
- Updated `concepts/on-device-ai.md`: '구현 요소' 항목의 '시스템 소프트웨어 포팅' 줄에 [[embedded-bringup]] 전제 관계 한 줄 추가, frontmatter `related`에 `embedded-bringup` / 신규 ingest 추가. 온디바이스 AI 스택의 최하층 인프라가 브링업임을 명시.
- Updated `index.md`: Concepts에 `embedded-bringup`, Ingests 최상단에 `2026-05-09-embedded-bringup-process` 추가.
- 기존 wiki와의 상충 없음. 도메인(임베디드 시스템)이 새로 등장했으나 기존 피지컬 AI/온디바이스 AI 클러스터의 하부 인프라 층으로 자연스럽게 접속.

## [2026-05-09] ingest | MIPI D-PHY 기초 (Macnica Lattice Terakoya, Basics Part 1)

- Source: `raw/Comprehensive Explanation MIPI is not difficult! Newbies learn the MIPI standard from scratch ~ Basics Part 1 What is D-PHY ~ - Semiconductor Business.md` (Macnica 일본 Lattice FPGA 디스트리뷰터 블로그, 신입 FAE Hiromin의 학습 노트). 사용자 요청에 따라 본문은 한글로 작성.
- Created `ingests/2026-05-09-mipi-d-phy-basics.md` (Summary, Key points, Quotes, Connections). 원문 영어 제목은 frontmatter `title`에 보존.
- Created `concepts/mipi-d-phy.md` — MIPI 규격 지도(물리 D-PHY/M-PHY/C-PHY/A-PHY × 프로토콜 DSI/CSI-2), D-PHY 레인 구성, DSI vs CSI-2 단일 차이(Data Lane 0 양방향), LP/HS 모드 사양표, LVDS 비교표, 임베디드 브링업·피지컬 AI 센서·온디바이스 AI와의 연결.
- Updated `concepts/embedded-bringup.md`: '다른 영역과의 연결'에 [[mipi-d-phy]] 한 줄 추가(고속 인터페이스 브링업·30 cm 거리 제약의 레이아웃 영향), frontmatter `related` 갱신.
- Updated `concepts/physical-ai-sensors.md`: '센서 → SoC 인터페이스' 신설 섹션에서 카메라가 SoC로 연결되는 사실상 표준이 MIPI CSI-2임을 명시, frontmatter `related` 갱신.
- Updated `index.md`: Concepts에 `mipi-d-phy`, Ingests 최상단에 `2026-05-09-mipi-d-phy-basics` 추가.
- 기존 wiki와의 상충 없음. 신규 컨셉이 [[embedded-bringup]](하부)와 [[physical-ai-sensors]](상부)를 잇는 가교 역할로 자리잡음 — 센서 데이터가 SoC로 들어오는 통로.

## [2026-05-09] ingest | SDV 테크 리포트 — 24시간 멈추지 않는 검증 파이프라인

- Source: `raw/SDV 테크 리포트 -  SW 업데이트 전쟁터가 된 도로... '24시간 멈추지 않는 검증 파이프라인'이 승패 가른다.md` (e4ds.com 명세환 기자, 한국 NI/테크웨이즈 웨비나 소개 기사).
- Created `ingests/2026-05-09-sdv-hil-verification-pipeline.md` (Summary, Key points, Quotes, Connections).
- Created `concepts/sdv-software-defined-vehicle.md` — '바퀴 달린 스마트폰' 정의, OTA 필수화, 가치 결정점이 도로 위→코드 위로 이동, 진짜 병목은 검증, ISO 26262/21434 부수 요건.
- Created `concepts/hardware-in-the-loop-simulation.md` — 기존 HIL의 가상-현실 갭, '실전형 HIL'(Direct Injection)의 카메라 데이터 패스 가로채기, VeriStand+Python API의 24시간 CI/CD 파이프라인, PXI 오프하이웨이 적용, SLSC Fault Injection·MACsec·Fuzzing, 임베디드 6단계의 3·4단계를 자동차 도메인에서 자동화한 형태로 위치 지음.
- Created `references/national-instruments.md` — VeriStand·PXI·SLSC 플랫폼 정리, 한국 NI/테크웨이즈 분업 구조, 김남규 과장·허관회 책임 등장.
- Updated `concepts/embedded-bringup.md`: 연결 섹션에 [[hardware-in-the-loop-simulation]] 추가 (6단계 후반의 산업 규모 자동화 형태). frontmatter `related` 갱신.
- Updated `concepts/on-device-ai.md`: frontmatter `related`에 SDV·HIL·신규 ingest 추가.
- Updated `concepts/physical-ai.md`: 응용 도메인 모빌리티 항목에 SDV·HIL 한 줄 추가, frontmatter `related` 갱신.
- Updated `index.md`: Concepts에 `hardware-in-the-loop-simulation`/`sdv-software-defined-vehicle`, References에 `national-instruments`, Ingests 최상단에 SDV 리포트 추가.
- 기존 wiki와의 상충 없음. 자동차/SDV는 새 도메인이지만, [[embedded-bringup]] 6단계의 후반 자동화·[[on-device-ai]]의 자율주행 응용·[[physical-ai]]의 모빌리티 도메인·[[mipi-d-phy]]의 카메라 인터페이스(Direct Injection 사례) 네 군데로 자연스럽게 접속됨. 테크웨이즈는 이번 출처에서 정보가 얕아 단독 reference 페이지는 만들지 않고 NI 페이지에서 분업 구조로만 언급.

## [2026-05-10] ingest | 연재기획 - 피지컬 AI와 센서 ①: 센서, 지능과 제어·안전을 연결하는 출발점

- Source: `raw/연재기획-피지컬 AI와 센서① - 센서, 지능과 제어·안전을 연결하는 출발점.md` (e4ds.com 배종인 기자, 2026, 새 시리즈 '피지컬 AI와 센서' ①편). 작년 10월 시작한 '피지컬 AI, 산업의 미래를 다시 그리다' 시리즈의 후속 라인.
- Created `ingests/2026-05-10-physical-ai-sensors-1-architecture.md` (Summary, Key points, Quotes, Connections).
- Created `concepts/sensor-architecture.md` — 핵심 명제 '센서 개수 → 센서 아키텍처' 전환, 새 경쟁 기준 한 줄, 5축(좌표·시간·지연·품질·안전), 신규 키워드 '브리지'와 '검증 체계', 인피니언+엔비디아 사례.
- Created `references/infineon.md` — Holoscan 센서 브리지 통합 MCU 공급사로 등장. 엔비디아 분업 구조와 디지털 트윈 검증 흐름.
- Updated `references/nvidia.md`: 제품 표에 **Holoscan Sensor Bridge**·**Halos** 두 개 추가, '휴머노이드 협력 — 인피니언과의 분업' 섹션 신설, frontmatter `related` 갱신.
- Updated `concepts/physical-ai-sensors.md`: '분류를 넘어 — 센서 아키텍처' 신설 섹션에서 본 페이지(분류)와 [[sensor-architecture]](설계)의 보완 관계 명시. frontmatter·출처 갱신.
- Updated `concepts/physical-ai.md`: frontmatter `related`에 sensor-architecture·infineon·신규 ingest 추가.
- Updated `concepts/hardware-in-the-loop-simulation.md`: '휴머노이드 도메인으로의 이식' 섹션 신설, 자동차 HIL과 휴머노이드 디지털 트윈 검증이 같은 사고의 도메인 변형임을 명시. frontmatter·출처 갱신.
- Updated `index.md`: Concepts에 `sensor-architecture`, References에 `infineon`, Ingests 최상단에 본 ingest 추가. nvidia 한 줄 요약을 Holoscan/Halos 포함하도록 갱신.
- 기존 wiki와의 상충 없음. 본 ingest는 기존 [[physical-ai-sensors]](분류 층위) 위에 [[sensor-architecture]](설계 층위)를 한 단 더 얹는 구조로 정리. [[hardware-in-the-loop-simulation]]의 휴머노이드 도메인 이식 사례까지 같이 묶임 — 자동차/HIL과 휴머노이드/디지털 트윈 검증이 같은 사고로 수렴한다는 새 cross-domain 명제가 위키에 처음 명시됨.

## [2026-05-10] ingest | 연재기획 - 피지컬 AI와 센서 ②: 환경 인식·엣지 센서가 지능을 결정

- Source: `raw/연재기획-피지컬 AI와 센서② - 환경 인식·엣지 센서가 지능을 결정.md` (e4ds.com 배종인 기자, 2026, 시리즈 ②편).
- Created `ingests/2026-05-10-physical-ai-sensors-2-environment-edge.md` (Summary, Key points 3섹션, Quotes, Connections).
- Created `concepts/intelligent-sensor.md` — ETRI 동향 보고서가 정의한 '지능형 센서'(신호처리·저장·통신·판단을 센서에 결합한 분산 구조)를 컨셉화. 5축 중 '지연·품질' 축의 물리 계층 솔루션으로 위치.
- Created `references/texas-instruments.md` — mmWave 레이더(투명 물체 검출·악조건 강건성) + Sitara 산업 프로세서, NVIDIA Jetson Thor + Holoscan Sensor Bridge 협력.
- Created `references/stmicroelectronics.md` — 휴머노이드 데모 '카이(Kai)'(500개 ST 부품·전 연산 엣지 처리·17개 관절 랜드마크→듀얼 암 즉시 제어), 휴머노이드 신경계 다축 요건(성능·전력·인터페이스·기능안전·보안), ST+Leopard Imaging 멀티센서 모듈.
- Updated `references/nvidia.md`: 제품 표에 **Isaac (로봇 개발 플랫폼)** 추가, '휴머노이드 협력' 섹션을 '인피니언 단일'에서 '다자 분업 표(인피니언/TI/ST)'로 확장. NVIDIA 스택이 부품사들의 공통 백본임을 명시.
- Updated `concepts/sensor-architecture.md`: '5축에 응답하는 구체 사례들 (시리즈 ②편)' 섹션 신설 — TI mmWave/지능형 센서/ST 카이/ST 다축 설계가 5축의 어느 축에 어떤 답을 주는지 표로 정리. 출처 갱신.
- Updated `concepts/physical-ai-sensors.md`: 시각 카테고리 행에 mmWave 레이더와 TI 사례 한 줄 추가, '분류를 넘어' 섹션을 '분류→설계(아키텍처)→부품 속성(지능형)' 3단 구조로 확장. 출처 갱신.
- Updated `concepts/on-device-ai.md`: ST 카이 사례 섹션 신설 — 본 페이지의 '통신 지연·안정성' 동기가 휴머노이드의 안전 명제와 직결됨을 명시. 엣지화의 다축(성능·전력·인터페이스·기능안전·보안) 요건과 [[intelligent-sensor]]·[[sensor-architecture]] 연결도 추가. 출처 갱신.
- Updated `references/etri.md`: 등장 맥락에 '지능형 센서 동향 보고서'를 추가 등장 사례로 기록. 출처 갱신.
- Updated `index.md`: Concepts에 `intelligent-sensor`, References에 `stmicroelectronics`/`texas-instruments`, Ingests 최상단에 본 ingest 추가. nvidia 한 줄 요약 갱신.
- 기존 wiki와의 상충 없음. ①편이 추상 명제(아키텍처 5축)를 세웠다면 ②편은 그 5축 중 '지연·품질·안전' 축에 구체 답안을 채워 넣어 [[sensor-architecture]] 페이지를 두 번째 깊이로 끌어올림. 부품사 reference 3개(인피니언·TI·ST)가 NVIDIA 백본 위에서 분업하는 구조가 위키에 처음으로 정리됨.

## [2026-05-10] ingest | HEARTCOUNT 웨비나 — KPI를 움직이는 의사결정 AI Agent (Semantic MCP)

- Source: `raw/질의응답 챗봇을 넘어, KPI를 움직이는 의사결정 AI Agent.md` (HEARTCOUNT 유튜브 웨비나, 2026-05-08, 양승준 대표 + 부답인 PM, ~1시간 03분 자동 전사).
- Created `ingests/2026-05-10-heartcount-decision-agent-semantic-mcp.md` (Summary, Key points 9섹션, Quotes, Connections).
- Created `concepts/semantic-layer.md` — 정의·텍스트-투-SQL 천장과 2026 컨센서스·구성 요소·역사(MicroStrategy → OLAP → 중앙 IT → Semantic-as-Code → Headless BI)·"메타데이터 본질" 비판·결정론적 작동·Semantic MCP 결합·반자동 유지보수.
- Created `concepts/decision-support-agent.md` — 사람 분석가 3단계 분해, HEARTCOUNT 4가지 설계 원칙, KPI–Driver–Lever 프레임, Semantic MCP 아키텍처, 좌-우 2-layer(결정론/컨텍스트), 4단계 에이전트 루프(Explore-Structure-Execute-Interpret), Y가 없는 정형 데이터의 한계와 Decision Log, 반자동 피드백 루프, 운영 도입 6단계, 기존 대시보드와의 관계.
- Created `references/heartcount.md` — 제품 라인(HEARTCOUNT/ABI/Decision Agent ODA), 인물(양승준·부답인·정선화), 기술 선택(Cube + Semantic MCP + KPI-Driver-Lever).
- Created `references/cube.md` — Cube/View 개념 구조, HEARTCOUNT 데모에서 확인된 강점(결정론적 컴파일, 100% 정확도)/약점(단순 SELECT 약함), dbt SL/LookML 계보 위치.
- Updated `index.md`: Concepts에 `decision-support-agent`/`semantic-layer`, References에 `cube`/`heartcount`, Ingests 최상단에 본 ingest 추가.
- 기존 wiki와의 상충 없음. **신규 도메인 — 데이터 분석/AI 에이전트 클러스터를 처음 시작**. 기존 [[physical-ai]]/[[embedded-bringup]]/[[sdv-software-defined-vehicle]] 클러스터와 직접 연결은 없음. 다만 두 클러스터가 공유하는 메타 명제 — "결정론(좌) + 확률(우)의 보완 구조", "human-in-the-loop", "기존 자산을 갈아엎지 않고 위에 얹기" — 가 양쪽에서 각자의 도메인 언어로 등장하고 있음. 향후 출처가 더 들어오면 이 메타 패턴 자체를 별도 컨셉으로 뽑을 수 있음.

## [2026-05-11] ingest | [모빌리티 그랑프리] ADI, A²B 2.0 공개 — SDV 시대 저지연·이더넷 통합·비용 절감 해답

- Source: `raw/ADI, A²B 2.0 공개…SDV 시대 저지연·이더넷 통합·비용 절감 해답.md` (e4ds.com 배종인 기자, 2026, '모빌리티 그랑프리' 코너). ADI 미국시간 28일 공식 발표 보도.
- Created `ingests/2026-05-11-adi-a2b-2-ethernet-tunneling-sdv.md` (Summary, Key points 6섹션, Quotes, Connections).
- Created `concepts/automotive-audio-bus.md` — A²B 정의 + "매직 버스는 없다" 설계 철학 + A²B 2.0 사양(98.3 Mbps 양방향·119채널·62μs 확정적 지연) + OASPI 이더넷 터널링 + 1.0 호환·분기 + 비용 절감(30%/50%+) + 응용 기능(RNC/PSZ/e-Call) + "보이지 않는 경쟁력" 포지셔닝.
- Created `references/adi.md` — A²B 설계·표준화 주체로 등록. 인물(앤디 랜피어, 자동차 사업부 차량용 오디오 및 네트워킹 전략 총괄) 포함. ADAA245x 시리즈 양산 단계 명시.
- Updated `concepts/sdv-software-defined-vehicle.md`: **'SDV 네트워크 — 매직 버스는 없다' 신설 섹션** 추가. 비동기 이더넷 ↔ 동기 A²B의 역할 분리 표 + OASPI 터널링으로 두 도메인을 한 시스템에 공존시키는 설계 명제 명시. frontmatter `related` 갱신(automotive-audio-bus, adi, 신규 ingest), '다른 영역과의 연결' 두 줄 추가, 출처에 신규 ingest 추가.
- Updated `index.md`: Concepts에 `automotive-audio-bus`, References에 `adi`, Ingests 최상단에 본 ingest 추가.
- 기존 wiki와의 상충 없음. SDV 페이지가 기존엔 OTA·검증·코드 중심(소프트웨어 레이어)으로 정의됐다면, 본 ingest는 **차량 내부 네트워크(물리/링크 레이어)** 측면을 신규로 보강. "역할별 버스 분리 + 이더넷 터널링" 명제는 [[sensor-architecture]]의 5축 중 '지연' 축과 동형의 사고 — 휴머노이드 도메인의 답안(엣지 추론·지능형 센서 분산 처리)과 자동차 도메인의 답안(A²B 2.0 전용 버스)이 같은 메타 패턴 위에서 작동함이 위키에 새로 명시됨. 사용자 사전 협의에 따라 'deterministic-vs-async-bus' 별도 concept은 만들지 않고 `automotive-audio-bus` 본문에 녹임 — 향후 TSN 등 추가 출처가 들어오면 분리 검토.

## [2026-05-14] ingest | 신동주 모빌린트 대표이사 — AI 반도체, 학습에서 추론·엣지로

- Source: `raw/신동주 모빌린트 대표이사, ‘AI 반도체 시장’ 추론 급성장에 ‘엣지’로 이동.md` (e4ds.com 배종인 기자, 2026, 화학경제연구원 'FKI타워' 기술세미나 신동주 대표 발표 'AI 반도체 기술과 시장 동향' 요약).
- Created `ingests/2026-05-14-mobilint-inference-edge-shift.md` (Summary, Key points 9섹션, Quotes, Connections).
- Created `concepts/npu-neural-processing-unit.md` — NPU 설계 원칙 페이지. 핵심 명제(범용성·효율 동시 달성), 효율 자원(저정밀·스크래치패드), 4축 트레이드오프(범용성·효율·실성능·확장성), 풀스택 최적화(아키텍처+컴파일러+SW+알고리즘), "이론 TOPS ≠ 실 성능, 유틸라이제이션이 결정"(모델 분할·메모리 배치 타이밍), 가속기 vs 스탠드얼론 SoC 분류, 엣지 시장 4요건(가성비·전성비·성능·범용성), 한국 NPU 생태계 위치.
- Created `references/mobilint.md` — 한국 팹리스 AI 반도체 회사. 2019 설립·민간 1,000억원·온디바이스~엣지 서버 표적, ARIES 가속기 + REGULUS 스탠드얼론 SoC 듀얼, 90°C/KC/FCC/CE 인증, 윈도우·리눅스·ARM·AMD 지원, 400+ 오픈소스 모델·70+ 유상 PoC, AICC(GPU 대비 4∼배)·관제 CCTV·산불·스마트팩토리·사족 로봇·키오스크·드론 응용, 신동주 대표, 팹리스–소재(패키지·PCB·저유전) 협력 축.
- Updated `concepts/on-device-ai.md`: '왜 필요한가'에 **시장 측 동기(학습 → 추론, 가치 생성의 엣지 이동)** 신설 섹션. '엣지 AI 하드웨어 사례'에 [[mobilint]] ARIES/REGULUS 항목 추가, [[npu-neural-processing-unit]] 자매 페이지 연결 한 줄 추가. frontmatter `related` 및 출처 갱신.
- Updated `concepts/physical-ai.md`: 5계층 스택의 '엣지 하드웨어' 슬롯에 [[mobilint]] ARIES/REGULUS·[[npu-neural-processing-unit]] 한 줄 추가. frontmatter `related` 갱신.
- Updated `index.md`: Concepts에 `npu-neural-processing-unit`, References에 `mobilint`, Ingests 최상단에 본 ingest 추가.
- 기존 wiki와의 상충 없음. **신규 도메인 — AI 반도체 공급자 측면**을 처음 보강. 기존 [[on-device-ai]] 페이지의 기술적 동기(지연·안정성)와 본 ingest의 시장 동기(추론으로의 가치 이동)가 같은 결론에서 만나는 형태로 정리. NPU 페이지는 그동안 위키가 '사용자 측'(모델 경량화·시스템 SW 포팅)에서만 다루던 엣지 AI 스택을 '공급자 측' 풀스택 최적화 관점으로 한 단 보강. 한국 팹리스 NPU 생태계(리벨리온·퓨리오사AI·딥엑스 등)는 모빌린트 페이지에서 언급만 하고 별도 reference는 추가 출처가 들어올 때 분리 검토.

## [2026-05-14] ingest | 에이전트 AI 시대, '소외됐던 CPU'가 돌아왔다 — 추론 전환이 반도체 지형 바꿔

- Source: `raw/에이전트 AI 시대, ‘소외됐던 CPU’가 돌아왔다…추론 전환이 반도체 지형 바꿔.md` (e4ds.com 배종인 기자, 'IT 인사이트' 코너, 2026). 같은 저자·같은 날 모빌린트 ingest와 짝 보도.
- Created `ingests/2026-05-14-cpu-resurgence-agentic-ai-inference.md` (Summary, Key points 7섹션, Quotes 5건, Connections 7건).
- Created `concepts/agentic-ai.md` — 에이전트 AI 신규 컨셉 페이지. 챗봇형(직선) vs 에이전트형(루프) 워크로드 비교, CPU 오케스트레이터 명제(작업 순서·도구 호출·데이터 이동), CPU:GPU 비율(1:4~1:8 → 1:1~1:2), 추론 인프라 시스템 경쟁(CPU+GPU+스토리지+네트워크), CPU 적합 영역(벡터 DB·7~8B SLLM), Intel+NetApp 사례.
- Created `references/intel.md` — 제온 6 + AMX(Advanced Matrix Extensions)를 '에이전트 AI 시대 CPU 재부상' 흐름의 데이터센터 부품 사례로 등록. NetApp 협력.
- Created `references/netapp.md` — AIPod Mini with Intel을 'CPU 중심 추론 어플라이언스' 카테고리의 첫 제품 사례로 등록.
- Updated `concepts/on-device-ai.md`: '시장 측 동기' 섹션에 **두 방향 분기(엣지 NPU / 데이터센터 CPU+AMX)** 명시. frontmatter `related`·출처 갱신.
- Updated `concepts/npu-neural-processing-unit.md`: '다른 페이지와의 관계'에 [[agentic-ai]]·[[intel]] AMX와의 **보완 답안** 한 항목 추가 — 큰 모델=GPU / 중간 모델=NPU 또는 CPU+AMX / 엣지=NPU 세 축 정리. frontmatter·출처 갱신.
- Updated `concepts/physical-ai.md`: '인지 코어 — LLM과 VLM' 섹션 끝에 [[agentic-ai]] 한 단 얹는 흐름 문단 추가, 모빌린트·CPU 보도 두 ingest 인용. frontmatter `related` 갱신.
- Updated `concepts/decision-support-agent.md`: frontmatter `related`에 [[agentic-ai]]·신규 ingest 추가. HEARTCOUNT 4단계 루프(Explore→Structure→Execute→Interpret)가 본 ingest의 일반 에이전트 루프(계획→도구→호출→검증)의 도메인 구현임을 [[agentic-ai]] 본문에서 명시.
- Updated `references/mobilint.md`: frontmatter·'본 위키 내 등장 맥락'에 짝 ingest 추가. 인용된 시장 발표("작년 추론 ≈ 학습, 내년 추론이 더 크다")가 신동주 대표 발표일 가능성 명시.
- Updated `index.md`: Concepts에 `agentic-ai`, References에 `intel`/`netapp`, Ingests 최상단에 본 ingest 추가.
- 기존 wiki와의 상충 없음. **위키에 큰 cross-domain 합류가 일어남**: 그동안 (1) 피지컬 AI/온디바이스 AI 클러스터, (2) 데이터 분석/의사결정 에이전트 클러스터(HEARTCOUNT)가 직접 연결이 없었는데, [[agentic-ai]] 페이지가 두 클러스터의 공통 워크로드 패턴(루프 + 도구 호출)을 상위 추상으로 묶음. 같은 워크로드 형태가 도메인별로 다른 이름(피지컬 AI의 에이전트, 데이터 분석의 ODA, 데이터센터 추론의 에이전틱 워크로드)으로 등장한다는 사실이 위키에 처음 명시됨. 어제 모빌린트 ingest와 짝지어, '추론으로의 무게중심 이동' 명제의 두 답안(엣지 NPU / 데이터센터 CPU+AMX)이 위키에 동시에 자리잡음.

## [2026-05-14] ingest | 반도체 나오기 전부터 코드를 짜라 — 차량용 RISC-V 전환, 개발자가 먼저 준비할 것들

- Source: `raw/반도체 나오기 전부터 코드를 짜라…차량용 RISC-V 전환, 개발자가 먼저 준비할 것들.md` (e4ds.com 배종인 기자, '모빌리티 그랑프리' 코너, 2026). 인피니언 20일 기자간담회 보도.
- Created `ingests/2026-05-14-infineon-risc-v-shift-left-sdv.md` (Summary, Key points 8섹션, Quotes 5건, Connections 6건).
- Created `concepts/risc-v.md` — 오픈 표준 ISA. 모듈형 구조(필요 기능만 선택)로 자동차 안전·보안·확장성 대응. AURIX 멀티 아키텍처(TriCore+Arm+RISC-V) 안에서의 위치, "코어가 아니라 개발 순서를 바꾸는 일" 명제, 단기 부담 ↑ / 장기 벤더 종속 ↓ + 확장 워크로드(향후 AI 기능) 대응.
- Created `concepts/shift-left-development.md` — 시프트-레프트 방법론. 차량 플랫폼 개발 주기 3~4년 단축 압력, 가상 프로토타입 → 디지털 트윈 진화 로드맵, 개발팀 4가지 준비(프리-실리콘 표준화 / 툴체인 동등성 / AUTOSAR·RTOS 포팅 게이트 / 안전·보안 산출물 체계), 인피니언 DRIVECORE 번들(iLLDs·VDK·LLVM·디버그·트레이스), HIL과의 단계 차이(전반 vs 후반)·시간축 보완 관계.
- Updated `references/infineon.md`: **대폭 확장**. 휴머노이드/피지컬 AI 단일 사례였던 페이지에 **자동차/SDV 사업** 섹션 신설, AURIX 멀티 아키텍처(TriCore + Arm + RISC-V) 라인업 표, DRIVECORE 번들 + 디지털 트윈 로드맵, **인물(토마스 뵘 수석부사장·최재홍 코리아 기술총괄 부사장)** 추가, 두 도메인에서의 같은 패턴('개별 부품이 아니라 플랫폼·생태계 통합') 정리.
- Updated `concepts/sdv-software-defined-vehicle.md`: **'개발 방법론 — 시프트-레프트' 신설 섹션** 추가. 기존 SDV 페이지가 OTA·검증(NI HIL)·차량 네트워크(ADI A²B)를 다뤘다면, 본 ingest로 **개발 순서 재배치** 차원을 보강 — 차량 SW가 칩 위에서 어떻게 자라느냐의 사전 단계. '다른 영역과의 연결'에 shift-left-development·risc-v·infineon 세 항목 추가. frontmatter `related`·출처 갱신.
- Updated `concepts/embedded-bringup.md`: '다른 영역과의 연결'에 [[shift-left-development]] 항목 추가 — 본 페이지의 2단계(첫 부팅 성공률 < 10%) 작업이 가상 프로토타입으로 앞당겨지는 시간축 재배치 명시, ARM 기술 흐름이 [[risc-v]] 도메인으로도 동형 이식됨을 한 줄 추가. frontmatter·출처 갱신.
- Updated `concepts/hardware-in-the-loop-simulation.md`: **'시프트-레프트와의 짝 관계' 신설 섹션** 추가. HIL(후반 검증) ↔ 시프트-레프트(전반 개발)의 시간축 보완 관계, 양방향 폐쇄 루프(실차 데이터가 가상 모델 보정 → 디지털 트윈 진화)를 표로 정리. frontmatter·출처 갱신.
- Updated `index.md`: Concepts에 `risc-v`·`shift-left-development`, References의 `infineon` 한 줄 요약을 두 도메인 사업 반영하도록 갱신, Ingests 최상단에 본 ingest 추가.
- 기존 wiki와의 상충 없음. **자동차/SDV 클러스터에 '개발 방법론' 층위가 신규로 추가됨**. 종전 SDV 페이지가 다룬 차원이 (a) OTA·검증(HIL), (b) 차량 네트워크(A²B/이더넷 터널링) 두 가지였다면, 본 ingest가 (c) 개발 순서 재배치(시프트-레프트 + 가상 프로토타입 → 디지털 트윈) 차원을 더해 **3차원 구조**가 완성. 인피니언이 본 위키에서 **두 도메인을 동시에 채우는 첫 reference**가 됨 — 휴머노이드의 '디지털 트윈으로 HW 제작 이전 검증'(②편 ingest)과 자동차의 '가상 프로토타입 → 디지털 트윈'(본 ingest)이 같은 사고의 두 도메인 변형임을 reference 페이지가 직접 진술. 같은 시점에 들어온 [[mobilint]] ingest의 "확장 워크로드 = AI 기능"이 본 ingest의 "장기 효과 = 향후 AI 기능 유연성" 명제와 직접 닿아, AI 반도체–차량용 반도체 두 도메인이 같은 시장 압력(엣지 추론 + 시스템 통합) 위에서 작동함도 새로 명시됨.

## [2026-05-21] ingest | 01 임베디드 플랫폼 : CPU

- Source: `raw/01 임베디드 플랫폼  CPU.md` (devsophia 티스토리, 2019-05-03, 유명환 『Fun + Fun 뻔뻔하게 배우는 임베디드 리눅스』(지앤선, 2010) 참고).
- Created `ingests/2026-05-21-embedded-platform-cpu.md` (Summary, Key points 5섹션, Quotes 3건, Connections 4건).
- Created `concepts/embedded-platform.md` — 임베디드 플랫폼 3구성요소(HW+SW+Tool), 소프트웨어 선택 기준 표(Firmware/RTOS/Non-RTOS), CPU = Core + Peripheral 분해, HW/SW 관점 선정(Peripheral 내장 vs Core 비트수·OS 매칭), MPU vs MCU 명확 정의, "임베디드 SW = CPU Peripheral 내 레지스터 설정 코드" 두괄식 정의, [[embedded-bringup]]·[[risc-v]]·[[on-device-ai]]·[[mipi-d-phy]] 연결.
- Updated `concepts/embedded-bringup.md`: 1단계 부품 산정 문단에 [[embedded-platform]] 한 줄 추가(의사결정 프레임을 외부 페이지로 분리), '다른 영역과의 연결' 최상단에 [[embedded-platform]] 항목 신설(본 페이지=고른 뒤, 새 페이지=고르기 전의 시간 관계), frontmatter `related`·출처에 신규 concept·ingest 추가.
- Updated `index.md`: Concepts에 `embedded-platform`, Ingests 최상단에 본 ingest 추가.
- 기존 wiki와의 상충 없음. **위키 임베디드 클러스터의 "layer 0"(정의 층위)가 처음으로 깔림**. 종전엔 브링업 페이지가 1단계 부품 산정을 짧게만 언급하고 곧장 2단계 기술 흐름으로 넘어갔는데, 본 ingest로 그 1단계의 의사결정 프레임 — CPU=Core+Peripheral, MPU vs MCU, RTOS/Firmware 선택 — 이 별도 페이지로 분리되어 위키 전체의 임베디드 진입 경로가 정돈됨. 출처가 2019년 입문 블로그라 새로운 산업 명제는 추가되지 않지만, 이후 [[risc-v]]·[[on-device-ai]]·[[mipi-d-phy]] 등 위에서 다뤄지는 페이지들이 암묵적으로 가정하고 있던 용어 체계가 위키에 명시적으로 자리잡음. MPU/MCU·RTOS/Firmware는 자체 개별 페이지로 분화하지 않고 본 페이지 내부 섹션으로 흡수 — 추가 출처가 들어오면 분리 검토.

## [2026-05-21] edit | Vault 구조 재배치 — 콘텐츠 디렉토리를 `wiki/` 아래로 이동

- 사용자 요청에 따라 vault root의 콘텐츠 디렉토리 5개(`concepts/`, `ingests/`, `references/`, `projects/`, `logs/`)와 `index.md`를 모두 `wiki/` 하위로 이동.
- `raw/`는 사용자 지시대로 root 유지(불변 원본 더미). `.obsidian/`·`.git/`·`CLAUDE.md`·`llm-wiki.md`도 root 유지(설정/스키마/스펙).
- 새 구조:
  - `vault_root/{CLAUDE.md, llm-wiki.md, raw/, wiki/}`
  - `wiki/{index.md, logs/, ingests/, concepts/, references/, projects/}`
- `CLAUDE.md` 갱신: Note types 표의 폴더 컬럼 / "Folder routing (canonical)" 다이어그램 / Ingest pipeline 단계 3·5·6 / Log entry format 헤더와 grep 예시 / Index format / Query operation 단계 1 / Persistent rules 규칙 1·2 — 모든 경로 표현에 `wiki/` 접두사 추가. `raw/`는 "at the vault root"로 명시.
- 위키 노트 본문·frontmatter는 손대지 않음. wikilinks는 슬러그 기반이라 폴더 이동의 영향 없음. `source: raw/...` 경로는 vault root 기준 상대 경로로 그대로 유효.
- Obsidian 사용 측면: vault root는 그대로(`.obsidian/`이 있는 곳). Obsidian에는 `wiki/`가 일반 하위 폴더로 보이며 검색·그래프·백링크 동작에 영향 없음.

## [2026-05-21] ingest | 개발자의 삶 - 플랫폼이란

- Source: `raw/개발자의 삶 - 플랫폼이란.md` (Karen, OKKY, 2018-08-14, 2014·2015 두 차례 수정 표시). 원 글: 김수보 소장 블로그 「IT의 중심에서」. 참고 글: 세아향, 「플랫폼이란 무엇인가?」 (2012-07-06).
- Created `wiki/ingests/2026-05-21-platform-meaning-types.md` (Summary, Key points 7섹션, Quotes 5건, Connections 4건).
- Created `wiki/concepts/platform.md` — '플랫폼' 메타 컨셉. 어원/본질 → 4도메인 분류 표(HW: 표준 공정·소나타+K5 / SW: 공통 실행 환경·Java/MAME / Service: Open API·Twitter/Facebook / Business: 앱스토어 생태계) → 비즈니스 플랫폼 두 유형(① 성공 비즈니스→플랫폼 vs ② 플랫폼→비즈니스, "헷갈리지 말 것" 강한 명제) → 신개척지 명제(범용 HW 기반) → **본 위키에서의 위치 표**: [[embedded-platform]](HW+SW 결합형), [[sdv-software-defined-vehicle]](비즈니스/신개척지·자동차는 ① 유형), [[decision-support-agent]](서비스 플랫폼), [[semantic-layer]](서비스 플랫폼 백엔드 부품) → IT 사업가 명제([[infineon]] 두 도메인 동시 진입을 부품사 측 사례로 연결).
- Updated `wiki/concepts/embedded-platform.md`: 본문 도입부에 [[platform]] 메타 컨셉의 어느 분류에 속하는지(HW+SW 결합·공통 실행 환경 쪽) 한 줄 추가, '다른 영역과의 연결' 최상단에 [[platform]] 항목 신설(상위 추상으로의 upcasting 명시), frontmatter `related`·출처에 [[platform]]·신규 ingest 추가.
- Updated `wiki/index.md`: Concepts에 `platform` 한 줄 추가, Ingests 최상단에 본 ingest 추가, Logs 한 줄 요약의 경로(`logs/log.md` → `wiki/logs/log.md`)를 어제 구조 이전 결과에 맞춰 정정.
- 기존 wiki와의 상충 없음. **위키에 메타 분류 층위(layer −1)가 처음으로 깔림**. 그동안 같은 단어 '플랫폼'이 [[embedded-platform]](HW+SW+Tool), [[sdv-software-defined-vehicle]]("바퀴 달린 스마트폰" = 비즈니스 플랫폼), [[decision-support-agent]] ODA(서비스 플랫폼), [[npu-neural-processing-unit]] 풀스택 최적화의 함의 등 도메인마다 다른 의미로 등장해 왔는데, 이제 [[platform]] 페이지의 **"본 위키에서의 위치 표"** 가 모든 등장처를 한 카테고리에 매핑해 둠. 이 표는 새 페이지가 추가될 때마다 한 줄씩 누적하도록 페이지 본문에 안내. 비즈니스 플랫폼 두 유형 명제(①/②)는 자동차 OEM의 SDV 전환이 ①에 해당한다는 단정으로 위키에 처음 명시. 출처 글의 2012년 후보 "구글 자동차"가 본 위키 시점(2026)에서 SDV 형태로 실체화되었다는 시간 비교도 [[platform]] 본문에 기록. 추가 출처가 들어오면 [[sdv-software-defined-vehicle]]·[[decision-support-agent]] 등의 페이지에도 본 분류 인용을 역방향으로 한 줄씩 추가하는 방향으로 정돈 가능 — 이번에는 신규 페이지 본문에만 모아두고 기존 페이지들은 손대지 않음.

## [2026-05-22] ingest | OP-TEE (Trusted Firmware 프로젝트 페이지)

- Source: `raw/OP-TEE.md` (Trusted Firmware 「OP-TEE」 프로젝트 페이지, https://www.trustedfirmware.org/projects/op-tee/ , 게시일·저자 미상). 본문은 1문단짜리 프로젝트 소개 블러브 + 기여 안내 한 줄.
- Created `wiki/ingests/2026-05-22-op-tee.md` (Summary, Key points 5건, Quotes 2건, Connections 4건). 출처가 얇아 ingest 자체도 짧음.
- Created `wiki/concepts/tee-trusted-execution-environment.md` — **위키 보안 클러스터의 첫 stub 페이지**. 정의(rich OS와 분리된 HW 격리 실행 환경) + 두 세계 모델(non-secure/secure 표) + GlobalPlatform 표준 두 API(Internal Core / Client) + HW 의존성(TrustZone, Cortex-M의 TrustZone-M·RISC-V의 PMP/Keystone은 후속 출처 슬롯으로 명시) + 본 위키 내 위치 단락에 후속 출처가 채울 슬롯 4개 적어둠([[embedded-bringup]] 보안 부팅 시점·[[sdv-software-defined-vehicle]] ISO 21434·[[on-device-ai]] 모델/키 보호·[[risc-v]] 비-TrustZone 답안).
- Created `wiki/references/op-tee.md` — OP-TEE 프로젝트 자체의 reference 페이지. 요약 표(분류·HW·짝 OS·표준 준거·거버넌스·공식 페이지) + API 두 면 + 출처 한계 단락 명시(인물·릴리스 이력·산업 채택 사례 모두 후속 출처 대기).
- Updated `wiki/index.md`: Concepts에 `tee-trusted-execution-environment`, References에 `op-tee`, Ingests 최상단에 본 ingest 추가.
- 기존 wiki와의 상충 없음. **위키에 보안 도메인이 처음으로 들어옴**. 종전 보안 관련 단편 언급은 [[sdv-software-defined-vehicle]]의 ISO 21434 한 줄, [[hardware-in-the-loop-simulation]]의 SLSC Fault Injection·MACsec·Fuzzing 한 줄 정도로 산재돼 있었는데, 이제 TEE라는 명시적 컨셉이 그 단편들이 미래에 묶일 수 있는 결합 지점으로 자리. 출처가 얇아 신규 페이지 3개 모두 stub 수준이며, 본문에 **"후속 출처 슬롯"을 명시적으로 적어두는 패턴**을 채택 — 자동차 ISO 21434, 보안 부팅, 온디바이스 AI 모델 보호, RISC-V 비-TrustZone 답안 네 군데. 기존 페이지들([[embedded-bringup]]·[[sdv-software-defined-vehicle]]·[[on-device-ai]]·[[risc-v]])은 의도적으로 손대지 않음 — 얇은 출처로 양방향 backlinks를 추가하면 기존 페이지의 신뢰도가 출처 무게에 비해 과해지므로, 인용은 후속 출처가 들어올 때 역방향으로 보강 예정. 컨셉 페이지 슬러그는 위키 관례(`npu-neural-processing-unit`, `sdv-software-defined-vehicle`, `mipi-d-phy`)에 맞춰 `tee-trusted-execution-environment`로 함.

## [2026-05-22] ingest | 보안 부팅 — NVIDIA Jetson Linux 개발자 가이드

- Source: `raw/보안 부팅 — NVIDIA Jetson Linux 개발자 가이드.md` (NVIDIA Jetson Linux Developer Guide r38.4의 "Secure Boot" 페이지, 한국어 기계 번역. 원문 URL: docs.nvidia.com/jetson/archives/r38.4/DeveloperGuide/SD/Security/SecureBoot.html). 2297줄 분량의 두꺼운 공식 문서. Jetson Thor(T264) + Jetson Orin(T234) 두 시리즈 포괄.
- Created `wiki/ingests/2026-05-22-jetson-linux-secure-boot.md` (Summary, Key points 8섹션, Quotes 5건, Connections 5건). NVIDIA 절차 디테일(XML 형식·CLI 옵션·키 생성 명령)은 의도적으로 흡수하지 않고, 아키텍처와 단계 간 권한 분리에 집중.
- Created `wiki/concepts/secure-boot.md` — 위키 보안 클러스터의 **두 번째 컨셉**(첫 번째는 어제의 [[tee-trusted-execution-environment]]). 신뢰 체인 5단계 다이어그램(HW 루트 → 부트로더 → UEFI → 페이로드 → 커널 모듈) + 두 구간(부트로더가 신뢰 루트 종료선) + 퓨즈 일방향성(brick 사고 메커니즘) + PKC 알고리즘(RSA-3K·ECDSA P-256/P-521·**XMSS post-quantum**)·취소 가능성(Thor 16 PKC) + UEFI 키 위계(PK→KEK→db, dbx) + **OP-TEE 협력 패턴 표**(UEFI Payload 암호화·UEFI 변수 보호 두 케이스 모두 EKB→user key PTA→TA 경로) + PV 키(권한 위임) + 커널 모듈 서명. **본 위키 내 위치 단락**에서 [[tee-trusted-execution-environment]]와의 역할 분담을 명시(*어디에서* vs *어떻게*).
- Updated `wiki/concepts/tee-trusted-execution-environment.md`: 어제 stub 4슬롯 중 **2슬롯을 본 ingest로 채움** — (a) TEE 초기화 시점 = 부트로더 → UEFI 전이 직후 OP-TEE 사이드라인 가동, (b) TEE Client API 사용 패턴 = L4tLauncher가 TA 호출. 신규 섹션 "시점·사용 패턴 — Jetson Linux 사례" 추가. 자매 컨셉 [[secure-boot]]과의 분담 표 추가. frontmatter `related`·출처에 secure-boot·신규 ingest·nvidia 추가. 페이지의 자기 묘사를 "stub" → "추상 정의 층"으로 갱신.
- Updated `wiki/references/op-tee.md`: 어제 명시해둔 "산업 채택 사례 후속 출처 슬롯"을 본 ingest로 채움. 신규 섹션 "산업 채택 사례 — NVIDIA Jetson Linux" 추가(UEFI Payload 암호화 + UEFI 변수 보호 두 협력 패턴 표). frontmatter·출처 갱신. "메모 — 출처 한계" 단락은 "후속 출처 슬롯"으로 재구성하며 AUTOSAR Adaptive·온디바이스 AI 모델 보호 슬롯만 잔존.
- Updated `wiki/concepts/embedded-bringup.md`: '다른 영역과의 연결'에 [[secure-boot]] 항목 추가 — 2단계 부팅 흐름의 각 전이에 검증 단이 얹히는 보안 확장. 1단계 부품 산정에서 PKC/SBK/취소 정책·퓨즈 종속성 순서를 미리 정해 두지 않으면 brick 사고로 이어진다는 명제 추가. frontmatter·출처 갱신.
- Updated `wiki/references/nvidia.md`: 신규 섹션 "Jetson 보안 스택 — Thor vs Orin" 추가. Thor·Orin 두 시리즈의 보안 기능 차이(PKC 키 개수·인증 방식 명시 위치·추가 키 명명·post-quantum 지원·PV 키 지원·OP-TEE 통합)를 표로 정리. NVIDIA가 [[op-tee]]의 첫 산업 채택 사례 제공자임을 reference 페이지가 직접 진술. frontmatter·출처 갱신.
- Updated `wiki/index.md`: Concepts에 `secure-boot`, Ingests 최상단에 본 ingest 추가, `nvidia` 한 줄 요약을 Jetson Linux Secure Boot 포함하도록 갱신.
- 기존 wiki와의 상충 없음. **보안 클러스터가 stub에서 실제 컨셉 페이지 두 개로 확장됨**. 어제 들어온 [[tee-trusted-execution-environment]]+[[op-tee]] 두 stub에 본 ingest가 *어디에서/어떻게* 짝으로 결합되는 두 번째 컨셉 [[secure-boot]]를 더해 한 쌍을 완성. NVIDIA Jetson은 본 위키에서 (a) 피지컬 AI 백본(Jetson Thor·Holoscan·Halos·Isaac), (b) 보안 부팅·TEE 통합의 첫 산업 채택 사례 — 두 영역을 동시에 채우는 reference로 자리. 후속 출처 슬롯이 4 → 4(자동차 ISO 21434·온디바이스 AI 모델 보호·RISC-V 비-TrustZone·Cortex-M의 TrustZone-M·다른 SoC의 secure boot 자료 — 총 5)로 재구성. 본 ingest로 위키 임베디드 보안 트랙은 이제 NVIDIA Jetson 외 SoC(Qualcomm·NXP·인피니언 AURIX) 측 자료가 들어오면 즉시 비교 검증 가능한 골격을 갖춤.
