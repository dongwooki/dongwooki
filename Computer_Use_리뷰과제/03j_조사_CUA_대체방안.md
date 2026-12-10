# CUA의 대체 방안: 목적별 비교와 "CUA가 꼭 필요한 경우" 판단

> 작성 기준일: 2026-12-10. 세 가지 목적에 대해 **CUA 말고 무엇으로 할 수 있는지**, 그리고 그 대안이 CUA보다 나은지 못한지를 정리했다.
> - **(A) 사용자 대리 웹 서비스 이용**: 쇼핑, 예약 등. 피클, Meta Muse, OpenAI dots. 네이버·쿠팡·아마존의 차단(03f 참조).
> - **(B) 전문가 암묵지의 형식지화**: 작업 화면 관찰 + "왜?" 질문 → SOP. 산업통상부 '제조 암묵지 기반 AI 모델 개발 사업'(03h 참조).
> - **(C) 일반 엔터프라이즈·레거시 SW 자동화.**
>
> **표기**(README와 같음): ✅ 1차 출처(논문 원문·초록, 공식 발표·문서)에서 직접 확인 · △ 2차 출처(언론, 검색 요약, 업체 자체 주장)에만 근거 · **[unverified]** 확인하지 못함.
> arXiv 수치는 대부분 동료 심사 전 preprint의 저자 주장이다. 03a~03i에서 이미 확인한 사실은 "(03x 참조)"로 표시하고 재검증하지 않았다.

---

## 0. 한 문단 요약

세 목적 모두에서 **"API·프로토콜·구조화 데이터가 있으면 그쪽이 정확도, 비용, 지연, 법적 수용성에서 우세하다"**는 증거가 일관된다. WebArena에서 API 에이전트(29.2%)는 화면 탐색 에이전트(14.8%)의 약 2배였고, 둘을 섞은 하이브리드가 38.9%로 가장 높았다 ✅. 그러나 **API가 없는 곳(레거시, 협약 없는 사이트, 사람의 화면 작업 자체가 관찰 대상인 경우)**에서는 CUA가 유일한 범용 수단이다. 따라서 현실적 결론은 "CUA냐 대안이냐"가 아니라 **"API 우선, GUI는 대체 경로(fallback)"**라는 하이브리드다. 목적 B는 사정이 다르다. 제조 암묵지의 상당 부분은 **화면이 아니라 몸과 감각**(가압력, 소리, 손동작)에 있으므로 CUA의 적용 범위 자체가 좁다. 화면 기반 업무(MES·CAD·HMI 조작)에 한해 CUA가 **"관찰 + 질문 타이밍 결정기"**로서 기존 인터뷰·인지과업분석을 보완하는 역할이 적절하다.

---

## 1. 비교 축

| 축 | 질문 |
|---|---|
| 정확도·신뢰성 | 같은 과제를 얼마나 자주, 얼마나 일관되게 성공하나 |
| 비용·지연 | 과제당 추론 비용, 소요 시간, step 수 |
| 커버리지 | API나 사전 협약 없이도 작동하나 |
| UI 변화 강건성 | 화면 개편·버전업 시 깨지나 |
| 보안·프라이버시 | 자격증명·화면 내용이 모델이나 제3자에 노출되나, prompt injection 표면 |
| 법적·플랫폼 수용 | 이용약관·플랫폼 정책상 허용되나 |
| 성숙도 | 상용 표준·제품이 있나, 연구 단계인가 |
| 근거 | 정량 비교가 있나 |

---

## 2. 목적 (A): 사용자 대리 웹 서비스 이용

### 2.1 대안별 근거

**① 공식 API·MCP 서버.** 서비스가 공개한 API나 MCP 서버를 에이전트가 호출한다. 가장 정확하고 저렴하지만, 국내 대형 커머스(네이버, 쿠팡)는 소비자 대리 주문용 공개 API를 제공하지 않는다 [unverified: 파트너 전용 API 존재 여부는 확인 못 함].

**② 에이전트 커머스 프로토콜.** 2025~2026년에 표준이 쏟아졌다.
- **ACP**(OpenAI·Stripe, 2025-09-29): ChatGPT Instant Checkout, Shared Payment Token으로 카드 정보를 노출하지 않고 결제 ✅ (03e 참조).
- **AP2**(Google, 2025-09-16): 서명된 Intent/Cart Mandate로 권한·진정성·책임 문제를 다룸 ✅ (03e 참조).
- **UCP**(Universal Commerce Protocol, Google, 2026-01-11): 상점이 `/.well-known/ucp`에 JSON 매니페스트로 기능·엔드포인트·결제수단을 공개하면, 에이전트가 이를 읽고 REST 또는 MCP 바인딩으로 checkout 세션을 만든다. Shopify, Etsy, Wayfair, Target, Walmart와 공동 개발했고 Visa, Mastercard, Stripe, Adyen 등 20여 곳이 지지한다. AP2와 호환된다 ✅ (Handa & Gupta, 2026). 화면을 보지 않는 **순수 API 방식**이다.
- **Visa Trusted Agent Protocol**(2025-10-14): Cloudflare와 공동 개발. HTTP Message Signature 위에 에이전트 의도, 소비자 식별 정보, 선택적 결제 정보를 실어 상점이 "신뢰할 수 있는 에이전트"와 악성 봇을 구분하게 한다 ✅ (Visa, 2025).
- **Mastercard Agent Pay**(2025-09 발표): Agent Toolkit, Insight Tokens, 미국 카드 소지자 전원 활성화 후 글로벌 확대 계획 ✅ (Mastercard, 2025).

  주목할 점: Visa TAP은 **브라우저 에이전트(CUA 포함)가 화면을 조작하더라도 서명으로 신원을 밝히는 방식**이어서 CUA를 대체한다기보다 **CUA를 "허가받은 CUA"로 바꾸는** 수단이다. Web Bot Auth(IETF 초안)와 같은 계열이다(03f 참조).

