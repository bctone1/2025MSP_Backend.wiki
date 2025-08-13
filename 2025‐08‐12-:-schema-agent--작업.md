

### schemas 폴더에 전부 추가 
  - 첫줄 삽입 : `from __future__ import annotations`
  - Request / Response 모델이 서로 참조하거나, 계층 구조가 깊어지면서 참조가 늘어나면 후에 유지보수가 힘들어짐 
    - ORM모델, `Pydantic` 에  필수
  - Pydantic 모델이 서로 참조중. 나중에 정의 될 모델을 타입 힌트로 써야 함.
  - type 체크 용이
    - 런타임 성능 개선 : 실제 타입 객체로 저장됨으로 import 할때 타입들 평가함 불필요 참조 줄어듬
    - `def __init__(self, a: 'A'):` vs `def __init__(self, a: A):` =>  ' ' 감쌀 필요 없음(코드간결)


### 상태 변화(활성 ↔ 비활성) `agent.py`

```python
ALLOWED_STATUS_TRANSITIONS: Dict[AgentStatus, Set[AgentStatus]] = {
    AgentStatus.active:   {AgentStatus.inactive},
    AgentStatus.inactive: {AgentStatus.active},
}

```

- 설명

|현재 상태|변경 가능 상태|의미|
|---|---|---|
|`active`|`{inactive}`|active → inactive 만 가능|
|`inactive`|`{active}`|inactive → active 만 가능|


### 기타
- 작업하다 보니 인스턴스 이름 숙지 정리가 필요
- library : `pydantic==2.10.4` 버전 이상 사용중인데 V1과 혼용하지 않도록 주의 필요
- 논리 설계 즉, ERD를 다시 그려서 고도화 작업의 밑그림 setting 필요



