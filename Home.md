
# 기능별 정리
## 🔧 시스템 개선 및 기능 업데이트
* [[2025‐03‐19 : DB 구조 변경]]
* [[2025‐04‐07 : 비밀번호 암호화]]
* [[2025‐04‐10 : API 사용량 추정]]
* [[2025‐04‐10 : 백엔드 문제점]]
* [[2025‐04‐11 : 채팅 기능 개선]]
* [[2025‐04‐14 : SQLAlchemy 코드 업데이트]]
* [[2025‐04‐15 : API 키 관리]]
* [[2025‐04‐16 : SMS 연동]]
* [[2025‐04‐16 : 전화번호 인증]]
* [[2025‐04‐17 : LLM 응답속도 개선]]
* [[2025‐04‐17 : 충돌 방지]]
* [[2025‐04‐18 : 파일 처리]]
* [[2025‐04‐21 : Provider 활성화]]

## 🖥️ 개발 도구 및 연동
* [[2025‐04‐23 : VS Code 프로그램 MCP 연동]]
* [[2025‐04‐24 : Unity 세팅]]

## 🔑 API 및 모델 관련
* [[2025‐04‐28 : API 키 관련]]
* [[2025‐04‐29 : 기본 키 제공]]
* [[2025‐05‐02 : 모델 리스트 표기]]
* [[2025‐05‐07 : API 키 마스크]]
* [[2025‐05‐30 : Claude 4 추가]]

## 🎨 사용자 기능 개선
* [[2025‐05‐21 : 이미지 생성]]
* [[2025‐05‐22 : 관리자 페이지 에러 수정]]
* [[2025‐05‐26 : 사용자 화면 문제 개선]]
* [[2025‐05‐27 : 채팅창 기능 개선]]
* [[2025‐05‐28 : 파일 관련]]
* [[2025‐05‐29 : 요청 케이스 분리]]

## 🧠 에이전트 관련 개발
* [[2025‐07‐07 : 사용자 질문의 유형 분류]]
* [[2025‐07‐09 : 백엔드 코드 정리 - 1]]
* [[2025‐07‐10 : 리서치 에이전트]]
* [[2025‐07‐14 : 코딩 에이전트]]
* [[2025‐07‐18 : MSP 고도화 현황]]
* [[2025‐07‐18 : 글쓰기 에이전트]]

# 기술 스택 요약

| 목적      | 기술                                      |
| ------- | --------------------------------------- |
| API 백엔드 | **FastAPI**, Uvicorn, Alembic               |
| LLM 연동  | **LangChain**, OpenAI, Claude, Google GenAI |
| RAG 검색  | pgvector, FAISS, SentenceTransformers   |
| 문서 처리   | pypdf, docx2txt                         |
| 이미지 처리  | aiofiles, pillow                        |
| 데이터 분석  | Pandas, Scikit-learn                    |
| 인증/보안   | JWT, bcrypt, OAuth2                     |
| 추적/로깅   | OpenTelemetry, coloredlogs              |
| 외부 연동   | CoolSMS, Google API                     |

> ㅇ
## 기술 설명
### 1. 백엔드 프레임워크
- **FastAPI**
	- 비동기 I/O 기반 고성능 API 서버 구축
	- JWT 인증, CORS 설정, OAuth 연동 구현 경험
- **Uvicorn / Starlette**
	- ASGI 서버 및 미들웨어 구성
### 2. LLM & LangChain
- **LangChain (0.3.x) 생태계 전반**
	- `langchain`, `langchain-core`, `langchain-openai`, `langchain-anthropic`, `langchain-google-genai`
	- **RAG 구조 설계** 및 멀티 LLM 연동 처리
- **LLM API 연동**
	- OpenAI GPT-4, Anthropic Claude, Google PaLM API 통합
	- `tiktoken` 을 통한 토큰 단위 비용 제어
### 3. 데이터베이스 및 벡터 DB
- **PostgreSQL**
	- 기본 데이터 저장소, 관계형 설계
- **pgvector**
	- 텍스트 임베딩 저장 및 검색 최적화
- **FAISS**
	- 유사도 기반 벡터 검색 구현 (RAG 구성 핵심)
- **SQLAlchemy + Alembic**
	- ORM 기반 모델링 및 마이그레이션 자동화
### 4. 문서 및 이미지 처리
- **PDF 및 DOCX**
	- `pypdf`, `docx2txt` 로 텍스트 추출
- **이미지 및 파일 처리**
	- `aiofiles`, `filetype`, `pillow` 사용
- **텍스트 전처리 및 토큰화**
	- `regex`, `markdown-it-py`, `sentence-transformers`
### 5. 모델 및 임베딩
- **Sentence Transformers**
	- 문장 단위 임베딩 생성 및 검색
- **Transformers / Tokenizers**
	- Hugging Face 기반 모델 사용 (추론/임베딩 생성)
###  6. 데이터 분석
- **Pandas / Numpy / Scikit-learn / SciPy**
	- 벡터 연산, 통계 분석, 전처리
- **Matplotlib/Rich**
	- 로그 및 분석 결과 시각화
###  7. 실시간 추적 및 로깅
- **OpenTelemetry**
	- API 호출 추적, 성능 측정 및 로그 연동
- **ColoredLogs / HumanFriendly**
	- CLI 및 서버 로그 가독성 향상

### 8. 인증 / 보안 / 유틸리티
- **JWT / bcrypt / OAuth2**
	- 사용자 인증 및 권한 처리
- **Email Validation / Requests-OAuthlib**
- **환경 설정 관리**: `pydantic-settings`, `.env` 기반

###  9. 외부 API 및 서비스 연동
- **CoolSMS**
	- SMS / 전화번호 인증 기능
- **Google API**
	- PaLM, Firebase Admin SDK 활용


---

META LLM MSP 백엔드 코드의 작업 기록입니다.

4월 이전의 작업 내용은 대부분 Supermind에 기록이 되어있습니다.

https://supermind.bctone.kr/c/ai-dev/

