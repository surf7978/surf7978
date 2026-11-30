# 윤태현 | AI 서비스 개발

Java·Spring 기반 곡온 모니터링·수매관리 시스템 개발에 참여했습니다. 최근에는 AI 서비스를 만들며 모델 출력 검증, 재시도 추적, 담당자 승인을 거치는 백엔드를 구현했습니다.

**주요 기술** · AI Agent · Python · FastAPI · RAG · LangGraph · Langfuse · PostgreSQL · Java · Spring

## 프로젝트

**공통 기술** · Python, FastAPI, JSON Schema, Hugging Face, OpenAI SDK, OpenRouter API, Next.js·React, Vercel

### SecuBridge · 공공 SI 개발보안 조치 지원

**백엔드 및 서비스 통합** · RAG, LangGraph, LangChain, Deep Agents SDK, Supabase PostgreSQL, Langfuse, Docker, Google Cloud Platform(GCP)

공식 문서를 찾아 조치안을 작성하고 검토자가 승인할 수 있는 서비스입니다. 조치안의 인용문을 원문과 대조하고, 검토자의 승인·반려 후 같은 실행을 재개하도록 구현했습니다. 고정 검색 평가 50문항의 실행 기록과 평가 점수 300개를 Langfuse에 연결했습니다.

[시연 영상과 평가 기록](https://surf7978--secubridge.us-east.modal.run/portfolio)

### UH케그려 · 드로잉 참고 이미지 검색

**백엔드 및 에이전트 출력** · MCP, Langfuse, Neon PostgreSQL, asyncio, Docker, Google Cloud Platform(GCP)

캐릭터의 자세를 설명하면 검수된 드로잉 용어와 참고 이미지를 찾아주는 서비스입니다. 모델이 반환한 용어 ID를 검증하고 실패·재시도 과정을 기록했습니다. GPT-4.1 mini에 같은 입력 12건을 사용한 비교에서 선택된 용어와 해석 상태를 유지하며 입력 토큰 중앙값을 **14.2%** 줄였습니다.

[시연 영상과 토큰 비교](https://uhkegryo-portfolio.vercel.app/portfolio)

### 말로(Mallo) · 고령 이용자를 위한 음성 주문 키오스크

**음성인식 데이터 준비 · 학습 · 평가** · LLM, LoRA, QLoRA, PEFT, bitsandbytes(4-bit NF4), BF16, edge-tts VAD, Cloudflare

한국어 방언과 카페 주문 음성으로 Whisper를 추가 학습했습니다. 합성 카페 주문 **506건**에서 문자 오류율을 16.46%에서 10.95%로 낮췄습니다. 팀 프로젝트로 이스트캠프 AI 휴먼 과정 장려상을 받았습니다.

[주문 음성과 모델별 전사 결과](https://mallo-portfolio-demo.vercel.app/)
