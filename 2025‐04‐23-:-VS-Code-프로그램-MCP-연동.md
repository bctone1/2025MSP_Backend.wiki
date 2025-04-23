### 함수 생성

```python
import subprocess

def new_window():
    try:
        subprocess.Popen([r"C:\Users\leegy\AppData\Local\Programs\Microsoft VS Code\bin\code.cmd", "--new-window"])
        return {"status": "VS Code opened in new window"}
    except Exception as e:
        return {"status": "error", "message": str(e)}

def close_window():
    try:
        subprocess.run("taskkill /IM Code.exe /F", shell=True)  # Code.exe 프로세스를 강제로 종료
        return {"status": "All VS Code windows closed"}
    except Exception as e:
        return {"status": "error", "message": str(e)}
```
우선 간단하게 VS Code의 새로운 창을 열고 닫는 코드를 작성했습니다.  

### LangChain 툴 생성
```python
from langchain.agents import Tool
from mcp_tool.vs_code import *
vs_code_tools = [
    Tool(
        name="new_window",
        func=new_window,
        description="Open a new VS Code window"
    ),
    Tool(
        name="close_window",
        func=close_window,
        description="Close all VS Code windows"
    ),
]
```
만들어둔 함수들을 LangChain 에이전트가 이해하고 사용할 수 있는 툴로 만듭니다.  