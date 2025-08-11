## FastAPI TEST
테이블 작성 전 FastAPI 스웨거 UI test
- [x] TestRedoc TEST 
<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/7f5d1f11-a438-4622-b285-4cfaee812e1f" />


# Schema, Models 
- 스키마 모델 검토 Table 작성 준비


## Schemas 변경
- agent.py
  - enum 라이브러리 적용

```python
# 1) 에이전트 타입
#    - research:     웹/문서 리서치, 인용/출처 포함 요약
#    - coding:       코드 생성/리팩토링/테스트, 샌드박스 실행
#    - analysis:     데이터/통계 분석, 표/차트 아티팩트 생성
#    - writing:      아웃라인→초안→개정(스텝 기반) 글쓰기

class AgentType(str,Enum):
    research = "research"
    coding = "coding"
    analysis = "analysis"
    writing = "writing"

```
## 스키마 코드 재구성(가독성)
기존 schemas/ *.py 변경 **가독성을 높임**
- 아래의 파일들
  - llm.py
  - project.py
  - user.py

- project.py에서의 한 예시
```python
# =======================================
#  프로젝트 생성
# =======================================
class CreateProjectRequest(BaseModel):
    projectInfo: ProjectInfo

class CreateProjectResponse(BaseModel):
    message : str

# =======================================
#  프로젝트 목록 조회
# =======================================
class ProjectListRequest(BaseModel):
    email : str

class ProjectListResponse(BaseModel):
    project_id: int
    user_email: str
    project_name: str
    category: Optional[str] = None
    description: Optional[str] = None
    provider: Optional[str] = None
    ai_model: Optional[str] = None

    model_config = {
        "from_attributes": True
    }
```

- ERD : https://dbdiagram.io/e/6899bf231d75ee360a0401d3/6899cc821d75ee360a066a63
