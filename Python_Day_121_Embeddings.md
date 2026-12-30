# Python Day 121 Notes: Embeddings

An embedding is a list of numbers representing meaning. Similar texts have vectors pointing in similar directions.
```python
import numpy as np
from openai import OpenAI

r = OpenAI().embeddings.create(model="text-embedding-3-small",
    input=["dog", "puppy", "car"])
a, b, c = (np.array(d.embedding) for d in r.data)
cos = lambda x, y: x @ y / (np.linalg.norm(x) * np.linalg.norm(y))
print(cos(a, b), cos(a, c))    # the first should be higher
```
**Practice:** find the closest sentence to a question.
