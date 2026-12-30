# Python Day 122 Notes: Vector Databases

A vector database stores embeddings and finds the nearest ones quickly. Examples: Chroma, pgvector.
```python
import chromadb            # pip install chromadb
col = chromadb.Client().create_collection("notes")
col.add(ids=["1", "2"], documents=["Python lists can change",
                                   "Nginx forwards requests"])
print(col.query(query_texts=["mutable sequence"], n_results=1)["documents"])
```
The first run downloads a default embedding model.
**Practice:** save it with `PersistentClient`.
