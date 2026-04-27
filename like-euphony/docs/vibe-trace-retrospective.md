# Vibe-Trace 프로젝트 회고 및 향후 방향성

작성일: 2026-04-27

## 1. 프로젝트 배경 및 초기 비전 (Background & Vision)
- **개요**: 바이브코더(Vibe-coder)를 위한 실시간 AI 추론 시각화 및 제어 대시보드. 코딩 에이전트가 코드를 작성하는 복잡한 과정을 실시간으로 가시화하여 개발자와 AI 사이의 신뢰를 구축하는 것을 목적으로 함.
- **핵심 가치 (Core Values)**:
  - **코딩 추론 가시화 (Reasoning Observability)**: AI의 '속마음'을 실시간 트리/타임라인 구조로 시각화.
  - **코드 변경 근거 추적 (Change Rationale)**: "왜 이 파일을 수정하는가?"에 대한 근거를 실시간 브리핑.
  - **지능형 개발 조언 (Dev-Agent Advisor)**: 실패 패턴 감지 및 지능형 교정 가이드 제공.
  - **실시간 리소스 모니터링 (Resource Tracking)**: 어떤 모델이 어떤 스킬(Tool)을 사용하여 작업 중인지 추적하고, 실시간 토큰 소모량 및 비용을 환산하여 표시.
- **사용자 흐름 (Initial Flow)**:
  1. **연결**: `npx vibe-trace` 실행 후 에이전트의 `BASE_URL`을 로컬 프록시로 수정.
  2. **분석 및 계획**: AI가 파일을 읽고 계획을 세우는 단계를 실시간 확인 및 검토.
  3. **구현 및 검증**: 코드 작성 이유를 브리핑받으며, 자가 검증 과정을 모니터링하고 필요시 즉시 개입.
- **초기 구상**: 개발자의 로컬 PC에 가벼운 프록시 서버를 띄워 AI CLI 도구들의 API 요청을 가로채고, 이를 파싱하여 React Flow 기반의 대시보드에 실시간 노드 트리 형태로 시각화하는 아키텍처를 기획했습니다.
- **핵심 철학 (Core Philosophy)**:
  - **Speed is Life**: 2주 안에 작동하는 MVP를 위해 불필요한 기능은 과감히 제거.
  - **Context is King**: 명확한 제약 조건과 완료 기준을 세워 AI의 오해 방지.
  - **Agent-to-Agent Logic**: 사람이 아닌 'AI 코딩 에이전트'가 읽고 즉시 구현할 수 있는 설계를 목표로 함.

## 2. 초기 시스템 아키텍처 (Initial Architecture)
1. **Request Stage**: Proxy 서버가 모델 정보를 읽어 최적화된 '추론 유도 시스템 메시지'를 선택적 주입.
2. **Streaming Stage (Stream TEE)**: LLM 응답 스트림을 두 갈래로 분리.
    - **Main Branch**: 지연 없이 에이전트에게 즉시 전달.
    - **Analytics Branch**: Parser가 비동기로 '생각', '의도' 및 **사용된 스킬(Tool Call), 토큰량/비용** 정보를 추출.
3. **Visualization Stage**: 추출된 데이터를 **SSE (Server-Sent Events)**를 통해 대시보드 UI로 실시간 전송하여 그래프와 비용 통계를 업데이트.

## 3. 주요 시행착오 (Trial & Errors)
- **데이터베이스 영구 저장 vs 실시간 스트리밍**:
  - 처음에는 Prisma(이후 Drizzle ORM으로 전환 시도)를 사용하여 AI의 모든 사고 과정을 SQLite에 영구 저장하려 했습니다.
  - 하지만 "실시간 모니터링"이라는 본질에 집중하기 위해 무거운 DB 레이어를 걷어내고, Node.js의 `EventEmitter`와 SSE(Server-Sent Events)를 활용한 **In-memory 기반의 완전한 실시간 중계(Stateless)** 방식으로 피벗했습니다. 이를 통해 로컬 환경에서의 구동 속도와 의존성 문제를 크게 개선했습니다.
- **가시화 방식의 변경 (UI/UX)**:
  - 초기에는 복잡한 그래프 형태의 Reasoning Tree를 구현하려 했으나, 노드 배치의 복잡성과 화면 렌더링 부하를 고려하여 읽기 편한 **수직 타임라인(Vertical Timeline)** 방식으로 단순화 및 최적화했습니다.
