# 프로젝트: Vibe-Trace (로컬 추론 관찰 및 개입 도구)

바이브코더(Vibe-coder)를 위한 실시간 AI 추론 시각화 및 제어 대시보드입니다. 

---

## 1. 개요 (PRD)
- **목적**: 코딩 에이전트(AI Coding Agent)가 코드를 작성하는 복잡한 추론 과정을 실시간 가시화하여 개발자와의 신뢰를 구축함.
- **핵심 가치**: 
  - 코딩 추론 가시화 (Coding Reasoning Observability)
  - 코드 변경 근거 추적 (Change Rationale)
  - 지능형 개발 조언 (Dev-Agent Advisor)
- **차별점**: 님과 함께 코드를 짜는 AI의 '속마음'을 실시간 트리 구조로 시각화함.

---

## 2. 사용자 흐름 (Flow)
1. **연결**: 터미널에서 `npx vibe-trace` 실행 -> 대시보드 오픈 -> `.env`의 `BASE_URL` 수정.
2. **관찰 및 코드 분석**: AI가 `Context Analysis`(코드 분석) 단계에서 어떤 파일들을 읽고 왜 그 파일을 선택했는지 실시간 확인.
3. **계획 검토**: `Task Planning`(작업 계획) 단계에서 AI가 세운 구현 순서와 로직 설계의 타당성 확인.
4. **코드 생성 모니터링**: `Implementation`(코드 작성) 단계에서 특정 라이브러리나 패턴을 선택한 이유(Why)를 실시간 브리핑받음.
5. **자가 검증 및 피드백**: AI의 `Self-Verification`(자가 검증) 과정을 지켜보며, 미흡한 부분에 대해 채팅 가이드로 즉시 개입.

---

## 3. 기술 스택 (Tech Stack)
- **Framework**: Next.js 15 (App Router, Local Runtime)
- **Frontend**: Tailwind CSS, React Flow (그래프 시각화), Lucide React (아이콘)
- **Backend**: Node.js (Proxy Server), Server-Sent Events (SSE)
- **Database**: SQLite (via Prisma) - 로컬 프로젝트 폴더 내 `.vibe-trace/data.db` 저장.
- **Instrumentation**: Zero-code Proxy (OpenAI/Claude API 호환 엔드포인트 제공).

---

## 4. 데이터 스키마 (Data Schema)
```prisma
model Session {
  id           String   @id @default(uuid())
  modelName    String
  totalTokens  Int      @default(0)
  totalCost    Float    @default(0.0)
  status       String   // RUNNING, PAUSED, COMPLETED
  createdAt    DateTime @default(now())
  steps        Step[]
}

model Step {
  id           String   @id @default(uuid())
  sessionId    String
  type         String   // THOUGHT, TOOL_CALL, USER_GUIDE, ERROR
  content      String
  skillName    String?
  tokensUsed   Int
  cost         Float
  createdAt    DateTime @default(now())
  session      Session  @relation(fields: [sessionId], references: [id])
}

model Guideline {
  id           String   @id @default(uuid())
  pattern      String   // 감지할 실패 패턴 또는 상황
  instruction  String   // 교정용 시스템 지침
  createdAt    DateTime @default(now())
}
```

---

## 5. 시스템 아키텍처 (System Architecture)

```mermaid
graph TD
    subgraph "User Machine (Local)"
        Agent[AI Coding Agent / IDE] -- "API Request (BaseURL: localhost:3333)" --> Proxy[Vibe-Proxy Server]
        Proxy -- "1. Raw Forward" --> LLM[External LLM Providers]
        LLM -- "2. Stream Response" --> Proxy
        
        subgraph "Vibe-Trace Engine"
            Proxy -- "3. Stream TEE (Split)" --> Parser[Stream Parser]
            Parser -- "4. Extract Reasoning/Why" --> EventBus[Event Bus / SSE]
            EventBus -- "5. Push" --> UI[Next.js Dashboard UI]
            Parser -- "6. Persistence" --> DB[(Local SQLite)]
        end
        
        Proxy -- "7. Clean Stream" --> Agent
    end
```

---

## 6. 코드 아키텍처 (Code Architecture - Monorepo)

