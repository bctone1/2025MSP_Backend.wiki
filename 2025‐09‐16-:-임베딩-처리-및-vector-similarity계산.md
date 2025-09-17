# 지식베이스 파일 업로드

<img width="663" height="472" alt="image" src="https://github.com/user-attachments/assets/750eb75d-8d36-498a-b7cb-daf0b87093e4" />

파일 업로드 요청이 들어오면 user_id 별로 백엔드폴더에 디렉토리를 생성, 저장합니다.

이때 DB에 함께 저장되며, 업로드한 파일의 "태그"와 "미리보기"를 생성하는 프롬프트가 동작됩니다.

<img width="717" height="466" alt="image" src="https://github.com/user-attachments/assets/388a1233-24bb-440e-86a7-9c88c7be196b" />

<img width="953" height="708" alt="image" src="https://github.com/user-attachments/assets/7357f60c-c72f-4675-a3a0-6693abf90829" />


# 파일 임베딩 과정 

### 임베딩 호출 흐름 요약
- 클라이언트 요청 → MSP_KNOWLEDGE 엔드포인트 → text_to_vector() → get_embeddings() → OpenAIEmbeddings(embed_query) 순으로 임베딩이 수행
- API 키·모델 정보는 환경 설정(`core/config.py`)에서 주입

## 임베딩 처리 흐름
### 1. 문서 업로드 시 임베딩
- 업로드된 PDF를 PyMuPDF로 로드한 뒤 청크 단위로 나누고(`RecursiveCharacterTextSplitter`),  각 청크 텍스트를 `text_to_vector`로 임베딩
	
- 임베딩 벡터와 원문을 `create_knowledge_chunks`를 통해 DB에 저장하여 검색 기반 마련
```python
# crud/msp_knowledge.py

def create_knowledge_chunks(db: Session, knowledge_id: int, chunks: Sequence[dict]):
    """주어진 텍스트 청크와 벡터를 KnowledgeChunk 테이블에 저장"""
    for chunk in chunks:
        db.add(
            MSP_KnowledgeChunk(
                knowledge_id=knowledge_id,
                chunk_index=chunk["index"],
                chunk_text=chunk["text"],
                vector_memory=chunk["vector"],
            )
        )
    db.commit()
```

### 2. 질문 처리 시 임베딩
```python
# endpoint/_msp_knowledge.py

# 질문을 임베딩 뒤 DB에 저장된 벡터와 비교해 관련 내용을 추출하고 LLM에 전달해 답변을 생성하는 방식
@knowledge_router.post("/invoke")
async def invoke_knowledge(req:InvokeRequest , db: Session = Depends(get_db)):
    ... 생략 ...

    # 1) 질문 문장을 임베딩 벡터로 변환
    question_vec = text_to_vector(question)

    # 2) DB저장 문서 청크 중 유사도가 높은 순으로 조회후 LLM에 전달
    chunks = (
        db.query(MSP_KnowledgeChunk)
        .join(MSP_Knowledge, MSP_KnowledgeChunk.knowledge_id == MSP_Knowledge.id)
        .filter(MSP_Knowledge.user_id == user_id)
        .order_by(MSP_KnowledgeChunk.vector_memory.cosine_distance(question_vec))
        .limit(5)
        .all()
    )
    context = "\n".join(chunk.chunk_text for chunk in chunks)

    # 3) LLM 호출
    if provider == "openai":
        llm = ChatOpenAI(model_name=model, api_key=config.OPENAI_API, temperature=0.1)
    else:
        raise HTTPException(status_code=400, detail="지원하지 않는 AI 입니다.")

    prompt = f"다음 정보를 참고하여 질문에 답변해 주세요:\n{context}\n\n질문: {question}"
    answer = llm.predict(prompt)

    return {
        "status": True,
        "response": answer,
        "history": []
    }
```

- `InvokeRequest` 형식의 요청을 받아 질문을 임베딩(`question_vec`)한 후, DB에 저장된 벡터들과 코사인 유사도로 비교하여 상위 문서들을 LLM에 전달하고 답변을 생성

## 임베딩 유틸리티
### 텍스트 벡터화
```python
# langchain_service/embedding/get_vector.py

def text_to_vector(text):
    embeddings = get_embeddings()
    try:
        vector = embeddings.embed_query(text)
        vector = np.array(vector)
        return vector
    except Exception as e:
        print(f"Error during embedding: {e}")
        return None

```
- `text_to_vector`는 `get_embeddings()`로 초기화한 OpenAI 임베딩 모델을 이용해, 텍스트를 NumPy 벡터로 변환
- `text_to_vector()`는 `langchain_service.embedding.get_vector` 모듈에서 정의되어 있으며, 내부적으로 아래 설명해둔 `get_embeddings()`를 통해 OpenAI 임베딩 모델을 호출


