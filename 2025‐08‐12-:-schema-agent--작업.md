

- schemas 폴더에 전부 추가 
  - 첫줄 삽입 : `from __future__ import annotations`
  - Request / Response 모델이 서로 참조하거나, 계층 구조가 깊어지면서 참조가 늘어나면 후에 유지보수가 힘들어짐
  - Pydantic 모델이 서로 참조중. 나중에 정의 될 모델을 타입 힌트로 써야 함.
  - type 체크 용이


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
