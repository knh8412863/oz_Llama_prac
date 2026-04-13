# oz_llama_fastapi

Llama 3.2 모델을 FastAPI를 통해 서빙하는 가벼운 AI 채팅 서버 실습 저장소입니다. `llama-cpp-python`을 활용하여 로컬 환경에서 LLM을 구동합니다.

## 🚀 학습 핵심 요약
- **Local LLM Serving**: GGUF 포맷의 양자화된 모델을 로컬 CPU 환경에서 효율적으로 실행하는 방법 습득
- **System Prompt Engineering**: 모델의 응답 규칙(concise, language consistency)을 정의하는 시스템 프롬프트 활용
- **AI API 설계**: 사용자 입력을 받아 모델의 추론 결과를 JSON 형태로 반환하는 엔드포인트 구현

## 🛠 주요 설정 및 기능
- **Llama 3.2 1B (Quantized)**: `Llama-3.2-1B-Instruct-Q4_K_M.gguf` 모델 사용 (메모리 효율 최적화)
- **Context Window**: 4096 토큰 설정 및 멀티 스레딩(`n_threads=2`) 적용
- **Language Logic**: 유저의 입력 언어를 감지하여 동일한 언어로 답변하도록 페르소나 설정

## 📁 파일 구조
- `main.py`: Llama 모델 로드 및 FastAPI 핸들러 구현
- `models/`: `.gguf` 모델 파일 저장 폴더

## 🏃 실행 방법
1. **모델 다운로드**: Hugging Face 등에서 Llama 3.2 GGUF 파일을 다운로드하여 `models/` 폴더에 배치
2. **의존성 설치**:
   ```bash
   pip install llama-cpp-python fastapi uvicorn