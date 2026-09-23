# Initial-proposal feedback

Received: **2026-09-23**, via the user's pasted TA/professor feedback in the documentation task. Original publication date and individual author: not supplied. Status: **recommendations**, not automatically confirmed requirements. Original wording follows; the response tracker is Codex's synthesis.

## Original feedback

7조 OutLoud: Presentation Practice Companion App

### Innovation/Usefulness

- 발표 내용과 슬라이드를 함께 분석하고 피드백을 해당 구간에 연결하는 점이 좋습니다. 어느 부분을 어떻게 고쳐야 하는지 확인할 수 있어 혼자 발표를 연습하는 사용자에게 도움이 될 것 같습니다.
- Microsoft Speaker Coach, Yoodli 등 유사 앱/서비스와 겹치는 부분을 확인하면 좋겠습니다. 발표 속도나 말투에 대한 평가 외에 설명이 부족한 부분을 찾거나 슬라이드와 발표 말하는 것을 종합적으로 고려하는 등 계획상 구체적으로 어떤 부분이 차별점이 될지 생각하면 좋겠습니다.

### Clarity

- 발표 자료를 입력하고 녹음, 피드백 확인, 재연습으로 이어지는 흐름이 명확해서 좋습니다. 필요한 구간만 다시 연습할 수 있어 반복 사용에도 도움이 될 것 같습니다.
- 근거가 부족한 주장의 판단 근거를 어떻게 찾을지 구체화하면 좋겠습니다. 발표 자료 안에서 근거를 확인하는 것인지, 외부 자료까지 찾아 사실 여부를 확인하는 것인지, 구체적으로 어떻게 파악할 건지에 대한 계획이 더 필요해 보입니다.

### Technical Depth

- 슬라이드와 말하는 내용을 연결하고, 수정이 필요한 이유를 설명하는 부분에서 디테일을 더 구체적으로 정리해 두면 좋겠습니다. 이전 해에 프로젝트 중에 말하는 내용과 슬라이드를 연관짓는 팀이 있었는데, 간접적으로 참고가 될 수도 있을 것 같습니다. 전체 글을 LLM에 넣어 평가받는 것만으로는 피드백이 적절한지 알기 어려워 보이고, 어떤 말과 슬라이드를 근거로 판단했는지 확인할 수 있도록 하면 좋겠습니다.
- 텍스트로 무조건 변환하기보다는 다른 요소들을 고려하면 좋아 보입니다. 그래프나 슬라이드의 비주얼 구성도 발표에서 중요한 만큼, 분석에 포함할지 고려할 필요가 있어 보입니다. 발표 속도나 억양까지 평가한다면 텍스트 외에 음성 정보를 어떻게 활용할지 구체적으로 정해야 할 것 같습니다.

### Feasibility

- 녹음부터 피드백까지 초기 단계부터 전체적인 테스트를 하는 것이 좋아 보입니다. 짧은 발표로 먼저 구현해 보고 음성 인식 결과와 처리 시간, API 비용을 확인하면 좋을 것 같습니다. 실제 발표 자료와 사람이 작성한 피드백도 이른 시점부터 모아두면 나중에 어떤 피드백이 필요할지 자동화를 조율하는 데 도움이 될 것 같습니다.
- 일주일간의 사용 테스트를 위해서는 녹음 저장, 피드백 확인, 재연습 같은 구성 요소들이 안정적으로 동작해야 할 것 같습니다. 여러 API에서 오류가 발생할 수 있으니 안정성을 잘 고려하면 좋겠습니다.
- Q&A와 여러 기기 지원은 기본 발표 피드백을 한 후 후순위로 해도 괜찮아 보입니다.

## Response tracker — recommended next work

| Topic | Recommended response | Current status |
| --- | --- | --- |
| Differentiation | Compare Speaker Coach/Yoodli overlap and explain the value of combining slides and speech | Open research; no claims about competitors' current capabilities established here |
| Unsupported claims | Define presentation-internal evidence checks versus external fact-checking | Open scope question; external fact-checking is not confirmed |
| Evidence grounding | Specify slide/segment alignment, evidence references, rationale and evaluation examples | Evidence-linked feedback is a recorded user decision; reliable production implementation is unverified |
| Visual/audio inputs | Decide whether graphs/layout are analyzed and how audio supports pace/intonation claims | Open technical boundaries; no automatic commitment to new analysis features |
| Early feasibility | Test a short recording-to-feedback flow and measure transcription, latency and API cost | Recommended spike; no new measurements supplied |
| Human reference examples | Collect real slides and human feedback early | Recommended collection; no dataset supplied |
| Reliability | Test saved recordings, feedback, retries and API failures for week-long use | Intended behavior; sample frontend checks do not prove deployed beta reliability |
| Sequencing | Core feedback first; Q&A and multiple devices later | Consistent with phone-first decisions and later Q&A implementation; semester Q&A was not cancelled |

## Source interpretation

The user identified the [proposal Doc](https://docs.google.com/document/d/1Qe2__swmNup3n4YEU-P3852P581e2B45DpaxI9LdElY/edit?tab=t.0) as the initial proposal. Its live text includes laptop use, broad customer groups and requested Galaxy devices; this historical content does not reverse later working decisions recorded during planning. The selected [Revised copy user stories](https://docs.google.com/document/d/1Luup8CsCdOuLiFHJE2nzAjA6Etv9Robeo4Ow6YhdJGE/edit?tab=t.fe8ra537zczm) include multiple presenter roles; the first beta-test population remains open.

## AI use

2026-09-23: Codex preserved user-supplied feedback, organized recommended follow-up work and compared it with recorded decisions. No team agreement, feedback publication date, implementation result or human evaluation was invented. This record was subsequently published to the Wiki at the user's request on 2026-09-23; the Google sources were not edited.
