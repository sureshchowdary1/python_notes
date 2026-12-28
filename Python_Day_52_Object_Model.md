# Python Day 52 Notes: Object Model

## 1. Code
```python
from enum import Enum

class Role(Enum):
    ADMIN = "admin"
    USER = "user"

print(Role("admin").name)          # ADMIN

class Point:
    def __init__(self, x): self.x = x
    def __eq__(self, o): return isinstance(o, Point) and self.x == o.x
    def __hash__(self): return hash(self.x)   # equal objects, equal hash

print(len({Point(1), Point(1)}))   # 1

class Single:
    _one = None
    def __new__(cls):              # creates the object, before __init__
        if cls._one is None:
            cls._one = super().__new__(cls)
        return cls._one

print(Single() is Single())        # True

class JsonMixin:                   # adds one ability by inheritance
    def to_dict(self): return vars(self)

class User(JsonMixin):
    def __init__(self): self.name = "Ravi"

print(User().to_dict())            # {'name': 'Ravi'}
```
Do not change a value used in `__hash__` while the object is in a set or dict.
## 2. Practice
- [ ] Add `__lt__` and `functools.total_ordering`
