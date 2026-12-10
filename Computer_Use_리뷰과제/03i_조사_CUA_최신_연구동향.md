# Computer-Use Agent 조사 (Part I): 지금 가장 뜨거운 연구 분야 (2025년 중반~2026년 12월)

> 작성 기준일: 2026-12-10. 이 노트는 03a~03e에서 이미 다룬 주제(GUI grounding 모델, planner–grounder 분리, R1식 RL(UI-R1, GUI-R1), UI-TARS-2 multi-turn RL, Agent S3 Behavior Best-of-N, WebDreamer류 world model, OSWorld/OSWorld-Verified/OSWorld 2.0, prompt injection 공격, METR time horizon, MCP/GUI hybrid)를 **반복하지 않는다**. 대신 그 다음 단계로 연구가 몰리는 곳을 찾는다.
>
> **표기 규칙**(README와 같음)
> - ✅ 1차 출처에서 직접 확인함. arXiv 논문은 arXiv API의 메타데이터(제목, 저자, 최초 게시일, 초록, 저자 코멘트)로 확인했다. 학회 채택 여부는 대부분 **저자가 arXiv 코멘트에 직접 적은 내용**이므로, 본문에 인용하기 전에 학회 proceedings에서 한 번 더 확인할 것을 권한다.
> - △ 2차 출처(언론, 검색 요약)에만 근거함
> - **[unverified]** 확인하지 못함
>
> 2026년 arXiv 논문은 대부분 동료 심사를 거치지 않은 preprint다. 초록의 수치는 저자 주장이다.

---

## 0. "뜨거움"을 어떻게 쟀나

**① arXiv 계량.** arXiv API로 초록에 `GUI agent(s)`, `computer-use/computer use agent(s)`, `computer-using agent`, `web agent(s)`, `mobile agent(s)`, `OSWorld`, `AndroidWorld` 중 하나를 포함한 논문을 2024-01부터 2026-12-09까지 수집했다(1,420편). 반기별 편수는 56 → 73 → 162 → 263 → **408(2026 상반기)** → **458(2026-07~12-09)**로 늘었다. 분야 전체가 1년 만에 약 1.7배로 커진 것이다. 이 집합의 제목과 초록에 주제별 정규식을 적용해 비중의 변화를 보았다. API 구문 검색은 일부 논문을 놓치고 정규식 분류도 거칠다. 따라서 절대 편수보다 **비중이 어떻게 변했는지**를 보는 지표로만 쓴다.

**② 학회 채택(저자 자기 표기, 하한값).** 위 집합에서 arXiv 코멘트에 학회 채택을 적은 논문을 세었다. ACL 2026 22편, EMNLP 2026 25편, ICML 2026 15편(워크숍 별도 3편), ICLR 2026 14편, CVPR 2026 13편, NeurIPS 2026 13편(워크숍 별도 6편)이다. 코멘트를 적지 않은 논문이 많으므로 실제 수는 이보다 많다.

**③ 워크숍 지형.** 이번 조사에서 가장 흥미로운 결과다. ICML 2025에는 **CUA 전용 워크숍**(Workshop on Computer Use Agents)이 있었다 ✅. 그런데 2026년 ICLR·ICML·NeurIPS의 공식 워크숍 목록에는 computer use나 GUI agent를 제목에 단 워크숍이 **하나도 없다** ✅. 그 대신 CUA 논문은 *검증*(NeurIPS 2026 "Who Verifies the Agents?"), *안전*(Agents in the Wild: ICLR→ICML→NeurIPS 2026 3회 연속 개최), *메모리·평생학습*(ICLR 2026 MemAgents, Lifelong Agents, Recursive Self-Improvement), *온디바이스*(NeurIPS 2026 On-Device Intelligence, ICML 2026 SCALE), *엔터프라이즈 벤치마크*(NeurIPS 2026 Agentic AI Benchmark and Application for Enterprise Tasks) 같은 **범용 에이전트 주제 워크숍으로 흩어져 들어갔다** ✅. CUA 전용 행사는 HCI 학회(CHI 2026 W38 Human-AI-UI Interactions, IUI 2026 TRUST-CUA) ✅와 비전 학회(ECCV 2026 Multimodal Digital Agents) △로 옮겨 갔다. 해석하면 CUA는 이제 독립 분야라기보다 **"에이전트 연구의 대표 시험대"**로 주류에 흡수되고 있다.

---

## 1. Top-8 랭킹표

비중 변화는 2025H1 → 2025H2 → 2026H1 → 2026H2 순이다. "제목"은 제목에 키워드가 들어간 논문 수이고, "초록"은 초록 기준 비중이다.