**③ 플랫폼 제휴.** OpenAI dots(2026-09-29 발표)는 4,000개 이상의 앱 연동과 **자체 브라우저 조작을 함께** 쓰는 하이브리드다. 저장된 비밀번호는 모델에 노출하지 않고, 계정 관련 작업은 자동 검토 후 "진행/승인 필요/사용자 직접" 중 하나로 분류한다 ✅ (OpenAI, 2026). 한국에서는 2026-12-03 올리브영, 무신사, NOL, G마켓, 컬리, 요기요, 교보문고, 하나투어 8개사와 연동했고, G마켓·요기요는 결제 절차까지 지원한다 △ (바이라인네트워크, 2026). G마켓은 "사전 승인된 AI 에이전트에 한해 협의된 범위 내 접근 허용"이라고 밝혔다 △. 즉 **같은 브라우저 조작이라도 협약이 있으면 허용, 없으면(피클) 차단**되는 구도다.

**④ DOM·접근성 트리 기반 브라우저 에이전트.** 픽셀이 아니라 페이지 구조를 읽는다.
- **Playwright MCP**: "구조화된 accessibility snapshot으로 웹 페이지와 상호작용하며, 스크린샷이나 시각 모델이 필요 없다". 스크린샷은 접근성 트리에 노출되지 않는 요소를 위한 예외 수단이다 ✅ (Microsoft, n.d.).
- **Stagehand**: Playwright 코드와 자연어 `act/observe/extract`를 섞는다. `observe()`가 실제 selector를 돌려주므로 "자격증명이 모델에 닿지 않는다", 사이트가 바뀌면 행동을 "self-heal"하고, 반복 호출은 캐시로 토큰을 쓰지 않는다고 주장 △ (업체 README).
- **browser-use**: WebVoyager 586개 과제에서 89.1% 보고(2024-12-15) △ (업체 자체 보고. WebVoyager는 iframe·Shadow DOM이 적은 쉬운 벤치마크라고 스스로 밝힘).

**⑤ 하이브리드(API 우선, 브라우저 fallback).** 아래 정량 비교가 가장 강한 근거다.

### 2.2 정량 비교: "API vs 화면" (WebArena)

Song et al.(2024/2025)의 *Beyond Browsing*은 같은 WebArena 과제를 세 방식으로 풀었다 ✅.

| 에이전트 | GitLab | Map | Shopping | Shopping Admin | Reddit | Multi-site | **전체** |
|---|---|---|---|---|---|---|---|
| 브라우징만 | 12.8 | 20.2 | 10.2 | 22.0 | 10.4 | 10.4 | **14.8** |
| API만 | 43.9 | 45.4 | 25.1 | 20.3 | 18.9 | 8.3 | **29.2** |
| 하이브리드 | 44.4 | 45.9 | 25.7 | 41.2 | 51.9 | 16.7 | **38.9** |

읽는 법: (i) API가 잘 갖춰진 GitLab·Map에서는 API가 3배 이상 낫다. (ii) **API가 빈약한 Shopping Admin에서는 API만 쓰면 브라우징보다 못하다**(20.3 < 22.0). (iii) 하이브리드는 거의 모든 사이트에서 최고다. 즉 API 커버리지가 성능을 좌우하고, 빈 곳은 화면 조작이 메운다. 단, 2024년 GPT-4o 시기의 결과이고 Reddit API는 저자가 만든 모사 API다.

### 2.3 비교표 (A)

| 방식 | 정확도 | 비용·지연 | 커버리지(API 없이) | UI 변화 강건성 | 보안·프라이버시 | 법적·플랫폼 수용 | 성숙도 |
|---|---|---|---|---|---|---|---|
| **CUA(픽셀)** — 피클, Muse | 중. WebArena류에서 API·하이브리드보다 낮음 ✅ | 높음. 사람보다 수 배 많은 step, 지연의 75~94%가 계획·반성 호출 ✅ | **최고**. 사람이 쓰는 모든 사이트 | 중. 외형 변화엔 강하나 학습된 메모리가 낡음(UI 변경 후 메모리 약 1/4 낡음, 03i) ✅ | 낮음. 화면 전체·자격증명 노출, 화면 속 prompt injection | **낮음**. 네이버 로그인 차단, 쿠팡 사전 서면 승인 요구, 아마존 약관 차단 △ | 상용 초기 |
| **공식 API·MCP** | 높음 ✅ | 낮음 | 낮음. 제공처만 | 높음(버전 관리), 단 폐기 위험 | 높음. 범위 지정 토큰 | 높음 | 높음(MCP 1만+ 서버, 03e) |
| **커머스 프로토콜**(ACP, AP2, UCP) | 높음(구조화 checkout) | 낮음 | 낮음. 참여 상점만(UCP는 현재 미국 중심) ✅ | 높음 | 높음. 결제 토큰·mandate로 카드 정보 비노출 ✅ | **높음**. 플랫폼이 설계 | 2025~26 확산 중. 한국 대형몰 참여 [unverified] |
| **에이전트 신원 증명**(Visa TAP, Web Bot Auth) | CUA와 동일(실행 방식 불변) | CUA와 동일 | 서명을 받아 주는 사이트 | CUA와 동일 | 중. 신원은 밝히나 화면 노출은 그대로 | 중~높음. "정체 공개" 요구 충족 | 초안·초기 도입 ✅ |
| **플랫폼 제휴**(dots × 8개사) | 높음(협의 범위 내) | 중 | 낮음. 제휴처만 | 높음(협의) | 중~높음. 비밀번호 비노출 설계 ✅ | **높음** △ | 상용(2026-12) |
| **DOM·a11y 브라우저 에이전트** | 중~높음. 업체 보고 WebVoyager 89% △ | 중. 텍스트 트리가 스크린샷보다 싸다는 것이 통상 주장 [정량 미확인] | 높음(웹 한정) | 중. selector 의존이나 self-heal 주장 △ | 중. selector만 모델에 전달 가능 | CUA와 동일하게 낮음(차단 대상은 방식이 아니라 무허가 접근) | 오픈소스 성숙 |
| **하이브리드** | **최고**(38.9% vs 14.8%) ✅ | 중 | 높음 | 중~높음 | 중 | 경로별로 다름 | 연구→제품(dots) |

