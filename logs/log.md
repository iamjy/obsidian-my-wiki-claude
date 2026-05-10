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
