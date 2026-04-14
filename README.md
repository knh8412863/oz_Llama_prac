# oz_Llama_prac

로컬 환경의 **Llama 3.2** 모델과 **OpenAI API**를 FastAPI를 통해 통합 서빙하고, 효율적인 자원 관리 및 스트리밍 응답을 실습하는 저장소입니다.

## 🚀 학습 핵심 요약
- **Hybrid AI Serving**: 로컬 LLM(`llama-cpp-python`)과 외부 클라우드 LLM(`AsyncOpenAI`)을 하나의 엔드포인트에서 관리하는 구조 설계
- **Streaming Response**: `StreamingResponse`와 비동기 제너레이터(`yield`)를 활용해 실시간 토큰 전송 구현 (UX 최적화)
- **App Lifespan Management**: `@asynccontextmanager`를 사용하여 앱 시작/종료 시점에 맞춘 모델 및 클라이언트 자원 관리
- **Structured Outputs**: Pydantic `BaseModel`과 `Field`를 활용해 AI 응답 규격(JSON)을 강제하고 데이터 유효성 검증
- **Python Generator**: `yield` 키워드를 사용한 메모리 효율적 데이터 처리 원리 습득 및 실무 적용

## 🛠 주요 구현 기능

### 1. 실시간 스트리밍 채팅 (Local & Cloud)
- **Local Llama 3.2**: `n_threads` 설정을 통한 CPU 최적화 및 로컬 추론 스트리밍 구현
- **Async OpenAI**: `AsyncOpenAI`를 이용한 비동기 스트리밍 응답 및 `text/event-stream` 처리
- **Async Generator**: `async def event_generator()`를 통한 논블로킹 토큰 스트림 구축

### 2. 구조화된 응답 및 성능 최적화
- **Schema 기반 응답**: `OpenAIResponse` 클래스를 정의하여 답변(`result`)과 신뢰도(`confidence`)를 구조화된 형태로 수신
- **의존성 주입(DI)**: `request.app.state`에 등록된 모델 객체를 `Depends`를 통해 각 핸들러에 효율적으로 주입

## 📁 파일 구조
- `main.py`: 서버 메인 로직, `lifespan` 설정 및 스트리밍 엔드포인트 구현
- `schema.py`: Pydantic 기반의 AI 응답 규격 정의 (`OpenAIResponse`)
- `factorial_generator.py`: `yield`를 활용한 제너레이터 메모리 효율 실습 코드
- `models/`: 로컬 Llama 모델(.gguf) 보관 폴더 (**gitignore 처리**)
- `.env`: API Key 등 민감 정보 관리 (**gitignore 처리**)

## 🏃 실행 및 테스트
1. **의존성 설치**:
   ```bash
   pip install llama-cpp-python openai fastapi uvicorn pydantic-settings