**(A) 결론.** 정확도·비용만 보면 대안이 명백히 우세하다. 그러나 결정적 축은 **법적·플랫폼 수용**이다. 2026년 12월 한국의 상황은 "무허가 화면 조작은 차단, 허가된 통로(제휴, 프로토콜, 서명)만 허용"으로 정리된다(03f). 이때 CUA의 역할은 (i) **프로토콜에 참여하지 않은 롱테일 사이트**, (ii) **제휴·서명된 경로 위의 실행 엔진**(dots처럼)으로 축소된다. 차단의 대상은 기술이 아니라 **"누가, 무슨 권한으로"**라는 점이 핵심이다.

---

## 3. 목적 (C): 엔터프라이즈·레거시 소프트웨어 자동화

### 3.1 대안별 근거

- **전통 RPA**(UiPath, Power Automate 등): 규칙 기반 스크립트로 UI를 조작. Wornow et al.(2024)은 병원과 대형 B2B 기업 사례에서 RPA 도입 장벽을 **구축 12~18개월, 초기 실행 정확도 약 60%, 유지보수에 정규직 여러 명**으로 정리했다 ✅. 같은 논문의 ECLAIR(멀티모달 FM 기반)는 워크플로 이해 93%였지만 **end-to-end 완료는 40%**였다 ✅. "RPA는 깨지기 쉽고, FM 기반은 유연하지만 덜 정확하다"는 대비를 보여 준다.
- **API·iPaaS·MCP**: 앱의 네이티브 API를 쓰는 방식. AXIS(Lu et al., 2024/2025)는 Word에서 **API 우선 에이전트가 과제 완료 시간을 65~70%, 인지 부하를 38~53% 줄이고 정확도 97~98%(사람 대비)를 유지**했다고 보고했다 ✅.
- **코드·CLI 에이전트**: 파일·데이터 처리는 GUI 대신 Python/Bash로. CoAct-1(Orchestrator + GUI Operator + Programmer)은 OSWorld 60.76%, 평균 10.15 step ✅ (03b 참조). 다만 Computer Agent Arena에서는 비기술 과제에서 code tool을 잘못 써서 순위가 밀렸다는 2차 보고가 있다 △ (03e 참조).
- **데스크톱 접근성 API(UIA) + 비전 하이브리드**: UFO2는 Windows UIA 메타데이터와 비전 파싱을 섞고 앱 네이티브 API를 GUI와 같은 행동 계층에 넣었다 ✅.
- **API-GUI 통합 학습**: ComputerRL은 "API-GUI paradigm"으로 프로그램 API 호출과 GUI 조작을 통합해 학습했고, AutoGLM-OS-9B가 OSWorld 48.9%를 보고했다 ✅ (Lai et al., 2025).
- **MCP 도구 부착**: OSWorld-MCP에서 MCP tool은 o3 성공률을 8.3%→20.4%로 올렸지만 가장 강한 모델도 tool 호출률이 36.3%에 그쳤다 ✅ (03e 참조). **"API가 있어도 언제 쓸지 고르는 능력"**이 새 병목이다.

### 3.2 정량 비교 모음 (C)

| 연구 | 비교 | 결과 | 표기 |
|---|---|---|---|
| UFO2 (Zhang et al., 2025) | GUI만 vs GUI+API, OSWorld 오피스 과제 27개 | GPT-4o 16.3→22.4%, o1 16.3→24.5%. 평균 step: o1 16.0→6.6(**58.5% 감소**) | ✅(HTML 본문, 표 일부 깨짐. 인용 전 PDF 확인 권장) |
| UFO2 vs Operator | WAA / OSWorld-W 성공률 | Operator 20.8/14.3% vs UFO2(GPT-4o) 27.9/28.6% | ✅ |
| AXIS (Lu et al.) | API 우선 vs UI 조작(Word) | 시간 −65~70%, 인지 부하 −38~53% | ✅ |
| Beyond Browsing | 브라우징 / API / 하이브리드 | 14.8 / 29.2 / 38.9% | ✅ |
| OSWorld-MCP | MCP tool 유무 | o3 8.3→20.4%, tool 호출률 최대 36.3% | ✅(03e) |
| OSWorld-Human | CUA vs 사람 최소 경로 | 1.4~2.7배 많은 step(v1). MLSys 2026판은 2.7~4.3배로 보고 △. 지연의 75~94%가 계획·반성 | ✅(v1) / △ |
| ECLAIR | RPA 현황 vs FM | RPA 구축 12~18개월·정확도 약 60%. FM end-to-end 40% | ✅ |

### 3.3 비교표 (C)

| 방식 | 정확도 | 비용·지연 | 커버리지 | UI 변화 강건성 | 보안·프라이버시 | 조직 수용 | 성숙도 |
|---|---|---|---|---|---|---|---|
| **CUA** | 중. 장기·전문 SW에서 10~30%대(03i) ✅ | 높음 | **최고**(터미널 에뮬레이터, Citrix, 사내 레거시 포함) | 중 | 낮음. 화면 전체를 외부 모델에 전송 | 중. 감사·책임 체계 미정 | 초기 |
| **RPA** | 정해진 경로에선 높음, 예외에 취약(초기 약 60% 사례) ✅ | 실행은 저렴, **구축·유지보수 비쌈** ✅ | 높음 | **낮음**(selector·좌표 고정) | 높음(사내 실행, 감사 로그) | **높음**(기존 거버넌스) | 성숙 |
| **API·iPaaS·MCP** | 높음 ✅ | 낮음 | 낮음(API 있는 앱만) | 높음 | 높음 | 높음 | 성숙 |
| **코드·CLI 에이전트** | 데이터·파일 과제에서 높음 ✅ | 낮음(step 수 적음) | 중(파일·DB·CLI 접근 필요) | 높음 | 중(코드 실행 샌드박스 필요) | 중 | 빠르게 성숙 |
| **UIA·a11y + 비전 하이브리드**(UFO2) | 중~높음 ✅ | 중 | 높음(Windows) | 중~높음 | 중 | 중 | 연구·오픈소스 |
| **API 우선 + GUI fallback** | **최고** ✅ | 중 | 높음 | 높음 | 중 | 중 | 연구→제품 |

