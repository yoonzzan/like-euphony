# 🚀 Vibe-Trace: AI 에이전트 관측 및 맥락 가이드 시스템

> **"AI가 지금 무슨 생각을 하고 있지?"**에 대한 답을 시각적으로 제공하고, 프로젝트의 맥락을 유지하며 협업할 수 있도록 돕는 로컬 퍼스트(Local-first) 개발 도구입니다.

---

## 🌟 프로젝트 개요 (Overview)

**비개발자님을 위한 한 줄 요약:**
AI가 코드를 짤 때 머릿속에서 어떤 고민을 하고 어떤 도구를 쓰는지 실시간으로 보여주는 'AI 전용 모니터링 화면'이자, 과거 기록을 자동으로 정리해 주는 '비서' 역할을 합니다.

**개발자님을 위한 한 줄 요약:**
OpenAI API를 가로채는 투명한 프록시 서버를 통해 AI의 사고 과정(Thought)과 도구 호출(Tool Call)을 추출하고, 이를 SSE를 통해 React Flow 기반 대시보드에 실시간으로 시각화하며, 로컬 마크다운 파일 기반으로 컨텍스트를 관리하는 시스템입니다.

---

## 🛠️ 핵심 기능 (Key Features)

- 🧠 **Reasoning Tree 시각화**: AI의 사고 흐름을 노드 트리 형태로 실시간 렌더링
- 📡 **투명 프록시 (Transparent Proxy)**: 기존 코드 수정 없이 API 요청만 가로채서 데이터 추출
- 📚 **파일 기반 맥락 관리 (File-based Context)**: 별도의 DB 없이 프로젝트 내 마크다운 파일(docs/)을 읽어 과거 이력 참조
- ⚡ **실시간 중계 (Real-time Streaming)**: SSE(Server-Sent Events)를 이용한 저지연 데이터 전송
- 🎨 **모던 대시보드**: Next.js와 Tailwind CSS를 활용한 직관적인 UI/UX

---

## 🏗️ 시스템 아키텍처 (Architecture)

이 프로젝트는 크게 세 가지 부분으로 구성되어 있습니다.

```mermaid
graph TD
    A[AI Agent / Developer] -->|API Request| B[Proxy Server :3333]
    B -->|Forward| C[OpenAI API]
    C -->|Stream Response| B
    B -->|1. Parse & Event Emit| D[Dashboard :3030]
    B -->|2. Optional Logging| E[Local Docs/*.md]
    D -->|3. View History| E
    D -->|4. Real-time Node Tree| F[React Flow UI]
```

1.  **`packages/proxy` (엔진)**: OpenAI와 통신하는 길목을 지키며 데이터를 가공합니다.
2.  **`packages/parser` (두뇌)**: 텍스트 덩어리 속에서 AI의 '생각'과 '행동'을 골라냅니다.
3.  **`apps/dashboard` (얼굴)**: 가공된 데이터를 받아 우리가 이해할 수 있는 그림과 문서로 보여줍니다.

---

## 📂 프로젝트 구조 (Folder Structure)

```text
.
├── apps/
│   └── dashboard/          # Next.js 기반 실시간 시각화 대시보드
├── packages/
│   ├── proxy/              # Fastify 기반 API 가로채기 서버
│   ├── parser/             # OpenAI SSE 스트림 파싱 유틸리티
│   └── database/           # (옵션) 로컬 DB 스키마 (현재는 파일 기반으로 대체)
└── docs/                   # 프로젝트의 맥락과 이력이 담긴 마크다운 문서들
```

---

## 🚀 시작하기 (Getting Started)

### 1. 환경 설정
루트 디렉토리에 `.env` 파일을 생성하고 API 키를 설정합니다.
```env
OPENAI_API_KEY=your_key_here
PORT=3333
```

### 2. 의존성 설치
```bash
npm install
```

### 3. 서버 실행
터미널에서 아래 명령어를 실행하면 프록시 서버와 대시보드가 동시에 뜹니다.
```bash
npm run dev
```
- **대시보드 접속**: [http://localhost:3030](http://localhost:3030)
- **프록시 엔드포인트**: [http://localhost:3333/v1](http://localhost:3333/v1) (기존 API 주소를 이쪽으로 변경하여 사용)

---

## 🔄 작업 프로세스 (Workflow)

1.  **연결**: AI 에이전트의 API 주소를 프록시 서버(`:3333`)로 설정합니다.
2.  **관측**: 대시보드(`:3030`)를 열고 실시간으로 노드가 생성되는 것을 확인합니다.
3.  **참조**: 우측 `Project Context` 영역에서 과거 로그나 기획 문서를 보며 AI와 협업합니다.
4.  **기록**: 모든 사고 과정은 `docs/` 폴더 내 마크다운 파일로 관리되어 Git에 안전하게 보관됩니다.
