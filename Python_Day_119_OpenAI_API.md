# Python Day 119 Notes: OpenAI API Integration

Set `OPENAI_API_KEY` and `OPENAI_MODEL` (a current model from the docs). Never put keys in code. Calls cost money.
```python
import os
from openai import OpenAI      # pip install openai

client = OpenAI()
r = client.responses.create(model=os.environ["OPENAI_MODEL"],
                            input="Explain a tuple in one line")
print(r.output_text)
```
**Practice:** handle errors with `try`.
