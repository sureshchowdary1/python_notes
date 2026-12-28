# Python Day 18 Notes: Type Hints

## 1. What are type hints?

**Type hints** state the expected types, as TypeScript does. Python does not enforce them at run time; tools such as `mypy` check them.

## 2. Basics

```python
age: int = 25
names: list[str] = ["a"]
prices: dict[str, float] = {"pen": 10.0}
point: tuple[int, int] = (1, 2)

def greet(name: str) -> str:
    return "Hi " + name

def log(msg: str) -> None:
    print(msg)

print(greet("Suresh"))   # Hi Suresh
log("ok")                # ok
```

## 3. Optional, union, callable (Python 3.10+)

```python
from collections.abc import Callable
from typing import Any, Literal

def find(uid: int) -> str | None:
    return "Ravi" if uid == 1 else None

def apply(f: Callable[[int], int], x: int) -> int:
    return f(x)

def move(direction: Literal["up", "down"]) -> Any:
    return direction

print(find(2))                      # None
print(apply(lambda n: n * 2, 5))    # 10
print(move("up"))                   # up
```

## 4. TypedDict, Protocol, generics

```python
from typing import TypedDict, Protocol, TypeVar

class User(TypedDict):
    name: str
    age: int

class Speaker(Protocol):       # like a TypeScript interface
    def speak(self) -> str: ...

class Dog:
    def speak(self) -> str:
        return "Woof"

def talk(s: Speaker) -> str:
    return s.speak()

T = TypeVar("T")
def first(items: list[T]) -> T:
    return items[0]

u: User = {"name": "A", "age": 1}
print(talk(Dog()), first([3, 4]), u["name"])   # Woof 3 A
```

## 5. Check your code

```bash
pip install mypy
mypy main.py
```

## 6. Practice

- [ ] Add hints to the expense tracker and run mypy