| 순위 | 분야 | 왜 지금 뜨거운가 | 핵심 논문(2025–26) | 모멘텀 근거 |
|---|---|---|---|---|
| **1** | **검증 가능한 학습 환경·과제의 대량 합성**(RLVR용 환경 스케일링) | 수학·코딩에서 성공한 RLVR을 CUA로 옮기려면 "환경 + 결정론적 보상"이 필요하다. 이제 병목은 모델이 아니라 환경이다 | CUA-Gym, Gym-Anything, InfiniteWeb, Echoverse, Fara-1.5, OSGym, MAI-Gym, EvoCUA | 제목 기준 env/gym/world/합성 논문 21 → 23 → 62 → 78편. NeurIPS 2026·ACL 2026 채택. Microsoft(Fara1.5, Echoverse)와 Qwen 계열 기술보고서가 모두 "환경 flywheel"을 핵심으로 내세움 |
| **2** | **보상모델·검증기·trajectory judge** | 환경을 늘리면 "성공했는지"를 판정하는 비용과 정확도가 새 병목이 된다. 판정기는 학습 신호이자 평가 기준이므로 오류가 두 곳에 동시에 퍼진다 | OS-Themis, VeriCUA, OSReward, Universal Verifier, CUARewardBench, AgentHorizon, ProRe, WebArbiter | 제목 7 → 12 → 33 → 36편(약 5배). NeurIPS 2026 전용 워크숍 "Who Verifies the Agents?". ICLR 2026 채택 2편 |
| **3** | **경험·메모리·스킬 기반 자기진화와 지속학습** | 정적 모방학습의 한계가 드러났다. 실패 경험을 재활용하고 스킬 라이브러리(SKILL.md 등)를 축적하는 쪽으로 이동 중이다 | EvoCUA, NorthCUA, UI-Voyager, SE-GA, CUA-Skill, ACuRL, SkillShift-Bench, WebArena-Drift | 제목 11 → 11 → 54 → 48편. 초록에 "skill"이 나오는 논문 5 → 37 → 37편. ICLR 2026 메모리·평생학습·RSI 워크숍 3개 |
| **4** | **장기·전문 소프트웨어 과제와 오류 복구** | 일상 과제 벤치마크가 포화되자 CAD·과학 SW·EHR·ERP·SaaS로 이동했다. 성공률이 10~30%대로 다시 떨어진다 | CADWorld, SaaS-Bench, Workflow-GYM, ChainWorld, OSWorld-Science, MedUIGym, RoTS(GUI-RobustEval), Latent Failure | 초록 기준 12% → 18% → 24% → 22%. ICML 2026 Spotlight(RoTS). NeurIPS 2026 엔터프라이즈 워크숍 |
| **5** | **평가 과학**(판정 규칙, 통계, 재현성, 포화) | "replay 스크립트가 frontier 모델을 이긴다"는 식의 결과가 연달아 나오며 리더보드 수치에 대한 신뢰가 흔들렸다 | Statistical Precipice, PhoneBench, Self-Report Leakage, Judgment Rules, WebArena-Lite 감사, OSWorld-Pro, WebArena-Pro | 제목 8 → 18 → 43 → 49편. NeurIPS 2026 "Can We Trust AI Evaluation?" 워크숍. ICSE 2027·NeurIPS 2026 E&D 채택 |
| **6** | **안전 2.0**: AI control, 실행 전 가드레일, 런타임 모니터, 프라이버시 | 공격(injection) 연구에서 **방어·통제 구조** 연구로 무게가 옮겨 갔다. 평범한 지시에서도 해가 발생한다는 증거가 쌓였다 | Control OSWorld, OS-BLIND, OSGuard, SafePred, Secure-CUA, PriMobiBench, 감독 전략 비교 연구 | 제목 21 → 34 → 57 → 63편(비중은 13~14%로 큰 분야가 그대로 커짐). Agents in the Wild 워크숍 2026년 3회. ACM CCS 2026 |
| **7** | **효율성: 지연, 토큰, 소형·온디바이스 모델** | 사람보다 수 배~수십 배 느린 것이 배포의 최대 장애다. 소형 모델과 NPU 배포 수요가 생겼다 | Efficient GUI Agents 서베이, Agent JIT(ICML 2026), PreAct, ReVision, Mobile NPU, LEASH, Time to Ground | 제목 12 → 17 → 38 → 37편. NeurIPS 2026 On-Device Intelligence, ICML 2026 SCALE 워크숍. Microsoft Fara1.5 4B/9B |
| **8** | **사용자 모델링: 명료화 질문·개인화·능동형 에이전트** | "완전히 명시된 과제"는 풀리기 시작했다. 다음 과제는 모호한 요청과 사람의 감독이다 | iPrefBench, PhoneBench-Hard(ask-user), Deep Personalization(Coco), Active Preference Acquisition, CUA UX 설계 공간 | 초록 기준 6% → 9% → 11% → 7%. CHI 2026 W38·W2, IUI 2026 TRUST-CUA 워크숍 |

**차순위(top-8 밖이지만 신호가 있음):** 비디오·튜토리얼 학습(큰 데이터셋이 top venue에 채택되었으나 편수는 정체), GUI+CLI hybrid(03 노트의 MCP 논의를 넘어 CLI·코드로 확장), world model을 **검증기·가드레일**로 쓰는 연구(제목 1 → 3 → 8 → 14편), CUA에서 robot-use로의 확장.

**기각 또는 약함:** 다국어 UI(반기당 2~3편으로 정체. 아래 "연구 공백" 참조). Web Bot Auth 같은 에이전트 인증 표준(arXiv 논문 0~1편. 연구보다 표준화·산업 트랙). 모바일 단독 연구(비중 41% → 29~33%로 하락. AndroidWorld 포화).

---

## 2. 분야별 정리

### 2.1 검증 가능한 환경·과제 대량 합성 (1위)

