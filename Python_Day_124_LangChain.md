# Python Day 124 Notes: LangChain

LangChain connects prompts, models, tools and retrievers. `|` passes output to the next step.
```python
import os
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate
from langchain_openai import ChatOpenAI   # pip install langchain-openai

prompt = ChatPromptTemplate.from_template("Explain {topic} simply")
chain = prompt | ChatOpenAI(model=os.environ["OPENAI_MODEL"]) | StrOutputParser()
print(chain.invoke({"topic": "recursion"}))
```
For simple apps the model SDK alone may be enough.
**Practice:** add a language variable.
