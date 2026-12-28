# Python Day 56 Notes: SOLID and Design Patterns

## 1. SOLID
One job per class; extend without editing; subclasses must work as parents; small interfaces; depend on interfaces, not concrete classes.
## 2. Repository, strategy, factory
```python
from typing import Protocol

class Repo(Protocol):
    def add(self, amount: float) -> None: ...
    def all(self) -> list[float]: ...

class MemoryRepo:                       # repository: hides storage
    def __init__(self): self.items = []
    def add(self, amount): self.items.append(amount)
    def all(self): return list(self.items)

def total(repo: Repo, discount=lambda x: x):   # strategy: swappable rule
    return discount(sum(repo.all()))

def make_repo(kind: str) -> Repo:       # factory: builds the object
    if kind == "memory":
        return MemoryRepo()
    raise ValueError("Unknown kind")

repo = make_repo("memory")
repo.add(100)
print(total(repo))                      # 100
print(total(repo, lambda x: x * 0.9))   # 90.0
```
## 3. Practice
- [ ] Add a JSON file repository without changing `total`