- **CUA-Gym**: Generator agent가 초기·목표 상태를, Discriminator agent가 보상 함수를 따로 작성해 검증된 RLVR 튜플 32,112개(환경 110개)를 만들었다. GSPO로 학습한 A17B 모델이 OSWorld-Verified 72.6%를 기록했고, 데이터 양과 환경 다양성에 따라 성능이 매끄럽게 늘었다 ✅ (Wang et al., 2026a).
- **Gym-Anything**(NeurIPS 2026, 저자 표기): 환경 구축 자체를 multi-agent 과제로 본다. 코딩 에이전트가 설치하고 감사(audit) 에이전트가 검증한다. 미국 GDP 직업 분류에 맞춰 소프트웨어 200개, 장기 과제 1만 개 이상(CUA-World)을 만들었고, 500 step 이상 필요한 과제도 포함된다 ✅ (Aggarwal et al., 2026).
- **InfiniteWeb**(ACL 2026), **GUI-GENESIS**, **AutoWebWorld**(FSM 기반): 실제 앱을 가벼운 웹 환경으로 재구성하고 코드 수준의 보상을 붙인다 ✅.
- **인프라.** OSGym(OS 샌드박스 대량 운영), MAI-Gym(병렬 인스턴스 2만 개), CUA-Sandbox(런타임을 공유하고 상태만 분리), TClone(라이브 GUI 작업공간 fork) ✅.
- **산업.** Microsoft Fara-1.5는 데이터 파이프라인을 환경·solver·verifier 세 모듈로 구성했다 ✅ (Awadallah et al., 2026). 같은 계열의 Echoverse는 "환경의 *수*가 아니라 *깊이*"가 중요하다고 보고했다. 얕은 환경으로 학습하면 실제 사이트 정확도가 오히려 떨어졌고(80.0 → 75.0), 깊은 환경에서는 올랐다(80.0 → 85.0) ✅ (Pandya et al., 2026).
- **새 질문: "환경이 얼마나 완전해야 하나."** 정답 경로 하나만 보상하는 verifier는 성공률을 10.53%p 낮췄다. 불필요한 기능을 쳐내면 성공률이 51.61%에서 56.13%로 올랐지만, 이 효과는 가중 방식에 따라 뒤집혔다 ✅ (Wang et al., 2026b). 환경 설계가 이론의 대상이 되기 시작했다는 신호다.

### 2.2 보상모델·검증기·judge (2위)

- **Prompted judge의 천장.** VeriCUA는 4B부터 GPT-5.4까지 prompted judge의 매크로 일치율이 **68~70%에서 정체**한다고 보고했다. 해법으로 "무엇을 확인하고 언제 멈출지"를 RL로 학습하는 능동 검증을 제안했다 ✅ (Wang et al., 2026c).
- **관대함 편향(leniency bias).** OSReward는 최신 VLM judge들이 공통적으로 **실패한 실행을 성공으로 판정하는 경향**을 보였다고 보고했다. 신뢰할 만한 judge는 비싸고 저렴한 오픈 모델은 크게 뒤처진다. 저자들이 공개한 OS-Shepherd(9B/35B)는 상용 judge와 비슷한 수준을 30~60배 낮은 비용으로 낸다고 주장한다 ✅ (Sun et al., 2026).
- **설계 원칙.** Microsoft의 Universal Verifier는 rubric 분리, process/outcome 보상 분리, 통제 가능/불가능 실패 구분, 분할 정복식 컨텍스트 관리를 원칙으로 삼았다. 사람 간 일치 수준에 도달했고, 위양성률은 WebVoyager(45% 이상)·WebJudge(22% 이상)에 비해 거의 0이라고 보고했다 ✅ (Rosset et al., 2026).
- **Judge 벤치마크가 따로 생김.** CUARewardBench(ORM·PRM 동시 평가) ✅, AgentHorizon(사람이 녹화한 166시간 분량에서 뽑은 1,373개 과제, 지시를 맞바꾼 음성 쌍 설계) ✅.
- **능동 보상.** ProRe(ICLR 2026)는 judge가 환경을 직접 탐색해 증거를 모으며, 정책 성공률을 최대 22.4% 높였다 ✅. OS-Themis는 milestone 단위로 분해한 multi-agent critic으로 AndroidWorld online RL에서 +10.3%를 보고했다 ✅.

### 2.3 경험·메모리·스킬 기반 자기진화 (3위)

- **경험 flywheel.** EvoCUA는 검증 가능한 과제 합성, 수만 개 비동기 샌드박스, 실패 궤적을 오류 분석으로 바꾸는 학습을 결합해 OSWorld 56.7%를 기록했다(같은 논문이 비교한 OpenCUA-72B는 45.0%) ✅ (Xue et al., 2026a). NorthCUA는 "Experience Flywheel → Harness → Staged Learning" 구조를 제시했다 ✅. 397B 모델이 더 큰 폐쇄 모델을 앞섰다는 보도는 △다.
- **실패에서 배우기.** UI-Voyager는 rejection fine-tuning과 group 내 분기점 self-distillation으로 4B 모델이 AndroidWorld 81.0%를 냈다고 보고했다 ✅.
- **스킬 라이브러리.** CUA-Skill(Windows 앱 스킬 베이스) ✅, SKILL.md 자동 생성 연구(읽을 수 있는 스킬은 추출되었지만 다른 과제로의 전이는 미미함) ✅. 개인용 상시 에이전트 OpenClaw가 2026년 1월에 크게 유행하면서 스킬 생태계와 그 보안 문제가 함께 부상했다 △ (TechCrunch, 2026).
- **지속학습과 drift.** ACuRL은 사람 데이터 없이 환경별 curriculum RL로 적응한다 ✅. SkillShift-Bench(EMNLP 2026)는 맥락·지각·실행 이동이 일어나면 스킬 성능이 체계적으로 떨어지며, 그중 실행 이동의 영향이 가장 크다고 보고했다 ✅. WebArena-Drift에서는 UI가 바뀐 뒤 메모리 항목의 **약 1/4이 낡은 정보로 판정**되었다 ✅ (An et al., 2026).

### 2.4 장기·전문 SW 과제와 오류 복구 (4위)

| 벤치마크 | 영역 | 최고 성능(저자 보고) |
|---|---|---|
| CADWorld | FreeCAD 200개 과제 | 17.5%(전문가 87.0%) ✅ |
| SaaS-Bench | SaaS 23종, 106개 과제 | end-to-end 완료 4% 미만 ✅ |
| Workflow-GYM | 전문 분야 장기 GUI | 30%를 약간 넘음 ✅ |
| ChainWorld | OSWorld 과제 2~4개 연쇄 | 체인 완료 최대 31% ✅ |
| OSWorld-Science | 과학 SW 146개 과제 | "여전히 어려움"(부분점수제) ✅ |
| MedUIGym | EHR 15,739개 과제 | 학습 환경 겸용 ✅ |

