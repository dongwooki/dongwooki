# 기업 내부 구축(온프레미스)용 오픈소스 CUA 모델 (2026-12-10 기준)

> 라이선스와 공개일은 **Hugging Face API에서 직접 조회**했습니다(✅). 성능 수치는 출처 표기를 따릅니다.
> 표기: ✅ = 원문·공식 페이지 확인, △ = 2차 출처(애그리게이터, 경쟁사 블로그), [unverified] = 확인하지 못함.

## 1. 상업적으로 쓸 수 있는 공개 CUA 모델

| 모델(개발사) | 크기 | 라이선스 ✅ | 기반 모델 | 성능·특징 |
|---|---|---|---|---|
| **OpenCUA** (홍콩대 XLANG 등) | 7B / 32B / 72B | **MIT** | Qwen 계열 | 72B가 OSWorld-Verified 45.0% ✅. **데이터셋, 학습 코드, 주석 도구까지 전부 공개**되어 사내 데이터로 재학습하기 가장 좋음 |
| **Fara** (Microsoft) | Fara-7B(2025.11), **Fara1.5 4B / 9B / 27B**(2026.05~07) | **MIT** | Qwen 계열 | 소형 모델이라 PC에서도 구동 가능. 7B 버전은 ONNX 판도 있음. WebVoyager 73.5%(7B) △ |
| **UI-TARS-1.5-7B** (ByteDance) | 7B | **Apache-2.0** | Qwen2.5-VL | OSWorld 27.5%, ScreenSpot-Pro 49.6% ✅. 후속 UI-TARS-2는 공개 목록에서 가중치를 확인하지 못함 |
| **Holo** (H Company, 프랑스) | Holo-3.1 0.8B~35B, **Holo4-35B-A3B**(2026.09) | **Apache-2.0** | Qwen3.x | 3.1 시리즈는 FP8, GGUF 같은 경량화 판 제공. ⚠️ **Holo4-27B는 CC BY-NC 4.0(비상업용)**이므로 기업에서는 사용 불가 |
| **UI-Venus-1.5** (Ant Group) | 2B / 8B / 30B-A3B | **Apache-2.0**(8B 확인) | Qwen 계열 | ScreenSpot-Pro 69.6%(30B-A3B) ✅. 위치 찾기(grounding)가 강함 |
| **GTA1** (Salesforce) | 7B 등 | **MIT**(7B 확인) | Qwen 계열 | 위치 찾기 전문 모델. 계획을 세우는 다른 모델과 조합해서 사용 |
| **Sico-GUI** (Microsoft) | 0.8B~9B | **MIT** | Qwen3.5 | 2026.12.04 공개된 최신 모델. 성능 자료는 미확인 |
| **Qwen3-VL / Qwen3.x** (Alibaba) | 다양 | **Apache-2.0** | 범용 VLM | 위 모델 대부분의 **기반 모델**. 자체만으로도 GUI 조작 능력이 있음 |

**참고 수치(△, 출처 신뢰도 낮음):** 한 애그리게이터는 Qwen3.8-27B를 OSWorld-Verified 84.3%, UI-Venus-2-27B를 80.5%로 표기합니다. 자체 보고나 집계 수치라 인용하지 않는 것을 권합니다.

## 1-1. 출시 시기

> Hugging Face 저장소 생성일(`createdAt`) 기준입니다 ✅. 저장소는 공식 발표보다 먼저 만들어지기도 합니다. 예를 들어 Fara-7B는 저장소가 2025-10-30에 생겼고 공식 발표는 2025-11-24입니다.

| 시기 | 모델 |
|---|---|
| 2025년 1~4월 | UI-TARS(2025-01-22), UI-TARS-1.5-7B(2025-04-16) |
| 2025년 5~9월 | Holo1(05-20), OpenCUA-7B·32B(07-24), UI-Venus-Ground(08-15), Holo1.5(09-11) |
| 2025년 10~12월 | OpenCUA-72B(10-01), GTA1-7B(10-01), Qwen3-VL(10-11), Fara-7B(저장소 10-30, 발표 11-24), Holo2(11-10) |
| 2026년 상반기 | UI-Venus-1.5(02-09), Holo3(03-23), Fara1.5-9B(05-12), Holo-3.1(05-29) |
| 2026년 하반기 | Fara1.5-4B·27B(07-17), UI-Venus-2(08-26), Holo4(09-24), Sico-GUI(12-04) |

**흐름:** 2025년에는 1세대 공개 모델(UI-TARS, OpenCUA, Fara-7B)이 나왔습니다. 2026년에는 Qwen3.x를 기반으로 한 2~4세대(Fara1.5, Holo3·4, UI-Venus-1.5·2)가 3~4개월 간격으로 나오고 있습니다.