- **문맥 파악(Context) 뷰어 도입**:
  - AI가 현재 어떤 맥락(스펙 문서, 로그 등)을 보고 작업하는지 개발자도 즉각적으로 알아야 하므로, 프로젝트 내의 `docs/` 마크다운 파일들을 대시보드 우측(Split-View)에서 실시간으로 렌더링하고 동기화하는 기능을 추가했습니다.

## 3. 예상치 못한 실패와 뼈아픈 깨달음 (Unexpected Failures)
이번 개발 과정에서 가장 큰 장벽이자 예상치 못했던 실패는 **"AI CLI 도구들의 계정 로그인(OAuth) 방식 통신 구조"**에 대한 오해였습니다.

- **우리의 잘못된 가정**: 
  "계정 로그인을 통해 CLI를 사용하더라도, 퍼블릭 API(api.openai.com 또는 api.anthropic.com) 엔드포인트만 커스텀 프록시 주소로 맞춰주면 OAuth 토큰과 함께 통신할 것이다. 따라서 우리가 만든 HTTP 프록시(3333 포트)를 무조건 통과하게 만들 수 있다."
- **실제 동작 방식 (The Reality)**:
  - `codex`나 `claude` CLI의 로그인 기반 버전은 퍼블릭 REST API를 쓰지 않고, `chatgpt.com/backend-api/codex` 나 `api.claude.ai` 같은 **내부 비공개 서버**와 통신합니다.
  - 결정적으로 HTTP SSE(Server-Sent Events) 스트리밍이 아니라, 빠르고 암호화된 **웹소켓(WebSocket)** 채널을 뚫어 자체적인 바이너리/JSON 포맷으로 데이터를 주고받는다는 점을 간과했습니다.
  - 이로 인해 우리가 만든 "HTTP SSE 스트림 파서"로는 웹소켓 트래픽을 가로챌 수도 없고, 설령 가로채더라도 그 안의 데이터를 파싱할 수 없다는 **치명적인 기술적 한계**에 부딪혔습니다. CLI 터미널에서 `Falling back from WebSockets to HTTPS transport` 에러가 발생하는 것을 보고 나서야 이 사실을 깨달았습니다.

## 4. 앞으로 나아갈 방향 (Future Direction)

**단기적 방향 (현실적인 우회 및 호환성 확보)**
1. **표준 API Key 기반 환경 타겟팅**: Vibe-Trace는 비공개 웹소켓이 아닌, 공식 API(OpenAI/Anthropic)를 사용하는 환경에 최적화되어 있습니다. CLI 사용 시 로그인 방식 대신 `OPENAI_API_KEY`나 `ANTHROPIC_API_KEY`를 직접 주입하여 표준 API를 타도록 유도해야 합니다.
2. **타사 AI 코딩 도구 지원 확대**: API Base URL 설정이 자유로운 오픈소스 CLI나 GUI 에디터(Cursor, Aider, Roo Code 등)와 Vibe-Trace를 결합하여 사용하는 생태계를 구축합니다.
3. **안정적인 파싱 엔진**: `/v1`, `/openai`, `/anthropic` 등 각 제공자별로 들어오는 SSE 규격(OpenAI 포맷 vs Anthropic 포맷)을 완벽하게 파싱하는 멀티 에이전트 라우팅 시스템을 고도화합니다.

**장기적 방향 (기술적 도약)**
1. **웹소켓 MITM(Man-in-the-Middle) 프록시 도입 검토**: 로그인 기반의 공식 CLI(웹소켓 방식)를 기필코 지원해야 한다면, 단순 HTTP 프록시를 넘어 웹소켓 패킷을 가로채고 복호화하는 MITM 프록시 아키텍처로 전면 개편해야 합니다. (단, 프로토콜 리버스 엔지니어링이 수반되므로 연구 개발 수준의 리소스가 필요합니다.)
2. **사전 경고 및 어드바이저 시스템 (Proactive Advisor)**: 단순한 가시화를 넘어, 프록시가 데이터를 분석하여 AI가 엉뚱한 파일을 수정하려 하거나(Hallucination), 무한 루프에 빠지거나, 너무 많은 컨텍스트를 읽어 토큰을 낭비할 때 대시보드 화면에 즉각적으로 경고(Guardrail Alert)를 띄워주는 "적극적인 어드바이저" 역할을 수행하도록 발전시킵니다.