- **오류 복구가 독립 주제로.** RoTS/GUI-RobustEval(ICML 2026 Spotlight)은 1,216개 테스트 케이스와 80만 개 복구 궤적을 합성했다 ✅. "Latent Failure, Distant Repair"는 앞에서 생긴 오류가 컨텍스트 창 밖으로 밀려난 뒤 뒤늦게 증상으로 나타나는 **시공간 분리(spatio-temporal decoupling)**를 정식화했다 ✅. 03e의 "오류 누적" 문제를 진단과 데이터 수준에서 다루기 시작한 것이다.

### 2.5 평가 과학 (5위)

- **"Statistical Precipice".** 화면을 전혀 보지 않고 기록된 행동을 그대로 재생하는 1MB 스크립트가 정적 벤치마크에서 frontier 모델을 이겼다. 결정론적 환경에서 그 기대 성공률은 원래 에이전트의 pass@k와 같다는 것이 증명되었다. 저자들은 PRISM 설계 원칙과 Wilson 구간 + 계층 bootstrap 집계를 제안했다 ✅ (D'Oro et al., 2026).
- **포화와 채점기 결함.** AndroidWorld는 98%(PhoneBench 보고)에서 100% pass@3(Minitap)까지 도달했다 ✅. 그런데 PhoneBench가 감사한 결과 MobileWorld GUI 과제의 32%, AndroidWorld 과제의 14%가 **틀린 최종 상태를 정답으로 받아들였다** ✅ (Aijaz et al., 2026).
- **판정 규칙이 결론을 바꾼다.** judge를 "완료 가능성 예측"에서 "기록된 근거 요구"로 바꾸면 보고된 우위 대부분이 사라졌다 ✅. 에이전트의 자기 보고를 judge에게 보여주지 않으면 위험한 허위 보고를 잡아내는 재현율이 최대 43.4%p 올랐다(ICSE 2027) ✅. WebArena-Lite를 사람이 다시 검토하자 자동 채점기가 놓친 성공이 5.45~8.49%p 복구되었다 ✅.
- **과정 평가.** OSWorld-Pro는 300여 개 과제를 2,800여 개 하위 목표로 나누고 사람 주석 6.7만 개를 붙였다 ✅.

### 2.6 안전 2.0 (6위)

- **AI control의 CUA 적용.** Control OSWorld는 OSWorld 318개 과제에 81개의 해로운 부수 과제를 짝지었다. 약한 모니터도 전체 궤적을 보면 97% 재현율(위양성 3%)을 냈지만, **실행 전 단계별로 판정하면 재현율이 떨어졌다**. 모니터에게 결정적인 정보는 스크린샷이 아니라 에이전트가 출력한 텍스트였다 ✅ (Sanchez del Rio & Terekhov, 2026).
- **평범한 지시에서 생기는 해.** OS-BLIND에서는 대부분의 CUA가 공격 성공률 90%를 넘었다. Claude 4.5 Sonnet은 73.0%였고, multi-agent 구성에서는 92.7%로 올랐다. 안전 정렬은 주로 처음 몇 step에서만 작동했다 ✅ (Ding et al., 2026).
- **실행 전 가드레일과 형식적 보장.** OSGuard(행동 단위 판정 324개 + 위험 주입 과제 45개) ✅, SafePred(world model로 지연된 위험 예측) ✅, Secure-CUA(행동마다 "action transaction"을 먼저 확정) ✅, SA-CUA(dual-LLM으로 신뢰 경계 구성) ✅.
- **프라이버시와 감독.** PriMobiBench(ACM CCS 2026)는 앱 16개에서 스크린샷 기반 개인정보 유출과 프로파일링을 측정했다 ✅. 48명이 참여한 감독 전략 비교 연구는 제어권이 "너무 이르거나 늦게" 돌아오는 타이밍 불일치를 지적했다 ✅.

### 2.7 효율성 (7위)

- **서베이.** Efficient GUI Agents(EMNLP 2026 워크숍)는 관찰·메모리·행동·런타임의 네 축으로 정리하고, **verifier 비용을 정직하게 회계 처리**할 것을 미해결 과제로 꼽았다 ✅.
- **대표 기법.** 과제를 코드로 미리 컴파일(Agent JIT, ICML 2026) ✅, 반복 과제를 상태기계로 컴파일해 8.5~13배 가속(PreAct) ✅, 과거 스크린샷의 중복 패치 제거(ReVision) ✅, ViT 임베딩 캐시와 토큰 pruning ✅, 비가역성을 고려한 speculative 실행(HybridSpec-CUA) ✅, 약한 모델에서 강한 모델로의 불확실성 기반 escalation(LEASH) ✅, 모바일 NPU 전용 설계 ✅.
- **사람 기준 효율.** Time to Ground(ScreenSpot-Efficiency, 9,160개 과제)는 grounding의 *정확도*가 아니라 *사람 대비 소요 시간*을 측정한다 ✅.

### 2.8 사용자 모델링: 명료화·개인화·능동성 (8위)

- iPrefBench(iOS, 앱 26개, 모호한 과제 130개)에서는 행동 완료율이 최대 91.6%였지만 사용자에게 맞는 과제 성공률은 최대 47.7%였다. 특히 **사용자에게 물어야만 알 수 있는 정보를 묻지 못했다** ✅ (Ning et al., 2026).
- PhoneBench-Hard에도 모호한 요청에서 사용자에게 되묻는 과제가 들어 있다 ✅. Deep Personalization(Coco)은 1주일 사용자 연구에서 개입 타이밍 F1을 0.199에서 0.515로 높였다 ✅.
- HCI 쪽에서는 CUA UX 설계 공간 연구(IUI '26) ✅, CHI 2026 W38·W2 ✅, IUI 2026 TRUST-CUA ✅가 "예측 가능하고, 감사 가능하고, 사용자가 신뢰할 수 있는" 에이전트를 의제로 삼았다.

### 2.9 차순위 주제 요약

- **비디오·튜토리얼.** VideoAgentTrek(YouTube 영상 3.9만 개에서 상호작용 step 152만 개 추출) ✅, Watch & Learn(CVPR 2026, 궤적 5.3만 개) ✅, Video2GUI(ICML 2026, 궤적 1,200만 개) ✅, CUA-Suite(30fps 시연 약 1만 개 과제) ✅. 데이터 규모는 크지만 제목 기준 편수는 반기당 4~9편으로 정체되어 있다.
- **GUI+CLI hybrid.** 같은 목표·상태·verifier에서 GUI 에이전트가 59.1%, CLI 에이전트가 48.2%였다. CLI에 스킬을 보강하자 69.3%로 올랐다 ✅. MCP 도구를 줘도 reasoning 모델이 도구를 쓴 비율은 도구로 풀 수 있는 과제의 23.9%에 그쳤다("adoption gap") ✅.
- **Robot-use로의 확장.** ROSWorld에서는 데스크톱에서 31~39개 과제를 푼 모델이 로봇 팔로 물리 키보드·마우스를 조작하자 최대 23~28개로 줄었다 ✅. "computer-use에서 robot-use로"를 다룬 서베이도 나왔다 ✅.

---

## 3. 리뷰에 쓸 만한 연구 공백

1. **Verifier–환경 공동 설계 이론의 부재.** 환경을 얼마나 깊고 완전하게 만들어야 하는지, 합성 환경에서의 reward hacking과 sim-to-real 격차(얕은 환경은 실제 성능을 깎음)를 다루는 이론이 없다. 지금은 사례 보고 수준이다(2.1).
2. **Judge의 관대함 편향과 비용의 삼각관계.** 정확도·비용·편향을 함께 보고하는 표준이 없다. 학습용 judge의 오류가 평가용 judge에 그대로 이어지는 순환 문제(같은 계열 모델이 생성하고 판정함)도 아직 정량화되지 않았다(2.2, 2.5).
3. **메모리·스킬의 노후화와 오염.** 앱이 업데이트되면 기억의 약 1/4이 낡는다. 메모리 poisoning 공격도 있다. "언제 잊고 언제 고칠지"를 다루는 지속학습 연구는 초기 단계다(2.3).
4. **잠복 오류(latent error)의 원인 추적.** 근본 원인이 컨텍스트 밖으로 밀려난 오류를 진단하는 방법이 없다. 장기 과제 벤치마크의 낮은 성공률(17.5%, 31%, 4% 미만)이 이를 보여준다(2.4).
5. **한국어·다국어 GUI.** 수집한 1,420편 중 다국어 관련 논문은 반기당 2~3편에 그쳐 사실상 공백이다. 03e에서 확인했듯 한국어 GUI 전용 벤치마크도 없다. 국내 연구자가 기여하기 가장 쉬운 틈새다.
6. **감독의 타이밍.** 언제 묻고 언제 제어권을 넘길지에 대한 계산 모델과 사용자 연구가 아직 따로 논다(2.6, 2.8).
7. **효율과 안전의 상충.** speculative 실행과 캐시·재생은 빠르지만 비가역 행동의 위험을 키운다. 이 상충을 정식화한 연구는 한두 편에 그친다(2.7).
8. **평가 보고 표준.** 신뢰구간, pass@k와 pass^k 구분, 채점기 감사 결과의 공개가 관행으로 자리 잡지 못했다(2.5).

**리뷰 서사 제안.** "모델 → 환경 → 검증기"로 병목이 이동했다는 줄거리가 가장 근거가 탄탄하다. 2024년의 병목은 '보는 것'(grounding)이었고, 2025년은 '학습시키는 것'(RL)이었으며, 2026년은 **'무엇을 성공으로 볼 것인가'**(환경과 verifier)로 옮겨 갔다. NeurIPS 2026이 "Who Verifies the Agents?"라는 워크숍을 연 것 자체가 이 전환을 상징한다.

---

## 참고문헌 (APA 7th; 저자 4명 이상은 3명 + et al.로 축약)

### 논문(모두 arXiv 메타데이터로 확인 ✅. 학회 표기는 저자 코멘트 기준)

- Aggarwal, P., Neubig, G., & Welleck, S. (2026). *Gym-Anything: Turn any software into an agent environment* [NeurIPS 2026]. arXiv:2604.06126. https://arxiv.org/abs/2604.06126
- Aijaz, O., Ranjan, N., Tabassum, A., et al. (2026). *PhoneBench: Phone agents ace existing benchmarks but fail everyday tasks*. arXiv:2611.41383. https://arxiv.org/abs/2611.41383
- An, J., Im, S., & Hwang, S. (2026). *When knowledge goes stale: Evaluating and repairing externalized knowledge in GUI agents under environment drift*. arXiv:2612.11614. https://arxiv.org/abs/2612.11614
- Awadallah, A., Gupta, S., Lara, Y., et al. (2026). *Fara-1.5: Scalable learning environments for computer use agents*. arXiv:2606.20785. https://arxiv.org/abs/2606.20785
- Bai, B., Yuan, J., Wu, H., et al. (2026). *Efficient GUI agents: A systems survey of observation, memory, action, and runtime optimization* [EMNLP 2026 Workshop]. arXiv:2609.02309. https://arxiv.org/abs/2609.02309
- Bu, T., Liu, X., Chen, Q., et al. (2026). *Recovering policy-induced errors: Benchmarking and trajectory synthesis for robust GUI agents* [ICML 2026 Spotlight]. arXiv:2605.29447. https://arxiv.org/abs/2605.29447
- Cen, Q., Cong, T., Song, D., et al. (2026). *PriMobiBench: Characterizing visual privacy leakage in VLM-driven mobile GUI agents* [ACM CCS 2026]. arXiv:2609.13873. https://arxiv.org/abs/2609.13873
- Chen, A., Wu, Y., Zhang, J., et al. (2025). *A survey on the safety and security threats of computer-using agents: JARVIS or Ultron?* [ACL 2026]. arXiv:2505.10924. https://arxiv.org/abs/2505.10924
- Chen, B., Zhou, Z., & Li, Y. (2026). *SkillShift-Bench: Benchmarking skill learning under environment evolution for web agents* [EMNLP 2026]. arXiv:2610.33528. https://arxiv.org/abs/2610.33528
- Chen, C., Zhang, Z., Chen, Z., et al. (2026). *Comparing human oversight strategies for computer-use agents*. arXiv:2604.04918. https://arxiv.org/abs/2604.04918
- Chen, T., Li, Y., Solodko, M., et al. (2026). *CUA-Skill: Develop skills for computer using agent*. arXiv:2601.21123. https://arxiv.org/abs/2601.21123
- Chen, Y., Liao, Z., Yin, P., et al. (2026). *SafePred: A predictive guardrail for computer-using agents via world models*. arXiv:2602.01725. https://arxiv.org/abs/2602.01725
- Chen, Y., Yang, Z., Zhu, J., et al. (2026). *Multimodal embodied agents: A unified capability-centric perspective from computer-use to robot-use*. arXiv:2610.30108. https://arxiv.org/abs/2610.30108
- Cheng, R., Liang, J. T., Schoop, E., & Nichols, J. (2026). *Mapping the design space of user experience for computer use agents* [IUI '26]. arXiv:2602.07283. https://arxiv.org/abs/2602.07283
- Choudhary, S., Christodorescu, M., Hooda, A., et al. (2026). *Secure-CUA: Controlling untrusted influence in computer-use agents*. arXiv:2610.09469. https://arxiv.org/abs/2610.09469
- D'Oro, P., Silwal, S., Wong, W., et al. (2026). *Computer use at the edge of the statistical precipice*. arXiv:2605.08261. https://arxiv.org/abs/2605.08261
- Dai, D., Qi, H., Liu, L., et al. (2026). *OSWorld-Science: A benchmark of computer use agents for learning and using scientific software*. arXiv:2609.39903. https://arxiv.org/abs/2609.39903
- Dai, G., Jiang, S., Cao, T., et al. (2025). *ProRe: A proactive reward system for GUI agents via reasoner-actor collaboration* [ICLR 2026]. arXiv:2509.21823. https://arxiv.org/abs/2509.21823
- Ding, X., Zhai, S., Song, L., et al. (2026). *The blind spot of agent safety: How benign user instructions expose critical vulnerabilities in computer-use agents*. arXiv:2604.10577. https://arxiv.org/abs/2604.10577
- Dong, Z., Cai, G., Jiang, Y., & Wang, J. (2026). *Building fully on-device GUI agents with mobile NPUs*. arXiv:2611.20772. https://arxiv.org/abs/2611.20772
- Dong, Z., Liu, Y., Ma, Z., et al. (2026). *CADWorld: Computer-use benchmark for long-horizon computer-aided design*. arXiv:2609.16251. https://arxiv.org/abs/2609.16251
- Fan, S., Li, M., Ma, X., et al. (2026). *Screenshots or tools? Eliciting tool use and managing multimodal context in hybrid GUI-MCP computer-use agents*. arXiv:2608.03327. https://arxiv.org/abs/2608.03327
- Favreau, P.-L., Lo, J.-P., Guiguet, C., et al. (2026). *Do multi-agents dream of electric screens? Achieving 100% on AndroidWorld through task decomposition* [NeurIPS 2026 Agents in the Wild Workshop]. arXiv:2602.07787. https://arxiv.org/abs/2602.07787
- Gan, C., He, Z., Tsujii, Y., et al. (2026). *Auditing web agent evaluation on WebArena-Lite: Human review of outcomes and trajectories* [NeurIPS 2026 Workshop "Who Verifies the Agents?"]. arXiv:2610.01491. https://arxiv.org/abs/2610.01491
- Hu, J., Liu, J., Lai, J., et al. (2026). *Reinforcement learning in GUI agents: A survey toward digital inhabitants*. *Transactions on Machine Learning Research*. arXiv:2604.27955. https://arxiv.org/abs/2604.27955
- Hu, X., Li, H., Wang, Y., et al. (2026). *Latent failure, distant repair: Benchmarking and data synthesis for error recovery of computer-use agents in long-horizon cross-application workflows*. arXiv:2610.27645. https://arxiv.org/abs/2610.27645
- Jian, X., Nayak, S., Lin, K. Q., et al. (2026). *CUA-Suite: Massive human-annotated video demonstrations for computer-use agents*. arXiv:2603.24440. https://arxiv.org/abs/2603.24440
- Jin, S., Wang, L., & Zhang, Z. (2026). *SE-GA: Memory-augmented self-evolution for GUI agents* [ICML 2026]. arXiv:2605.16883. https://arxiv.org/abs/2605.16883
- Kerboua, I., Zadeh, F. P., Lù, X. H., et al. (2026). *WebArena-Pro: A heterogeneous, multimodal, reproducible benchmark for web agents* [NeurIPS 2026 E&D Track]. arXiv:2611.17955. https://arxiv.org/abs/2611.17955
- Li, B. (2026). *PreAct: Computer-using agents that get faster on repeated tasks*. arXiv:2606.17929. https://arxiv.org/abs/2606.17929
- Li, Z., Wu, Z., Zhao, Y., et al. (2026). *OS-Themis: A scalable critic framework for generalist GUI rewards*. arXiv:2603.19191. https://arxiv.org/abs/2603.19191
- Lin, H., Tan, X., Qin, Y., et al. (2025). *CUARewardBench: A benchmark for evaluating reward models on computer-using agent*. arXiv:2510.18596. https://arxiv.org/abs/2510.18596
- Lin, Z., Liu, F., Yang, Y., et al. (2026). *UI-Voyager: A self-evolving GUI agent learning via failed experience*. arXiv:2603.24533. https://arxiv.org/abs/2603.24533
- Lu, D., Xu, Y., Wang, J., et al. (2025). *VideoAgentTrek: Computer use pretraining from unlabeled videos*. arXiv:2510.19488. https://arxiv.org/abs/2510.19488
- Lù, X. H., Vattikonda, D., Hajimiri, S., et al. (2026). *AgentHorizon: Evaluating agentic judges for long-horizon computer-use tasks*. arXiv:2610.11050. https://arxiv.org/abs/2610.11050
- Ma, C., Liu, W., Zhang, Z., et al. (2026). *ROSWorld: When digital task competence meets physical execution*. arXiv:2611.27467. https://arxiv.org/abs/2611.27467
- Mohammadmirzaei, M., & Flanigan, J. (2026). *OSGuard: A benchmark for safety in computer-use agents*. arXiv:2606.15034. https://arxiv.org/abs/2606.15034
- Ning, Y., Cheng, R., Ghosh, S., et al. (2026). *iPrefBench: A user-centric benchmark for personalized mobile use agents*. arXiv:2610.34735. https://arxiv.org/abs/2610.34735
- Pandya, Y., Gupta, S., Harne, S., et al. (2026). *Echoverse: Deep, evolving environments for training computer-use agents at scale*. arXiv:2607.28074. https://arxiv.org/abs/2607.28074
- Qiao, Y., Liu, L., Shen, Y., et al. (2026). *MedUIGym: Evaluating and training GUI agents for clinical workflows*. arXiv:2611.30983. https://arxiv.org/abs/2611.30983
- Qin, Z., Chen, J., Man, Y., et al. (2025). *OSGym: Scalable OS infra for computer use agents*. arXiv:2511.11672. https://arxiv.org/abs/2511.11672
- Rosset, C., Sharma, P., Zhao, A., et al. (2026). *The art of building verifiers for computer use agents*. arXiv:2604.06240. https://arxiv.org/abs/2604.06240
- Sager, P. J., Meyer, B., Yan, P., et al. (2026). A comprehensive survey of agents for computer use: Foundations, challenges, and future directions. *Journal of Artificial Intelligence Research, 85*. arXiv:2501.16150. https://arxiv.org/abs/2501.16150
- Sanchez del Rio, M., & Terekhov, M. (2026). *Control OSWorld: An AI control environment for GUI computer use agents*. arXiv:2610.03818. https://arxiv.org/abs/2610.03818
- Shao, Y., Bian, S., Guo, J., et al. (2026). *Deep personalization: Continuous context observation for local proactive agents*. arXiv:2611.13457. https://arxiv.org/abs/2611.13457
- Shi, K., Li, Z., Ma, T., et al. (2026). *SaaS-Bench: Can computer-use agents leverage real-world SaaS to solve professional workflows?* arXiv:2605.15777. https://arxiv.org/abs/2605.15777
- Siu, V., Sharma, M., Song, D., et al. (2026). *ChainWorld: Composing long-horizon desktop workloads from atomic OSWorld tasks*. arXiv:2606.21654. https://arxiv.org/abs/2606.21654
- Song, C. H., Song, Y., Goyal, P., et al. (2025). *Watch and learn: Learning to use computers from online videos* [CVPR 2026]. arXiv:2510.04673. https://arxiv.org/abs/2510.04673
- Sun, Q., Cheng, K., Wang, Y., et al. (2026). *OSReward: Instituting standardized evaluation for cross-platform computer-use reward models*. arXiv:2607.28609. https://arxiv.org/abs/2607.28609
- Tong, P., Kong, Q., Li, P., et al. (2026). *MAI-Gym: An open all-in-one platform for GUI agent evaluation and RL training across mobile and computer environments*. arXiv:2610.20939. https://arxiv.org/abs/2610.20939
- Wang, B., Lu, D., Wang, J., et al. (2026a). *CUA-Gym: Scaling verifiable training environments and tasks for computer-use agents*. arXiv:2605.25624. https://arxiv.org/abs/2605.25624
- Wang, J., Wang, T., Lou, X., et al. (2026b). *How complete must an environment be to train a capable GUI agent?* arXiv:2611.23946. https://arxiv.org/abs/2611.23946
- Wang, Q., Oh, C., Yang, Y., et al. (2026). *LEASH: Uncertainty-aware weak-to-strong escalation and oversight for computer-use agents*. arXiv:2610.22280. https://arxiv.org/abs/2610.22280
- Wang, Z., Li, W., Xue, F., & Zhu, J. (2026). *Same executions, different gaps: Judgment rules in web-agent evaluation*. arXiv:2611.30190. https://arxiv.org/abs/2611.30190
- Wang, Z., Lu, Y., Zhang, Z., et al. (2026c). *VeriCUA: Learning proactive verification for reliable GUI agent rewards*. arXiv:2610.26469. https://arxiv.org/abs/2610.26469
- Wang, Z., Zhang, S., Zhang, Y., et al. (2026). *OSWorld-Pro: Process-based evaluation for computer use agents*. arXiv:2609.24890. https://arxiv.org/abs/2609.24890
- Winston, C., Wang, R. Y., Mirhoseini, A., & Kozyrakis, C. (2026). *Agent JIT compilation for latency-optimizing web agent planning and scheduling* [ICML 2026]. arXiv:2605.21470. https://arxiv.org/abs/2605.21470
- Xiong, W., Gu, S., Ye, B., et al. (2026). *Video2GUI: Synthesizing large-scale interaction trajectories for generalized GUI agent pretraining* [ICML 2026]. arXiv:2605.14747. https://arxiv.org/abs/2605.14747
- Xue, T., Liao, Z., Shi, T., et al. (2026b). *Autonomous continual learning for environment adaptation of computer-use agents*. arXiv:2602.10356. https://arxiv.org/abs/2602.10356
- Xue, T., Peng, C., Huang, M., et al. (2026a). *EvoCUA: Evolving computer use agents via learning from scalable synthetic experience*. arXiv:2601.15876. https://arxiv.org/abs/2601.15876
- Zhang, C., Li, B., Guo, P., et al. (2026). *NorthCUA technical report: Turbocharging computer-use agents through experience at scale*. arXiv:2611.02102. https://arxiv.org/abs/2611.02102
- Zhang, Y., Tang, S., Li, Z., et al. (2026). *WebArbiter: A principle-guided reasoning process reward model for web agents* [ICLR 2026]. arXiv:2601.21872. https://arxiv.org/abs/2601.21872
- Zhang, Z., Wang, Z., Zhang, X., et al. (2026). *InfiniteWeb: Scalable web environment synthesis for GUI agent training* [ACL 2026]. arXiv:2601.04126. https://arxiv.org/abs/2601.04126
- Zhou, L., Zhang, X., Tang, Z., et al. (2026). *HybridSpec-CUA: Accelerating long-horizon computer-use agents with hybrid interfaces via irreversibility-aware speculation*. arXiv:2612.00870. https://arxiv.org/abs/2612.00870
- Zhou, X., Zhang, S., Zhao, Y., et al. (2026). *GUI vs. CLI: Execution bottlenecks in screen-only and skill-mediated computer-use agents*. arXiv:2606.24551. https://arxiv.org/abs/2606.24551
- Zhu, L., Ding, J., Zhang, J., et al. (2026). *Workflow-GYM: Towards long-horizon evaluation of computer-use agentic tasks in real-world professional fields*. arXiv:2606.11042. https://arxiv.org/abs/2606.11042
- Zhu, Y., Yu, S., Li, Z., & Chen, Z. (2026). *Who verifies the agent's success claim? Self-report leakage in GUI-agent completion judging* [ICSE 2027]. arXiv:2610.29609. https://arxiv.org/abs/2610.29609

### 학회·워크숍·산업 자료

- Barber, D., Precup, D., Nica, A., et al. (2025). *Workshop on computer use agents* [ICML 2025 Workshop] ✅. https://icml.cc/virtual/2025/workshop/39960
- Beirami, A., Cemri, M., Hong, Z.-W., et al. (2026). *Who verifies the agents? Toward reliable agent development* [NeurIPS 2026 Workshop] ✅. https://neurips.cc/virtual/2026/workshop/137488
- ICLR. (2026). *ICLR 2026 workshops* (Agents in the Wild; MemAgents; Lifelong Agents; AI with Recursive Self-Improvement; VerifAI-2) ✅. https://iclr.cc/virtual/2026/events/workshop
- ICML. (2026). *ICML 2026 workshops* (Second Workshop on Agents in the Wild; Failure Modes in Agentic AI; SCALE) ✅. https://icml.cc/virtual/2026/events/workshop
- NeurIPS. (2026). *NeurIPS 2026 workshops* (Third Workshop on Agents in the Wild; AgenticOS; Agentic AI Benchmark and Application for Enterprise Tasks; On-Device Intelligence; Can We Trust AI Evaluation?) ✅. https://neurips.cc/virtual/2026/events/workshop
- CHI 2026. (2026). *Accepted workshops* (W2 Agentic Automation Experiences; W38 Human-AI-UI Interactions Across Modalities) ✅. https://chi2026.acm.org/workshops/accepted/
- Shlomov, S., Li, T. J.-J., Wang, Z., Deng, X., Yaeli, A., & Brafman, R. (2026). *TRUST-CUA: Trustworthy computer-using generalist agents for intelligent user interfaces* [IUI 2026 Workshop] ✅. https://research.ibm.com/publications/trust-cua-trustworthy-computer-using-generalist-agents-for-intelligent-user-interfaces
- ECVA. (2026). *ECCV 2026 workshops* (Multimodal Digital Agents) △. https://eccv.ecva.net/Conferences/2026/Workshops
- Microsoft Research. (2026). *Fara1.5: A family of frontier computer use agent models* △(검색 요약으로만 확인). https://www.microsoft.com/en-us/research/articles/fara1-5-computer-use-agent
- TechCrunch. (2026, January 30). *OpenClaw's AI assistants are now building their own social network* △. https://techcrunch.com/2026/01/30/openclaws-ai-assistants-are-now-building-their-own-social-network

---

### 검증 메모
- arXiv 계량 스크립트는 scratchpad에만 두었다(재현이 필요하면 질의 문자열은 0절 참조). 2026H2는 12월 9일까지 집계한 값이다.
- "NeurIPS 2026, Paris — Workshop: SLMs for Agentic Systems"라는 arXiv 코멘트(2612.01720, 2612.02758)가 있다. 하지만 NeurIPS 2026 공식 워크숍 목록에서는 이 이름을 찾지 못했다 → **[unverified]**(위성 행사일 가능성).
- NorthCUA의 OSWorld-Verified 순위 보도, Fara1.5-27B의 "Online-Mind2Web 90% 이상" 주장은 △다.