## 2. 모델만으로는 동작하지 않음: 실행 장치(프레임워크)

| 프레임워크 | 성격 |
|---|---|
| **Agent S 계열** (Simular) | 오픈소스 프레임워크. 공개 모델과 조합 가능 |
| **UFO / UFO2** (Microsoft) | 윈도우 전용. GUI 조작과 앱 API를 함께 쓰는 하이브리드 |
| **OpenCUA 도구** | 데이터 수집·주석 도구 포함. 사내 업무 시연을 수집해 학습하는 용도에 적합 |
| **browser-use 등** | 브라우저 자동화 오픈소스 |

## 3. 기업 도입 시 체크포인트

1. **라이선스:** MIT와 Apache-2.0은 상업적 사용이 가능합니다. CC BY-NC(Holo4-27B)는 비상업용으로만 쓸 수 있습니다. 모델 카드의 라이선스 문구를 반드시 확인해야 합니다.
2. **기반 모델의 출처:** 대부분이 **Qwen(Alibaba) 기반**입니다. 라이선스는 Apache-2.0이지만, 공공기관이나 방산처럼 중국계 모델 사용에 내부 규정이 있는 조직은 별도로 검토해야 합니다.
3. **성능 격차:** 검증된 공개 모델(OpenCUA-72B 45.0%)과 프런티어 상용 모델(70~80%대 보고) 사이에 아직 격차가 있습니다. 2026년 Qwen3.x 기반 모델들이 격차를 줄였다는 보고가 있지만 아직 검증되지 않았습니다(△).
4. **하드웨어:** 7~9B 모델은 GPU 1장으로 돌릴 수 있습니다. 27~72B는 여러 장이 필요합니다. 35B-A3B 같은 MoE 모델은 전체 크기에 비해 실제 계산량이 3B 수준이라 효율적입니다.
5. **내부 구축이 해결하지 못하는 것:** 데이터가 외부 업체로 나가지 않는다는 점은 해결됩니다. 그러나 **화면 속 문구를 통한 프롬프트 인젝션**, 오작동, 권한 관리 문제는 그대로 남습니다. 가상머신 격리, 권한 최소화, 실행 전 확인 절차는 여전히 필요합니다.
6. **중간 대안:** 프런티어 모델을 **기업 전용 클라우드 계약**으로 쓰는 방법도 있습니다. 예를 들어 Claude는 Amazon Bedrock과 Google Vertex AI에서도 제공됩니다. 데이터 처리 조건은 계약별로 확인해야 합니다.

## 4. 암묵지 추출 아이디어(03g)에 주는 시사점
- **사내 화면을 외부로 보낼 수 없다**는 제약 때문에, 숙련자 화면 관찰에는 **온프레미스 오픈 모델이 사실상 필수**입니다.
- **OpenCUA**는 학습 코드와 주석 도구까지 공개되어 있습니다. 그래서 "사내 업무 시연 수집 → 사내 모델 미세조정"이라는 경로를 실험하기 가장 좋은 출발점입니다.
- **Fara1.5 4B·9B처럼 작은 모델**은 개인 PC에서 구동할 수 있어 "화면 데이터가 PC 밖으로 나가지 않는" 프라이버시 보존 설계에 맞습니다.

## 출처
- Hugging Face 모델 API(라이선스·공개일 조회, 2026-12-10): `xlangai/OpenCUA-7B·32B·72B`, `microsoft/Fara-7B`, `microsoft/Fara1.5-9B·27B`, `ByteDance-Seed/UI-TARS-1.5-7B`, `Hcompany/Holo4-27B·Holo4-35B-A3B·Holo-3.1-9B`, `inclusionAI/UI-Venus-1.5-8B`, `Salesforce/GTA1-7B`, `microsoft/Sico-GUI-9B`, `Qwen/Qwen3-VL-8B-Instruct`, `Qwen/Qwen3.8-27B`
- Wang, X., et al. (2025). OpenCUA: Open foundations for computer-use agents. arXiv:2508.09123.
- Awadallah, A., et al. (2025). Fara-7B: An efficient agentic model for computer use. arXiv:2511.19663.
- ByteDance Seed. (2025). UI-TARS-1.5 open source. https://seed.bytedance.com/
- Venus Team (Ant Group). (2026). UI-Venus-1.5 technical report. arXiv:2602.09082.
- Simular. Best open-source computer use agents in 2026. https://platform.simular.ai/compare/open-source-computer-use-agents (△, 이해관계자 자료)
- ScholarCompass. OSWorld-Verified leaderboard. https://scholarcompass.net/en/tasks/computer-use-agents/benchmarks/osworld-verified (△)
