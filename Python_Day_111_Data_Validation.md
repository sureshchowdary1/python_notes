# Python Day 111 Notes: Data Validation

Check data before loading it, and keep rejected rows with the reason.
```python
from pydantic import BaseModel, Field, ValidationError

class Row(BaseModel):
    id: int
    age: int = Field(ge=0, le=120)

good, bad = [], []
for raw in [{"id": 1, "age": 20}, {"id": 2, "age": -5}]:
    try:
        good.append(Row(**raw))
    except ValidationError as e:
        bad.append((raw, e.errors()[0]["msg"]))
print(len(good), len(bad))   # 1 1
```
**Practice:** reject duplicate ids.
