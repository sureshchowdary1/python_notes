# Python Day 79 Notes: Advanced Generics and TypeVar

Generics keep the type information: a stack of `int` gives back `int`. A **bound** limits which types are allowed. This syntax needs Python 3.12+.
```python
class Stack[T]:
    def __init__(self) -> None:
        self.items: list[T] = []
    def push(self, x: T) -> None:
        self.items.append(x)
    def pop(self) -> T:
        return self.items.pop()

def longest[S: (str, bytes)](a: S, b: S) -> S:   # only str or bytes
    return a if len(a) >= len(b) else b

s = Stack[int]()
s.push(1)
print(s.pop(), longest("hi", "hello"))   # 1 hello
```
Older code writes `T = TypeVar("T")` and `class Stack(Generic[T])`. For a bound, write `[N: float]`.
**Practice:** make a generic `Queue`.