```text
📁 vibe-trace (Root)
├── 📁 apps
│   └── 📁 dashboard (Next.js 15)
│       ├── 📁 src/features/reasoning-tree  # React Flow 기반 트리 엔진
│       ├── 📁 src/features/cost-monitor    # 실시간 비용 환산 및 통계
│       └── 📁 src/features/advisor         # 지능형 조언 및 가이드 UI
├── 📁 packages
│   ├── 📁 proxy (Fastify/Node.js)          # 고성능 API Proxy
│   │   ├── interceptor.ts                  # 요청/응답 가로채기
│   │   └── injector.ts                     # 시스템 프롬프트 주입기
│   ├── 📁 parser (The Heart)               # 스트림 파싱 엔진
│   │   ├── thought-extractor.ts            # <thought> 태그 및 패턴 추출
│   │   └── tool-call-tracker.ts            # 사용된 Skill(Tool) 추적
│   ├── 📁 database (Prisma)                # 로컬 SQLite 스키마 및 클라이언트
│   └── 📁 pricing                          # 모델별 최신 단가 및 계산 유틸
└── 📁 shared                               # 공통 타입(TS) 및 상수
```

---

## 7. 데이터 흐름 설계 (Data Flow)

1. **Request Stage**: 개발 에이전트가 요청을 보낼 때, Proxy는 모델 정보를 읽어 해당 모델에 최적화된 '추론 유도 시스템 메시지'를 선택적으로 주입합니다.
2. **Streaming Stage**: LLM의 응답 스트림이 들어오면, `Stream TEE` 로직이 작동하여 데이터를 두 갈래로 나눕니다.
    - **Main Branch**: 원본 데이터는 지연 없이 즉시 에이전트에게 전달.
    - **Analytics Branch**: `Parser`가 비동기로 텍스트를 읽어 '생각', '의도', '비용' 정보를 추출.
3. **Visualization Stage**: 추출된 데이터는 **SSE (Server-Sent Events)**를 통해 대시보드 UI로 실시간 전송되어 그래프를 업데이트합니다.

---

## 8. 기술적 결정사항 (ADR)
- **왜 로컬 도구인가?**: 바이브코딩은 로컬 개발 환경과 밀접하며, 데이터 보안(API Key) 및 배포 번거로움을 최소화하기 위함.
- **왜 Proxy 방식인가?**: 기존 프로젝트의 코드를 고치지 않고 환경 변수 하나로 즉시 적용 가능한 'Zero-code' 경험을 위함.
- **왜 React Flow인가?**: 선형 로그보다 비선형적인 추론 과정(분기, 반복)을 보여주는 데 가장 직관적인 UI 라이브러리임.
- **왜 SQLite인가?**: JSON 파일보다 구조화된 쿼리와 과거 세션에 대한 강력한 분석 기능을 제공하기 위함.

---

## 9. AI 에이전트를 위한 구현 지침
- 이 문서를 읽는 에이전트는 `packages/proxy`의 스트림 파서부터 구현하십시오.
- 스트림 파서는 `response_format`이 JSON일 경우 프롬프트 인젝션을 자동으로 비활성화하는 예외 처리를 반드시 포함해야 합니다.
- 모든 비용 계산은 0.000001 단위까지 정밀하게 처리하여 실시간 대시보드에 반영하십시오.

---

## 10. 지능형 조언 및 실시간 가이드 시스템 (Advisor Model)
- **실시간 리스크 경고**: 에이전트가 기존 코드와 충돌할 가능성이 높은 설계를 하거나, 보안상 취약한 패턴을 사용할 때 알림.
- **코딩 마일스톤 추론 근거**: [코드 분석->작업 계획->코드 작성->자가 검증] 각 단계에서 "왜 이 파일을 고쳤는가", "왜 이 라이브러리를 썼는가"에 대한 근거 노출.
- **지능형 추천 (Dev-Recommendation)**: 과거의 비슷한 기능 구현 시 성공했던 코드 패턴이나 님이 선호하는 스타일을 기반으로 조언.
- **추론 통역**: 복잡한 에이전트 로그를 "지금 AI는 기존 DB 스키마와 새로운 요구사항 사이의 호환성을 검토 중입니다"와 같이 번역.
- **프로젝트 지식 전이 (Knowledge Transfer)**: 세션 종료 후 중요하다고 판단되는 교정 사항에 대해, "이 내용은 프로젝트의 `prompt.ts` 또는 `README.md`에 기록하여 영구 자산화하세요"라고 구체적인 기록 위치와 문구를 제안.
- **학습 아카이브**: 사용자가 프로젝트에서 AI를 성공적으로 교정한 순간을 '성공 패턴'으로 기록하여, 추후 유사 상황에서 다시 제안함.
