
- [ ] 모델을 공급자와 모델별로 정리하여 우선 연결
- [ ] Exaone(LG AI)  연결
- [ ] FRIENDLI AI 제공 API 확인후 리스트 작성


## 구글_제미나이 모델 추가

### 대표 Google Gemini(제미나이) 모델
각 버전은 크기(모델 파라미터 수), 성능, 용도에 따라 구분
- Gemini Nano : Nano는 모바일 등 경량 환경,    
- Gemini Pro : Pro는 범용
- Gemini Ultra : Ultra는 최고사양(가장 고성능) 모델

### 모델명 예시
실제 API 또는 구글 서비스에서 사용되는 모델명 또는 ID 예시
- gemini-pro
    
- gemini-pro-vision (멀티모달: 이미지·텍스트 입력 지원)
    
- gemini-nano-1 (경량 버전, 모바일 등)
    
- gemini-ultra (아직 공식 서비스에 바로 노출된 사례는 드물지만, 발표 내용과 공식 문서에서 확인 가능)

config.py 추가
```PYTHON
GOOGLE_MODELS = [
    'gemini-pro',
    'gemini-pro-vision',
    'gemini-nano-1',
    'gemini-ultra'
]
```


## Exaone 적용

<img width="631" height="643" alt="image" src="https://github.com/user-attachments/assets/004cf30a-8c8c-4b86-8890-8b26f4bda2ed" />

ㄴ Exaone을 우선 serverless 가 아닌 Dedicated 형식으로 작동하는 모습이다


<img width="823" height="725" alt="image" src="https://github.com/user-attachments/assets/be498693-7ff9-4f88-8e22-ae7d97d7a997" />

ㄴ 그리고 Exaone 모델을 local에 구축하고 "에이전트 판단" 모델로 쓰면 좋다

<img width="1063" height="117" alt="image" src="https://github.com/user-attachments/assets/0069da15-7f02-4474-ae42-bbc8b3859648" />

ㄴ local 에서 작동중인 ollama를 python으로 끌어다 추후에 경량화된 에이전트 판단하는 모델로 써도 좋을듯 하다


<img width="967" height="588" alt="image" src="https://github.com/user-attachments/assets/ddaa62c7-30f7-4451-bfd1-dc04e76970b1" />

ㄴ 마지막으로 MSP 구현 창에서 모델을 번걸아면서 작동


### FRIENDLI AI 에서 제공하는 serverless 공급자와 목록

공급자 (Endpoint) | 모델명 (Endpoint name) | 가격 (Price)
-- | -- | --
LGAI-EXAONE | EXAONE-4.0.1-32B | $0.6 Input + $1 Output / 1M tokens
K-intelligence | Midm-2.0-Base-Instruct | Free (until Sep 4th)
K-intelligence | Midm-2.0-Mini-Instruct | Free (until Sep 4th)
meta-llama | Llama-3.1-8B-Instruct | $0.1 / 1M tokens
mistralai | Magistral-Small-2506 | $0.002 / second
skt | A.X-3.1 | $0.002 / second
Qwen | Qwen3-235B-A22B-Thinking-2507 | $0.004 / second
Qwen | Qwen3-235B-A22B-Instruct-2507 | $0.004 / second
meta-llama | Llama-3.3-70B-Instruct | $0.6 / 1M tokens
mistralai | Devstral-Small-2505 | $0.002 / second
google | gemma-3-27b-it | $0.002 / second
Qwen | Qwen3-32B | $0.002 / second
meta-llama | Llama-4-Scout-17B-16E-Instruct | $0.002 / second
Qwen | Qwen3-30B-A3B | $0.002 / second
deepseek-ai | DeepSeek-R1-0528 | $0.004 / second
meta-llama | Llama-4-Maverick-17B-128E-Instruct | $0.004 / second
mistralai | Mistral-Small-3.1-24B-Instruct-2503 | $0.002 / second
skt | A.X-4.0 | $0.002 / second
naver-hyperclovax | HyperCLOVAX-SEED-Think-14B | $0.002 / second


```python
from openai import OpenAI
import os

client = OpenAI(
    api_key=os.getenv("FRIENDLI_TOKEN"),
    base_url="https://api.friendli.ai/serverless/v1",
)

completion = client.chat.completions.create(

    model= "{공급자}/{모델명Endpoint_name}",

    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": "Tell me a funny joke."},
    ],
)

print(completion.choices[0].message.content)
```
- 위의 코드 내용 처럼 **공급자/모델명** 만 변수로 받아서 넣으면 바로 사용 가능 하다



## 공급자별 정리
### 🟣 LGAI-EXAONE

|모델명|가격|
|---|---|
|EXAONE-4.0.1-32B|$0.6 Input + $1 Output / 1M tokens|


### 🔴 K-intelligence

|모델명|가격|
|---|---|
|Midm-2.0-Base-Instruct|Free (until Sep 4th)|
|Midm-2.0-Mini-Instruct|Free (until Sep 4th)|


### 🔵 meta-llama

|모델명|가격|
|---|---|
|Llama-3.1-8B-Instruct|$0.1 / 1M tokens|
|Llama-3.3-70B-Instruct|$0.6 / 1M tokens|
|Llama-4-Scout-17B-16E-Instruct|$0.002 / second|
|Llama-4-Maverick-17B-128E-Instruct|$0.004 / second|


### 🟠 mistralai

|모델명|가격|
|---|---|
|Magistral-Small-2506|$0.002 / second|
|Devstral-Small-2505|$0.002 / second|
|Mistral-Small-3.1-24B-Instruct-2503|$0.002 / second|


### 🟡 skt

|모델명|가격|
|---|---|
|A.X-3.1|$0.002 / second|
|A.X-4.0|$0.002 / second|


### 🟣 Qwen

|모델명|가격|
|---|---|
|Qwen3-235B-A22B-Thinking-2507|$0.004 / second|
|Qwen3-235B-A22B-Instruct-2507|$0.004 / second|
|Qwen3-32B|$0.002 / second|
|Qwen3-30B-A3B|$0.002 / second|


### 🟢 google

|모델명|가격|
|---|---|
|gemma-3-27b-it|$0.002 / second|


### ⚫ deepseek-ai

|모델명|가격|
|---|---|
|DeepSeek-R1-0528|$0.004 / second|


### 🟢 naver-hyperclovax

|모델명|가격|
|---|---|
|HyperCLOVAX-SEED-Think-14B|$0.002 / second|