**(C) 결론.** 엔터프라이즈에서 CUA의 경쟁 상대는 사실상 **RPA**다. RPA는 결정론적이고 감사 가능하지만 깨지기 쉽고, CUA는 유연하지만 느리고 덜 정확하다. 따라서 실무 설계는 "**API/MCP → 코드 → RPA 스크립트 → CUA**" 순의 계층형이 합리적이다. CUA는 (i) API가 없는 레거시, (ii) RPA 스크립트가 깨졌을 때의 **자가 복구·예외 처리**, (iii) 사람의 시연을 보고 **RPA·API 스크립트를 생성**하는 저작 도구로 가치가 크다.

---

## 4. 목적 (B): 전문가 암묵지의 형식지화

### 4.1 먼저 구분할 것: 암묵지가 "어디에" 있나

| 유형 | 예 | CUA 적합성 |
|---|---|---|
| **화면 기반 인지 작업** | MES·SCADA·HMI 화면을 보고 파라미터 조정, CAD 설계 판단, 품질 데이터 판독, ERP 예외 처리 | **높음**. 행동이 화면에 남음 |
| **신체·감각 기반 작업** | 용접 비드 소리, 연삭 압력, 금형 손 감각, 냄새·색으로 소성 판단 | **거의 없음**. 화면에 흔적이 없음 |
| **판단 근거(why)** | "이 알람은 무시해도 된다고 본 이유", 예외 상황 휴리스틱 | 어떤 관찰 수단도 직접 못 봄. **질문으로만** 꺼낼 수 있음 |

산업통상부 사업의 실제 과제들은 영상·센서·가압력·스켈레톤·문서 중심이고 **화면 관찰이나 CUA를 쓰는 과제는 확인되지 않았다**(03h 참조). 즉 정부 사업의 주 대상은 두 번째 유형이고, CUA의 본래 영역은 첫 번째 유형이다.

### 4.2 대안별 근거

- **구조화 인터뷰·인지과업분석(CTA).** Critical Decision Method(Klein et al., 1989)는 실제 사건을 회상시키며 결정적 단서를 탐침 질문으로 캐낸다 ✅ (03g1 참조). 가장 오래 검증된 "why" 추출 방법이지만 숙련 면담자와 시간이 많이 든다. Rank et al.(2025)의 문헌 리뷰도 전통적 암묵지 도출이 "시간과 인력 자원을 크게 요구한다"고 정리하고, LLM 대화형 에이전트에 대한 **작업자 수용성**을 핵심 과제로 꼽았다 ✅.
- **사고발화(think-aloud).** 동시적 발화는 조건이 맞으면 유효한 데이터다(Ericsson & Simon, 1980). 녹화를 보여 주며 하는 회고적 발화는 시선추적과 비교해 타당성이 검증되었다(Guan et al., 2006) ✅ (03g1 참조). **녹화가 회상의 단서**라는 점에서 CUA의 화면 기록과 자연스럽게 결합된다.
- **LLM이 진행하는 인터뷰.** Wuttke et al.(2024/2025)은 사전등록 무작위 실험에서 AI 인터뷰어가 "전통 방식과 비교할 만한" 데이터를 만든다고 보고했다 ✅. Guven et al.(2026, N=41, 로컬 7B 모델)은 AI가 인터뷰당 질문을 2배 이상, 응답 텍스트를 약 65% 더 이끌어냈지만, 질문을 건너뛴 응답자는 AI 조건에서만 나왔고 구체성 차이는 검출되지 않았다 ✅. 제조 분야 CLAICA 시스템은 전문가 평가는 긍정적이었으나 요약의 완전성 부족과 간헐적 환각이 있었다는 2차 보고가 있다 △. 정리하면 **규모와 일관성은 AI, 깊이와 탐침은 숙련 면담자**가 우세하다.
- **"행동을 본 LLM"이 전문가 본인보다 낫다는 결과.** Cho et al.(2026)은 **전문가의 행동을 포함해** LLM이 외재화한 지식이 의사결정 품질을 높이고 전문가-초보 격차를 줄였으며, **전문가가 직접 말로 설명한 지식보다 나았다**고 보고했다 ✅(초록 기준, 수치 미확인). 이는 "인터뷰만으로는 부족하고 **관찰(행동 데이터)**이 필요하다"는 CUA 기반 접근의 논거가 된다. 동시에 인터뷰의 대안이 아니라 **보완**이라는 근거이기도 하다.
- **프로세스 마이닝(시스템 이벤트 로그).** MES·ERP 로그에서 실제 프로세스를 복원한다. 구조화된 프로세스엔 강하지만 비구조적 "스파게티" 프로세스엔 일부 기법만 통하고, 우회 작업(workaround)은 일부만 탐지된다 ✅ (03g1 참조). **what은 잘 잡지만 why는 못 잡는다.**
- **태스크 마이닝(데스크톱 활동 로그).** UiPath·Celonis가 클릭·키 입력·(선택적) 스크린샷을 수집해 **자동화 후보**를 찾는다. 일관되지 않은 작업은 쪼개지고, 단일 화면 작업은 후보로 식별되지 않는다는 한계를 문서가 직접 밝힌다 ✅ (03g1 참조). VLM 없이 로그 통계만 쓰므로 싸고 개인정보 통제 장치(동의, 가림, 소규모 그룹 접근 제한)가 갖춰져 있다.
- **1인칭 영상 + VLM.** Ego-Exo4D(CVPR 2024)는 참가자 740명, 1,286시간의 숙련 활동 영상과 숙련도 추정 벤치마크를 제공한다 ✅. 그러나 CVPR 2025 챌린지에서 4단계 숙련도 분류 top-1 정확도는 기준선 43%, 1위 53% 수준이었다 ✅ (Tanoue et al., 2025 보고서에 실린 리더보드). 산업 특화 IndEgo(NeurIPS 2025 D&B)는 1인칭 197시간, 시선·내레이션·손 포즈를 포함하며, 최신 멀티모달 모델에게도 "도전적"이라고 보고했다 ✅. IndustReal(WACV 2024)은 조립 절차 오류 인식 데이터셋이다 ✅(서지). **신체 작업의 what/how를 대규모로 포착할 유력한 수단이지만, 아직 정확도가 낮다.**
- **센서·IoT + ML, 디지털 트윈.** 설비 로그·힘·진동 센서에서 숙련자의 파라미터 조정 패턴을 학습한다. 산업통상부 과제의 주류다(03h). 연삭 작업을 웨어러블·공구 센서로 인식해 실험실 소규모 데이터에서 99%를 보고한 KIT 연구 △ 등이 있다. **감각 기반 암묵지에 가장 직접적**이지만 "왜 그렇게 조정했나"는 별도 질문이 필요하다.
- **시선추적.** Yasue & Sawaragi(2024)는 후판 가공 다중작업에서 **시선 데이터와 인터뷰를 결합**해 숙련 작업자의 주의 관리 전략(암묵지)을 FRAM으로 분석했다 ✅(서지) / △(방법 요약). 화면 기반 감시 작업(관제실, HMI)에서 "무엇을 보고 판단하나"를 포착하는 데 CUA 스크린샷보다 정밀하다. 장비와 보정이 필요하다.
- **문서 기반 지식그래프·RAG.** 작업일지, 정비 보고서(work order), 인수인계 메모에서 KG를 만든다. SAP PM 작업지시로 검증된 정비 온톨로지를 만들어 MCP로 에이전트에 공개한 연구(Plant Memory, 2026) △, 결정론적 그래프 질의가 99% 정확도를 냈다는 산업 자산 KG 연구 △ 등이 있다. 이미 **명시화된 지식의 구조화**이므로 진짜 암묵지 포착은 아니지만 비용 대비 효과가 크다.
- **AR/VR 절차 캡처.** 전문가 시연을 녹화해 AR 작업 지시를 자동 생성하는 연구(ProcessAR, DIS 2021 등)가 있으나 대부분 2016~2021년 연구이고 2023년 이후 대표 연구는 이번 검색에서 확인하지 못했다 △ [2023–2026 근거 부족].
- **모방학습·시연 학습(LfD).** UMI(Chi et al., 2024)는 손에 드는 그리퍼로 사람의 시연을 현장에서 저비용으로 수집하고 정책을 여러 로봇에 이식한다 ✅. 암묵지를 **명시적 SOP로 바꾸는 대신 로봇 정책에 직접 담는** 경로다. 산업통상부 후속 사업의 '가상명장 로봇'과 맞닿는다(03h). 단 결과물이 사람이 읽을 수 있는 형식지가 아니다.
- **회의·음성 전사.** 인수인계·작업 중 대화를 전사해 KG·RAG 입력으로 쓴다. 저렴하고 성숙했지만 말로 표현된 것만 잡는다.

