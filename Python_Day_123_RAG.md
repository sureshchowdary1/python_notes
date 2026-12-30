# Python Day 123 Notes: RAG Architecture

**Retrieval-Augmented Generation**: split documents into chunks, store them, find relevant ones, and give them to the model with the question.
```python
docs = ["Leave policy: 12 days a year.", "Office opens at 9."]

def retrieve(q):     # simple word match; real apps use embeddings
    words = set(q.lower().split())
    return max(docs, key=lambda d: len(words & set(d.lower().split())))

q = "what is the leave policy"
prompt = f"Answer only from this context. If absent, say so.\n{retrieve(q)}\nQ: {q}"
print(prompt)
```
Send `prompt` to the model and show the source.
**Practice:** replace `retrieve` with Chroma.
