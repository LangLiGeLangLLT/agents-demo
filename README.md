```bash
python -m venv .venv

.venv\Scripts\activate

uv init
uv add requests tavily-python openai
uv sync
```

```python
from dotenv import load_dotenv

load_dotenv()
```

```python
import os
from dotenv import load_dotenv
from langchain_openai import ChatOpenAI

load_dotenv()

llm = ChatOpenAI(
    model="qwen3-max-2026-01-23",
    api_key=os.getenv("DASHSCOPE_API_KEY"),
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    temperature=0,
)
```