### 4.3 비교표 (B)

포착 대상: **W**=무엇을(what), **H**=어떻게(how), **Y**=왜(why).

| 방식 | 포착 | 화면/물리 | 정확도·신뢰성 | 비용·확장성 | 프라이버시·수용성 | 성숙도 | 근거 |
|---|---|---|---|---|---|---|---|
| **CUA 관찰 + "왜" 질문** | W·H(화면), Y(질문 시) | **화면 전용** | 행동 기록은 정확, 의도 추론은 [미검증] | 중. VLM 추론 비용 | **낮음**. 화면 전체 기록, 감시 우려 | 연구 아이디어 | 직접 근거 없음. Cho et al.(2026)이 간접 지지 ✅ |
| 구조화 인터뷰·CDM | **Y** 최강, W·H 회상 | 둘 다 | 높음(숙련 면담자) | **낮음**(사람 시간) | 높음 | 성숙(1989~) | ✅ |
| 사고발화(동시·회고) | Y·H | 둘 다 | 중~높음(반응성 편향) | 낮음 | 중 | 성숙 | ✅ |
| LLM 인터뷰어 | Y | 둘 다 | 중. 규모·일관성↑, 깊이↓ | **높음** | 중(수용성 과제) | 초기 | ✅ |
| 프로세스 마이닝 | W(흐름) | 화면 기반 시스템 | 높음(구조적 공정) | 높음 | 중 | 성숙 | ✅ |
| 태스크 마이닝 | W·H(클릭 수준) | 화면 | 중(쪼개짐 문제) | 높음 | 중(동의·가림 장치) ✅ | 상용 | ✅ |
| 1인칭 영상 + VLM | W·H | **물리** | **낮음**(숙련도 4분류 43~53%) ✅ | 중 | 낮음(얼굴·동료 노출) | 연구 | ✅ |
| 센서·IoT + ML, 디지털 트윈 | H(정량 파라미터) | **물리** | 과제별 상이 | 중~높음 | 높음(사람 식별 정보 적음) | 산업 적용 중 | △ |
| 시선추적 | W(주의) | 화면·감시 작업 | 높음(보정 시) | 낮음(장비) | 중 | 연구·HCI 성숙 | ✅/△ |
| 문서 KG·RAG | 명시지 구조화 | 무관 | 중~높음 | **높음** | 높음 | 상용 | △ |
| AR/VR 절차 캡처 | H | 물리 | 중 | 낮음(저작 비용) | 중 | 2021 이전 연구 위주 | △ |
| 모방학습(LfD) | H(정책으로) | 물리 | 과제별 | 중 | 높음 | 연구→산업 | ✅ |
| 음성·회의 전사 | 말해진 Y | 둘 다 | 높음(전사), 내용은 부분적 | 높음 | 중 | 성숙 | — |

