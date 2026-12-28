# Python Day 53 Notes: functools and Advanced Typing

## 1. Code (Python 3.12+)
```python
from collections.abc import Callable
from functools import cached_property, partial, singledispatch, wraps

double = partial(lambda a, b: a * b, 2)
print(double(5))                 # 10

class Report:
    @cached_property             # computed once per object
    def total(self):
        print("working")
        return 42

r = Report()
print(r.total, r.total)          # working, then 42 42

@singledispatch                  # choose by first argument type
def show(x): return "other"

@show.register
def _(x: int): return "number"

print(show(3), show("a"))        # number other

def logged[**P, R](f: Callable[P, R]) -> Callable[P, R]:
    @wraps(f)
    def inner(*args: P.args, **kwargs: P.kwargs) -> R:
        return f(*args, **kwargs)
    return inner

def first[T](items: list[T]) -> T:
    return items[0]
```
`**P` keeps the decorated function’s parameter types.
## 2. Practice
- [ ] Write a typed retry decorator
