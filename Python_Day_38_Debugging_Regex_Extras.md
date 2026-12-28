# Python Day 38 Notes: Debugging, Regex, Dates, Quality, Internals

This is a full day. Spread it over two if needed.

## 1. Debugging
A **debugger** pauses a program so you can inspect values.
```python
def average(nums):
    total = sum(nums)
    breakpoint()          # p total, n = next, s = step, c = continue, q = quit
    return total / len(nums)

print(average([2, 4]))    # 3.0 after you press c
```
In VS Code, click left of a line number to set a breakpoint and press F5.

## 2. Code quality and packaging
**PEP 8** is Python's style guide. **ruff** checks and formats code.
```bash
pip install ruff
ruff check .
ruff format .
```
`pyproject.toml` describes a project:
```toml
[project]
name = "expense-api"
version = "0.1.0"
requires-python = ">=3.10"
dependencies = ["fastapi[standard]", "pyjwt", "pwdlib[argon2]"]
```
Tools such as **uv** and **Poetry** manage this file and your environment.

## 3. Regular expressions
A **regex** is a pattern for searching text.

| Pattern | Meaning |
|---|---|
| `\d` `\w` `\s` | digit, word character, space |
| `+` `*` `?` | one or more, zero or more, optional |
| `^` `$` | start, end |
| `[a-z]` `( )` | character set, group |

```python
import re

text = "Order 45 costs 300"
print(re.findall(r"\d+", text))           # ['45', '300']
print(re.search(r"Order (\d+)", text).group(1))   # 45
print(re.sub(r"\d", "#", "a1b2"))         # a#b#

def is_mobile(number):
    return re.fullmatch(r"[6-9]\d{9}", number) is not None

print(is_mobile("9876543210"))            # True
print(is_mobile("12345"))                 # False
```

## 4. Dates and time zones
```python
from datetime import datetime, timedelta, timezone
from zoneinfo import ZoneInfo

now = datetime.now(timezone.utc)
print(now.astimezone(ZoneInfo("Asia/Kolkata")))
d = datetime.strptime("25-12-2026", "%d-%m-%Y")
print(d.strftime("%d %b %Y"))             # 25 Dec 2026
print((d + timedelta(days=7)).date())     # 2027-01-01
```
On Windows, run `pip install tzdata` if the zone is not found.

## 5. Memory
Each object counts its references and is freed when the count reaches zero. The **garbage collector** removes reference cycles.
```python
import gc
import sys

a = []
b = a
print(sys.getrefcount(a) >= 3)   # True
del b
gc.collect()
```

## 6. NumPy and pandas
```bash
pip install numpy pandas
```
```python
import numpy as np
import pandas as pd

arr = np.array([1, 2, 3])
print(arr * 2, arr.mean())       # [2 4 6] 2.0

df = pd.DataFrame({"cat": ["food", "bus", "food"], "amt": [50, 20, 30]})
totals = df.groupby("cat")["amt"].sum()
print(totals["food"])            # 80
```

## 7. Advanced: descriptors, slots, metaclasses
A **descriptor** controls attribute access. `__slots__` fixes the allowed attributes and saves memory. A **metaclass** is the class that creates classes.
```python
class Positive:
    def __set_name__(self, owner, name):
        self.name = "_" + name
    def __get__(self, obj, owner):
        return self if obj is None else getattr(obj, self.name)
    def __set__(self, obj, value):
        if value <= 0:
            raise ValueError("Must be positive")
        setattr(obj, self.name, value)

class Product:
    price = Positive()
    def __init__(self, price):
        self.price = price

print(Product(10).price)         # 10

class Point:
    __slots__ = ("x", "y")

class Meta(type):
    def __new__(mcls, name, bases, ns):
        ns["kind"] = name.lower()
        return super().__new__(mcls, name, bases, ns)

class User(metaclass=Meta):
    pass

print(User.kind)                 # user
```

## 8. Practice
- [ ] Step through your calculator with the debugger
- [ ] Validate an email address with a simple regex
- [ ] Find the number of days until your birthday