**(B) 결론.** 어떤 단일 수단도 W·H·Y를 모두 잡지 못한다. 문헌의 일관된 그림은 **"관찰로 W·H를 잡고, 관찰 기록을 단서로 Y를 질문한다"**(stimulated recall + CDM)이다. CUA의 고유 기여는 화면 업무에서 이 조합을 **자동화**하는 것이다. 즉 이탈 지점을 찾아 그 순간에 질문을 던지는 "AI-보조 CTA"다(03g1의 제안과 같다). 반면 산업통상부 사업이 주로 다루는 신체·감각 기반 암묵지에는 **영상·센서·LfD**가 맞고, CUA는 부차적이다. 또 Song et al.(2026)은 지식노동자가 AI에 지식을 공유할 때 **통제 상실, 대체, 거버넌스**를 걱정한다고 보고했다 ✅. 어떤 수단이든 **명장의 동의와 보상 설계**가 기술보다 먼저일 수 있다. 산업통상부 공고가 데이터·모델을 KEIT에 제공하는 동의서를 요구한다는 점(03h)도 같은 맥락이다.

---

## 5. 프라이버시 보존 변형

| 변형 | 내용 | 적용 목적 | 표기 |
|---|---|---|---|
| **온디바이스 CUA** | Fara-7B: 스크린샷만으로 좌표를 예측하는 7B 모델, "온디바이스로 돌릴 만큼 작다". 합성 궤적을 건당 약 $1에 생성 ✅. WebVoyager 73.5%(GPT-4o 65.1%)는 언론 보도 △ | A, C, B(화면) | ✅/△ |
| **로컬 LLM 인터뷰어** | Guven et al.(2026)은 로컬 호스팅 7B 모델로 인터뷰 실험 ✅ | B | ✅ |
| **수집 단계 가림·동의** | Celonis Task Mining: 허용 앱만 캡처, 동의 필수, 저장 전 민감정보 가림, 5인 미만 그룹 접근 제한 권고 △ (03g1) | B, C | △ |
| **자격증명 비노출** | Stagehand selector 반환 △, dots 비밀번호 비노출 ✅, ACP Shared Payment Token ✅ | A | ✅/△ |
| **연합학습** | 공장 간 원천 데이터를 공유하지 않고 모델만 학습. 암호화 데이터상 연합학습을 가공 에너지 예측으로 검증한 JMSE 논문(DOI 10.1115/1.4065571) △ | B(여러 기업의 명장 데이터) | △ |
| **합성 데이터** | FaraGen류 합성 궤적 ✅, CUA-Gym류 환경 합성(03i) ✅ | A, C | ✅ |

제조 암묵지는 **영업비밀이자 개인의 숙련**이라 연합학습이나 온프레미스 처리의 필요성이 크다. 그러나 이번 조사에서 **암묵지 추출에 연합학습을 적용한 사례는 확인하지 못했다** [unverified].

---

## 6. 종합 판단: "CUA가 꼭 필요한 경우 vs 대체 방안이 나은 경우"

| 상황 | CUA 필요성 | 더 나은 대안 | 근거 |
|---|---|---|---|
| 대상 서비스가 API·MCP·커머스 프로토콜을 제공 | **불필요** | API/MCP, ACP·AP2·UCP | WebArena API 2배 ✅, AXIS 시간 −65~70% ✅ |
| 플랫폼이 무허가 에이전트를 약관으로 금지(쿠팡, 아마존) | **쓰면 안 됨** | 제휴(dots형), 서명된 에이전트(TAP, Web Bot Auth) | 03f △ |
| 협약 없는 롱테일 사이트, 프로토콜 미참여 상점 | **필요**(약관 허용 시) | 없음. 하이브리드로 보완 | 커버리지 축 |
| 사내 레거시(터미널, Citrix, 오래된 Win32, API 없음) | **필요** | RPA(경로 고정 시), UIA 하이브리드 | ECLAIR ✅, UFO2 ✅ |
| 고빈도·경로 고정 업무(매일 같은 입력) | 불필요 | RPA·API·코드 | 결정론·저비용 |
| RPA 스크립트가 UI 변경으로 자주 깨짐 | **보조로 유용** | RPA + CUA 자가복구/예외 처리 | RPA 유지보수 부담 ✅ |
| 파일·데이터 변환 | 불필요 | 코드·CLI 에이전트 | CoAct-1 ✅ |
| 화면 기반 전문 업무의 암묵지(MES·CAD·HMI 판단) | **유용**(관찰 + 질문 타이밍) | 태스크 마이닝 + 회고적 사고발화 + CDM과 **결합** | 03g1, Cho et al. ✅ |
| 신체·감각 기반 암묵지(용접, 연삭, 금형) | **부적합** | 1인칭 영상, 센서·ML, LfD, 인터뷰 | Ego-Exo4D, IndEgo, UMI ✅ |
| "왜"라는 판단 근거 | 단독으로는 불가 | 인터뷰(CDM), LLM 인터뷰어 | Wuttke, Guven ✅ |
| 이미 문서화된 지식(정비 보고서, 작업일지) | 불필요 | KG·RAG | △ |
| 화면 데이터를 외부로 보낼 수 없음(보안 공장, 개인정보) | 조건부 | 온디바이스 소형 CUA, 로그 기반 태스크 마이닝 | Fara-7B ✅ |

**한 줄 판단.** CUA는 **"API가 없고, 접근이 허락되며, 사람의 화면 행동 자체가 정보원인 곳"**에서만 대체 불가능하다. 나머지에서는 API·프로토콜·코드·RPA·센서가 정확도, 비용, 수용성 모두에서 앞선다. 그래서 2026년 연구와 제품(UFO2, CoAct-1, ComputerRL, dots)은 모두 **하이브리드로 수렴**하고 있다. 남은 병목은 "어떤 경로를 언제 쓸지 고르는 능력"이다(OSWorld-MCP tool 호출률 36.3% ✅).

---

## 7. 리뷰 과제에 쓸 시사점

