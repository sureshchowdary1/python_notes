# Python Day 69 Notes: __new__() vs __init__()

`__new__` **creates** the object and returns it. `__init__` then **sets it up** and returns nothing. You need `__new__` mainly for immutable types, whose value cannot change after creation.
```python
class Positive(int):
    def __new__(cls, value):
        if value <= 0:
            raise ValueError("must be positive")
        return super().__new__(cls, value)

print(Positive(5) + 1)       # 6
```
If `__new__` returns an object of another class, `__init__` is skipped.
**Practice:** make a `str` subclass that always stores uppercase.
