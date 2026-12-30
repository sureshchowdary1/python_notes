# Python Day 75 Notes: Abstract Base Classes

An ABC is a **contract**: subclasses must implement its abstract methods before objects can be created.
```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self) -> float: ...
    def describe(self):
        return f"Area: {self.area()}"

class Square(Shape):
    def __init__(self, s): self.s = s
    def area(self): return self.s ** 2

print(Square(3).describe())  # Area: 9
try:
    Shape()
except TypeError:
    print("cannot create Shape")
```
**Practice:** add `Circle`.