1. **"CUA 대 API"는 잘못된 이분법이다.** 정량 근거(Beyond Browsing, UFO2, AXIS, OSWorld-MCP)는 일관되게 하이브리드 우위를 보인다. 리뷰에서는 CUA를 **"범용 fallback 계층"**으로 위치시키는 것이 근거에 맞다.
2. **목적 A의 승부처는 기술이 아니라 허가다.** 같은 브라우저 조작이라도 dots(제휴)는 허용되고 피클(무허가)은 차단된다. 대안 비교에서 "법적·플랫폼 수용" 축이 정확도보다 결정적이다.
3. **목적 B에서 CUA는 "관찰자"가 아니라 "질문 타이밍 결정기"로 설계해야 한다.** why는 질문으로만 나온다. 화면 업무에 한정하고, 신체 작업은 영상·센서 쪽 연구와 역할을 나눌 것을 권한다.
4. **연구 공백.** (i) 같은 암묵지 과제에서 인터뷰 단독 vs 관찰+인터뷰 vs CUA 보조 인터뷰를 비교한 연구, (ii) 한국 커머스에서 API/프로토콜 vs CUA의 비용·성공률 비교, (iii) 제조 암묵지용 연합학습 사례는 이번 조사에서 찾지 못했다.

---

## 참고문헌

- Abhyankar, R., Qi, Q., & Zhang, Y. (2025). *OSWorld-Human: Benchmarking the efficiency of computer-use agents* (arXiv:2506.16042). https://arxiv.org/abs/2506.16042 ✅(v1) / △(MLSys 2026판 수치)
- Awadallah, A., Lara, Y., Magazine, R., Mozannar, H., Nambi, A., Pandya, Y., Rajeswaran, A., Rosset, C., Taymanov, A., Vineet, V., Whitehead, S., & Zhao, A. (2025). *Fara-7B: An efficient agentic model for computer use* (arXiv:2511.19663). https://arxiv.org/abs/2511.19663 ✅
- Browser Use. (2024, December 15). *Browser Use = state of the art web agent* [Technical report]. https://browser-use.com/posts/sota-technical-report △
- Browserbase. (n.d.). *Stagehand* [GitHub repository]. Retrieved December 10, 2026, from https://github.com/browserbase/stagehand △
- Chavan, V., Imgrund, Y., Dao, T., Bai, S., Wang, B., Lu, Z., Heimann, O., & Krüger, J. (2025). *IndEgo: A dataset of industrial scenarios and collaborative work for egocentric assistants* (arXiv:2511.19684; NeurIPS 2025 Datasets and Benchmarks). https://arxiv.org/abs/2511.19684 ✅
- Chi, C., Xu, Z., Pan, C., Cousineau, E., Burchfiel, B., Feng, S., Tedrake, R., & Song, S. (2024). *Universal Manipulation Interface: In-the-wild robot teaching without in-the-wild robots* (arXiv:2402.10329). https://arxiv.org/abs/2402.10329 ✅
- Cho, M., Funk, R. J., Gupta, A., & Yang, M. (2026). *Large language models can explain experts better than experts themselves* (arXiv:2608.07488). https://arxiv.org/abs/2608.07488 ✅(초록)
- Ericsson, K. A., & Simon, H. A. (1980). Verbal reports as data. *Psychological Review, 87*(3), 215–251. https://doi.org/10.1037/0033-295X.87.3.215 ✅(03g1)
- Grauman, K., Westbury, A., Torresani, L., Kitani, K., Malik, J., et al. (2024). Ego-Exo4D: Understanding skilled human activity from first- and third-person perspectives. In *CVPR 2024* (arXiv:2311.18259). https://arxiv.org/abs/2311.18259 ✅
- Guan, Z., Lee, S., Cuddihy, E., & Ramey, J. (2006). The validity of the stimulated retrospective think-aloud method as measured by eye tracking. In *Proceedings of CHI 2006* (pp. 1253–1262). ACM. https://doi.org/10.1145/1124772.1124961 ✅(03g1)
- Guven, S., Gårdhus, T., Bjerre-Nielsen, A., Rogers, A., & Carlsen, H. B. (2026). *Can AI interview? Comparing AI-led to human-led chat interviews* (arXiv:2610.23149). https://arxiv.org/abs/2610.23149 ✅
- Handa, A., & Gupta, A. (2026, January 11). *Under the hood: Universal Commerce Protocol (UCP)*. Google Developers Blog. https://developers.googleblog.com/under-the-hood-universal-commerce-protocol-ucp/ ✅
- Jia, H., Liao, J., Zhang, X., et al. (2025). *OSWorld-MCP: Benchmarking MCP tool invocation in computer-use agents* (arXiv:2510.24563; ICLR 2026). https://arxiv.org/abs/2510.24563 ✅(03e)
- Klein, G. A., Calderwood, R., & MacGregor, D. (1989). Critical decision method for eliciting knowledge. *IEEE Transactions on Systems, Man, and Cybernetics, 19*(3), 462–472. https://doi.org/10.1109/21.31053 ✅(03g1)
- Lai, H., Liu, X., Zhao, Y., Xu, H., Zhang, H., Jing, B., Ren, Y., Yao, S., Dong, Y., & Tang, J. (2025). *ComputerRL: Scaling end-to-end online reinforcement learning for computer use agents* (arXiv:2508.14040). https://arxiv.org/abs/2508.14040 ✅
- Lu, J., Zhang, Z., Yang, F., Zhang, J., Wang, L., Du, C., Lin, Q., Rajmohan, S., Zhang, D., & Zhang, Q. (2024). *AXIS: Efficient human-agent-computer interaction with API-first LLM-based agents* (arXiv:2409.17140). https://arxiv.org/abs/2409.17140 ✅
- Mastercard. (2025, September). *Mastercard unveils new tools and collaborations to power smarter, safer agentic commerce* [Press release]. https://www.mastercard.com/global/en/news-and-trends/press/2025/september/mastercard-unveils-new-tools-and-collaborations-to-power-smarter%2C-safer-agentic-commerce.html ✅(검색 결과의 공식 페이지 요약 기준)
- Microsoft. (n.d.). *Playwright MCP* [GitHub repository]. Retrieved December 10, 2026, from https://github.com/microsoft/playwright-mcp ✅
- OpenAI. (2026, September 29; updated November 3). *Introducing dots*. https://openai.com/ko-KR/index/introducing-dots/ ✅
- Rank, Y., Streloke, L., Bründl, P., Bodendorf, F., & Franke, J. (2025). Large language models for tacit knowledge elicitation in Industry 5.0: A literature review. In *The Human Side of Service Engineering* (AHFE International, Vol. 182, pp. 36–46). https://doi.org/10.54941/ahfe1006404 ✅(서지 Crossref)
- Schoonbeek, T. J., Houben, T., Onvlee, H., de With, P. H. N., & van der Sommen, F. (2024). IndustReal: A dataset for procedure step recognition handling execution errors in egocentric videos in an industrial-like setting. In *WACV 2024* (arXiv:2310.17323). https://arxiv.org/abs/2310.17323 ✅(서지)
- Song, L., Dai, Y., Prabhu, V., et al. (2025). *CoAct-1: Computer-using multi-agent system with coding actions* (arXiv:2508.03923; ICLR 2026). https://arxiv.org/abs/2508.03923 ✅(03b)
- Song, T., Zhu, Z., Cao, H., & Lee, Y.-C. (2026). *When my skill becomes agent skill: How knowledge workers share their expertise with AI systems* (arXiv:2610.09608). https://arxiv.org/abs/2610.09608 ✅
- Song, Y., Xu, F., Zhou, S., & Neubig, G. (2024). *Beyond browsing: API-based web agents* (arXiv:2410.16464). https://arxiv.org/abs/2410.16464 ✅
- Tanoue, H., Nishihara, H., Suzuki, Y., Hori, T., Takushima, H., Manojkumar, A., Shibata, Y., Takeda, M., Beppu, F., Hengwei, Z., Kanda, Y., & Yamaga, D. (2025). *CuriosAI submission to the EgoExo4D proficiency estimation challenge 2025* (arXiv:2507.08022). https://arxiv.org/abs/2507.08022 ✅(리더보드 수치는 이 보고서에 실린 표 기준)
- Visa. (2025, October 14). *Visa introduces Trusted Agent Protocol: An ecosystem-led framework for AI commerce* [Press release]. https://investor.visa.com/news/news-details/2025/Visa-Introduces-Trusted-Agent-Protocol-An-Ecosystem-Led-Framework-for-AI-Commerce/default.aspx ✅(검색 결과의 공식 페이지 요약 기준)
- Wornow, M., Narayan, A., Opsahl-Ong, K., McIntyre, Q., Shah, N. H., & Ré, C. (2024). *Automating the enterprise with foundation models* (arXiv:2405.03710). https://arxiv.org/abs/2405.03710 ✅
- Wuttke, A., Aßenmacher, M., Klamm, C., Lang, M. M., Würschinger, Q., & Kreuter, F. (2024). *AI conversational interviewing: Transforming surveys with LLMs as adaptive interviewers* (arXiv:2410.01824). https://arxiv.org/abs/2410.01824 ✅
- Yasue, N., & Sawaragi, T. (2024). Analyzing resilient attention management of expert operators using functional resonance analysis method. *Cognition, Technology & Work, 26*, 619–638. https://doi.org/10.1007/s10111-024-00775-5 ✅(서지 Crossref) / △(내용)
- Zhang, C., He, S., Li, L., Qin, S., Kang, Y., Lin, Q., Rajmohan, S., & Zhang, D. (2025). *API agents vs. GUI agents: Divergence and convergence* (arXiv:2503.11069). https://arxiv.org/abs/2503.11069 ✅(초록)
- Zhang, C., et al. (2025). *UFO2: The desktop AgentOS* (arXiv:2504.14603). https://arxiv.org/abs/2504.14603 ✅
- 바이라인네트워크. (2026, 12월 3일). 오픈AI, '닷츠', 올리브영·무신사·컬리 등과 AI 쇼핑 선보인다. https://byline.network/2026/12/03_29182773/ △

