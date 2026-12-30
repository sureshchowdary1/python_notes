# Python Day 120 Notes: Structured Outputs

Ask for data that matches a **schema**, not free text.
```python
import os
from openai import OpenAI
from pydantic import BaseModel

class Expense(BaseModel):
    item: str
    amount: float

r = OpenAI().responses.parse(model=os.environ["OPENAI_MODEL"],
    input="I paid 40 rupees for tea", text_format=Expense)
print(r.output_parsed)
```
The shape can be right while a value is wrong, so validate. A refusal may give `None`.
**Practice:** add a category.
