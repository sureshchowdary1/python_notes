# Python Day 117 Notes: LLM Fundamentals

A large language model predicts the next **token** (a word or part of one). The **context window** limits what it can read at once. **Temperature**, where supported, changes randomness. A confident wrong answer is a **hallucination**.
```python
import tiktoken            # pip install tiktoken
enc = tiktoken.get_encoding("cl100k_base")
ids = enc.encode("Python is fun")
print(len(ids), enc.decode(ids))
```
Token counting differs between models.
**Practice:** compare English and Telugu token counts.