**검색 요약에만 근거한 보조 출처(△, 인용 전 원문 확인 필요):** Plant Memory(arXiv:2610.19131) https://arxiv.org/abs/2610.19131 · Knowledge Graphs as the Missing Data Layer(arXiv:2605.26874) https://arxiv.org/abs/2605.26874 · 연합학습 암호화 데이터 JMSE 논문 https://doi.org/10.1115/1.4065571 · KIT 연삭 활동 인식 https://doi.org/10.1115/1.4054905 · ProcessAR(DIS 2021) https://engineering.purdue.edu/cdesign/wp/wp-content/uploads/2021/06/ProcessAR-DIS-2021-Publication.pdf · CLAICA/ASK(ECKM) https://papers.academic-conferences.org/index.php/eckm/article/download/4875/4580

## 확인하지 못한 것

- 네이버·쿠팡의 파트너 전용 주문 API 존재 여부, 한국 대형몰의 ACP·UCP 참여 여부 [unverified].
- DOM/a11y 트리 방식이 스크린샷 방식보다 토큰·비용이 얼마나 적은지에 대한 독립 정량 비교 [unverified].
- Fara-7B의 WebVoyager 73.5%는 arXiv 초록에 수치가 없어 언론 보도 기준이다 △.
- OSWorld-Human의 step 배수는 판본마다 다르다(1.4~2.7배 vs 2.7~4.3배). 인용 시 최종판을 확인할 것.
- Ego-Exo4D 챌린지 리더보드 수치는 참가팀(CuriosAI) 기술보고서에 실린 표 기준이며, 공식 리더보드 페이지는 직접 확인하지 못했다.
- 2023~2026년 AR 기반 절차 캡처의 대표 연구, 암묵지 추출에 연합학습을 쓴 사례는 찾지 못했다.
