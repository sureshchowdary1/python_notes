# Python Day 68 Notes: Serialization and Deserialization

**Serialization** turns an object into text or bytes to save or send. **Deserialization** rebuilds it.
```python
import json
from dataclasses import dataclass, asdict
from datetime import date

@dataclass
class Task:
    title: str
    due: date

t = Task("Study", date(2027, 1, 5))
text = json.dumps(asdict(t), default=date.isoformat)
print(text)          # {"title": "Study", "due": "2027-01-05"}
data = json.loads(text)
back = Task(data["title"], date.fromisoformat(data["due"]))
print(back == t)     # True
```
JSON has no date type, so convert it both ways. `pickle` handles Python objects but **loading untrusted pickle data can run code**.
**Practice:** save a list of tasks to a file and load it.