### 임베딩 객체 생성
```python
# angchain_service/embedding/setup.py

def get_embeddings():
    return OpenAIEmbeddings(
        api_key = config.EMBEDDING_API,
        model=config.EMBEDDING_MODEL
    )
```
ㄴ core/config.py 에 EMBEDDING_API 키 값 정의 해 둠.

# 세션별 참고데이터 관계 정리

기존 MSP에서는 프로젝트 ID를 참조하여 지식베이스를 첨부했지만, 이제는 프로젝트 단위가 아닌 어시스턴트 단위로 대화가 가능해졌습니다. 따라서 세션 ID별로 지식베이스를 매핑할 필요가 생겼습니다.

## MSP_Knowledge
<img width="1062" height="448" alt="image" src="https://github.com/user-attachments/assets/fb1d6da3-e3b8-4307-8fd0-38e0a73e2589" />

## MSP_Chat_Session
<img width="1056" height="390" alt="image" src="https://github.com/user-attachments/assets/1f7d975b-9e5c-4482-b72d-f44db3589e3b" />

## session_knowledge_association
<img width="1242" height="145" alt="image" src="https://github.com/user-attachments/assets/40ca6e15-5fe4-4abc-ab13-81d1a4c55a0d" />

세션과 지식을 many-to-many 관계로 연결하는 조인 테이블을 두어, 각 채팅 세션에서 참조하는 지식 데이터를 손쉽게 sqlalchemy로 조회하고 관리할 수 있도록 설계했습니다.
 
# 사용자 input 임베딩 및 similarity 계산

## 지식베이스 유사도 검색 (get_similarity_search_by_knowledge_ids)

<img width="926" height="1214" alt="image" src="https://github.com/user-attachments/assets/3a409d64-5685-495c-808f-4fc783946195" />

<img width="711" height="884" alt="image" src="https://github.com/user-attachments/assets/a28b88ff-d169-41c0-8f67-2ae1589c2126" />



각 공급사별로 chain_model을 구성하고 선택된 지식베이스의 ids 값이 있다면 
선택된 지식베이스의 청크 벡터들과 유사도를 계산합니다.
PostgreSQL 벡터 연산(<=>)을 활용하여 가장 관련성이 높은 top_k개의 텍스트를 가져옵니다.
아래는 계산된 rows의 실제값입니다.

## 사용자 input
<img width="726" height="114" alt="사용자 input" src="https://github.com/user-attachments/assets/8e037f98-caca-4732-985e-e48098658f13" />

## 의도한 참고지식
<img width="1253" height="707" alt="의도한 참고지식" src="https://github.com/user-attachments/assets/9640bba7-1d4f-473e-953f-d4e63e0898f0" />

## vector 조회 결과 (top_k=5 로 설정)
<img width="988" height="1208" alt="vector조회 데이터 행1" src="https://github.com/user-attachments/assets/5ff550bb-bdeb-4a3e-9289-1f1225013092" />
<img width="1061" height="1238" alt="vector조회 데이터 행2~5" src="https://github.com/user-attachments/assets/73c41b5d-b6af-4c19-b23d-19d8a5dd1ab7" />


## 공급사 별 LLM 답변

### GOOGLE (gemini-1.5 flash)
<img width="688" height="990" alt="image" src="https://github.com/user-attachments/assets/8502e19a-b1c9-4ce7-b9fb-83de34fd39d5" />

### LG (LGAI-EXAONE/EXAONE-4.0-32B)
<img width="685" height="726" alt="image" src="https://github.com/user-attachments/assets/4dfd6533-fad2-4156-b34d-bd8e28216f9a" />

### OPENAI (gpt-4o)
<img width="694" height="580" alt="image" src="https://github.com/user-attachments/assets/7f6f6a71-cf58-4964-bb80-9a46c34f5471" />

### ChatAnthropic (claude-3-sonnet)
API키 사용불가


# 비고

## RAG포함 답변 프롬프트 (get_answer_with_knowledge)
<img width="1117" height="636" alt="image" src="https://github.com/user-attachments/assets/20975a75-a9ab-4328-9a76-0413da447b3f" />


